<script setup lang="ts">
import { computed, h, ref, watch } from "vue";
import {
  NButton,
  NCheckbox,
  NCheckboxGroup,
  NCollapse,
  NCollapseItem,
  NDataTable,
  NForm,
  NFormItem,
  NInput,
  NModal,
  NSpace,
  NTag,
  useMessage,
} from "naive-ui";
import type { DataTableColumns } from "naive-ui";
import StepShell from "./StepShell.vue";
import { saveConfig, tangeAddRule, tangeDeleteVersion, tangeListVersions, tangeRemoveRule } from "../api";
import { store } from "../store";
import type { PushRecord, TangeVersionItem } from "../types";

const emit = defineEmits<{ (e: "prev"): void }>();
const message = useMessage();

const reason = ref(""); // 推送原因
const deviceIdsText = ref(""); // 设备 ID，逗号/换行分隔
const pushing = ref(false);

/** 不带 V 前缀的版本号 */
const versionNumber = computed(() => store.newVersion.replace(/^V/i, ""));

/** 当前固件的推送记录（最近一次在前） */
const firmwareHistory = computed(
  () => (store.config?.pushHistory ?? []).filter((item) => item.firmwareId === store.firmwareId),
);

/** 上次推送记录 */
const lastPush = computed(() => firmwareHistory.value[0] ?? null);

/** 历史设备去重（最近推送的排在前面） */
const historyDevices = computed(() => {
  const seen = new Set<string>(); // 已出现过的设备
  const list: string[] = [];
  for (const record of firmwareHistory.value) {
    for (const id of record.deviceIds) {
      if (seen.has(id)) continue;
      seen.add(id);
      list.push(id);
    }
  }
  return list;
});

/** 解析设备 ID 列表（逗号或换行分隔） */
function parseDeviceIds(): string[] {
  return deviceIdsText.value
    .split(/[,\n，]/)
    .map((s) => s.trim())
    .filter(Boolean);
}

/** 勾选设备与文本域双向同步 */
const selectedIds = computed({
  get: () => parseDeviceIds(),
  set: (ids: string[]) => {
    deviceIdsText.value = ids.join(", ");
  },
});

/** 可勾选设备：历史设备 + 手填设备 */
const deviceChoices = computed(() => Array.from(new Set([...historyDevices.value, ...selectedIds.value])));

const deviceCount = computed(() => selectedIds.value.length);

/** 载入上次推送的设备与原因 */
function useLastPush() {
  const last = lastPush.value;
  if (!last) return message.error("当前固件没有推送记录");
  deviceIdsText.value = last.deviceIds.join(", ");
  if (last.reason) reason.value = last.reason;
  message.success(`已载入上次推送：${last.versionNumber}（${last.deviceIds.length} 台）`);
}

/** 推送升级，成功后记录本次设备 */
async function doPush() {
  if (!store.config) return message.error("请先配置账号信息");
  const ids = selectedIds.value;
  if (ids.length === 0) return message.error("请勾选或填写设备 ID");
  if (!reason.value) return message.error("请填写推送原因");
  pushing.value = true;
  try {
    await tangeAddRule(store.config.tange, versionNumber.value, reason.value, ids);
    const record: PushRecord = {
      firmwareId: store.firmwareId,
      versionNumber: versionNumber.value,
      reason: reason.value,
      deviceIds: ids,
      time: new Date().toLocaleString("zh-CN"),
    };
    const others = (store.config.pushHistory ?? []).filter((item) => item.firmwareId !== store.firmwareId); // 其它固件的记录
    store.config.pushHistory = [record, ...firmwareHistory.value.slice(0, 9), ...others];
    await saveConfig(store.config);
    message.success("推送成功，已记录本次设备");
  } catch (e) {
    message.error(`推送失败：${e}`);
  } finally {
    pushing.value = false;
  }
}

const versions = ref<TangeVersionItem[]>([]);
const loadingVersions = ref(false);
const deleteTarget = ref<TangeVersionItem | null>(null);
const showDeleteConfirm = ref(false);
const removeReason = ref("");
const removeDeviceIds = ref("");
const removing = ref(false);

const columns: DataTableColumns<TangeVersionItem> = [
  { title: "版本号", key: "version_number", width: 110 },
  { title: "类型", key: "version_type", width: 88 },
  { title: "说明", key: "content", ellipsis: { tooltip: true } },
  {
    title: "操作",
    key: "action",
    width: 148,
    render: (row) =>
      h(NSpace, { size: "small" }, {
        default: () => [
          h(
            NButton,
            {
              size: "small",
              type: versionNumber.value === row.version_number ? "success" : "primary",
              onClick: () => useVersion(row),
            },
            { default: () => (versionNumber.value === row.version_number ? "已选" : "选用") },
          ),
          h(
            NButton,
            { size: "small", type: "error", ghost: true, onClick: () => removeVersion(row) },
            { default: () => "删除" },
          ),
        ],
      }),
  },
];

/** 查询 Tange 已有版本 */
async function doQuery(silent = false) {
  if (!store.config) return;
  loadingVersions.value = true;
  try {
    const res = await tangeListVersions(store.config.tange);
    versions.value = res.data.list ?? [];
    if (!silent) message.success(`查询到 ${versions.value.length} 个版本`);
  } catch (e) {
    message.error(`查询失败：${e}`);
  } finally {
    loadingVersions.value = false;
  }
}

/** 用已有版本作为本次推送目标 */
function useVersion(row: TangeVersionItem) {
  store.newVersion = row.version_number;
  if (row.md5) store.md5 = row.md5;
  if (row.download_link) store.cdnUrl = row.download_link;
  message.success(`准备推送版本 ${row.version_number}`);
}

function removeVersion(row: TangeVersionItem) {
  deleteTarget.value = row;
  showDeleteConfirm.value = true;
}

async function confirmDelete() {
  if (!deleteTarget.value || !store.config) return;
  try {
    await tangeDeleteVersion(store.config.tange, deleteTarget.value.version_number);
    message.success("删除成功");
    await doQuery(true);
  } catch (e) {
    message.error(`删除失败：${e}`);
  }
}

const removeHistory = computed(
  () => (store.config?.removeHistory ?? []).filter((item) => item.firmwareId === store.firmwareId),
);
const lastRemove = computed(() => removeHistory.value[0] ?? null);
const removeHistoryDevices = computed(() => {
  const seen = new Set<string>();
  const list: string[] = [];
  for (const record of removeHistory.value) {
    for (const id of record.deviceIds) {
      if (seen.has(id)) continue;
      seen.add(id);
      list.push(id);
    }
  }
  return list;
});

function parseRemoveDeviceIds(): string[] {
  return removeDeviceIds.value
    .split(/[,\n，]/)
    .map((s) => s.trim())
    .filter(Boolean);
}

const selectedRemoveIds = computed({
  get: () => parseRemoveDeviceIds(),
  set: (ids: string[]) => {
    removeDeviceIds.value = ids.join(", ");
  },
});

const removeChoices = computed(() => Array.from(new Set([...removeHistoryDevices.value, ...selectedRemoveIds.value])));

function useLastRemove() {
  const last = lastRemove.value;
  if (!last) return message.error("当前固件没有取消记录");
  removeDeviceIds.value = last.deviceIds.join(", ");
  if (last.reason) removeReason.value = last.reason;
  message.success(`已载入上次取消（${last.deviceIds.length} 台）`);
}

async function doRemove() {
  if (!store.config) return message.error("请先配置账号信息");
  const ids = selectedRemoveIds.value;
  if (ids.length === 0) return message.error("请勾选或填写设备 ID");
  if (!removeReason.value) return message.error("请填写取消理由");
  removing.value = true;
  try {
    await tangeRemoveRule(store.config.tange, removeReason.value, ids);
    const record: PushRecord = {
      firmwareId: store.firmwareId,
      versionNumber: "",
      reason: removeReason.value,
      deviceIds: ids,
      time: new Date().toLocaleString("zh-CN"),
    };
    const others = (store.config.removeHistory ?? []).filter((item) => item.firmwareId !== store.firmwareId);
    store.config.removeHistory = [record, ...removeHistory.value.slice(0, 9), ...others];
    await saveConfig(store.config);
    message.success("取消推送成功，已记录本次设备");
  } catch (e) {
    message.error(`取消推送失败：${e}`);
  } finally {
    removing.value = false;
  }
}

watch(
  () => store.current,
  (val) => {
    if (val === 2) doQuery(true);
  },
);
</script>

<template>
  <StepShell title="推送升级" desc="可直接选用探鸽上已有的旧版本，填好设备和原因后再下发">
    <template #extra>
      <n-tag :bordered="false" type="info">{{ versionNumber || "未生成版本号" }}</n-tag>
    </template>

    <div class="summary">
      <div class="summary__item">
        <span>目标版本</span>
        <strong>{{ versionNumber || "—" }}</strong>
      </div>
      <div class="summary__item">
        <span>设备数量</span>
        <strong>{{ deviceCount }}</strong>
      </div>
      <div class="summary__item">
        <span>固件 ID</span>
        <strong class="mono">{{ store.firmwareId || "—" }}</strong>
      </div>
    </div>

    <section class="versions">
      <header class="versions__head">
        <span class="section__title">已有版本</span>
        <n-button size="small" :loading="loadingVersions" @click="doQuery(false)">刷新</n-button>
      </header>
      <n-data-table
        v-if="versions.length"
        :columns="columns"
        :data="versions"
        :bordered="true"
        :striped="true"
        size="small"
        :max-height="220"
        :row-class-name="(row: TangeVersionItem) => (versionNumber === row.version_number ? 'row-selected' : '')"
      />
      <p v-else class="fold-empty">还没有查到版本。点刷新从探鸽拉取已登记的版本，选用后即可推送，不用重新上传。</p>
    </section>

    <n-form label-placement="top" :show-feedback="false" class="form-stack">
      <n-form-item label="推送原因">
        <div class="reason-field">
          <n-input v-model:value="reason" placeholder="如：测试文本，顺便改了一些 bug" />
          <p class="reason-field__tip">这里不作为展示用，只是探鸽那边查看</p>
        </div>
      </n-form-item>
      <n-form-item label="设备 ID">
        <n-input
          v-model:value="deviceIdsText"
          type="textarea"
          placeholder="多个设备 ID 用逗号或换行分隔"
          :rows="4"
        />
      </n-form-item>
    </n-form>

    <section v-if="deviceChoices.length" class="history">
      <header class="history__head">
        <span class="section__title">推送过的设备（{{ historyDevices.length }}）</span>
        <n-button size="small" secondary type="info" :disabled="!lastPush" @click="useLastPush">
          上次推送
        </n-button>
      </header>
      <n-checkbox-group v-model:value="selectedIds">
        <n-checkbox v-for="id in deviceChoices" :key="id" :value="id" :label="id" class="history__item" />
      </n-checkbox-group>
      <p v-if="lastPush" class="history__meta">
        上次推送：{{ lastPush.versionNumber }} · {{ lastPush.time }} · {{ lastPush.deviceIds.length }} 台
      </p>
    </section>

    <n-collapse>
      <n-collapse-item title="取消设备升级推送" name="remove">
        <n-form label-placement="left" label-width="80" :show-feedback="false" class="form-stack">
          <n-form-item label="取消理由">
            <n-input v-model:value="removeReason" placeholder="如：测试取消" />
          </n-form-item>
          <n-form-item label="设备 ID">
            <n-input
              v-model:value="removeDeviceIds"
              type="textarea"
              placeholder="多个设备 ID 用逗号或换行分隔"
              :rows="3"
            />
          </n-form-item>
          <n-form-item v-if="removeChoices.length" label="历史设备">
            <div class="history">
              <header class="history__head">
                <span class="section__title">取消过的设备（{{ removeHistoryDevices.length }}）</span>
                <n-button size="small" secondary type="info" :disabled="!lastRemove" @click="useLastRemove">
                  上次取消
                </n-button>
              </header>
              <n-checkbox-group v-model:value="selectedRemoveIds">
                <n-checkbox v-for="id in removeChoices" :key="id" :value="id" :label="id" class="history__item" />
              </n-checkbox-group>
            </div>
          </n-form-item>
          <n-form-item>
            <n-button type="warning" :loading="removing" @click="doRemove">确认取消</n-button>
          </n-form-item>
        </n-form>
      </n-collapse-item>
    </n-collapse>

    <n-modal
      v-model:show="showDeleteConfirm"
      preset="dialog"
      title="确认删除"
      positive-text="确认删除"
      negative-text="取消"
      @positive-click="confirmDelete"
    >
      确认删除版本 {{ deleteTarget?.version_number }}？
    </n-modal>

    <template #footer>
      <n-button :disabled="pushing" @click="emit('prev')">上一步</n-button>
      <span class="spacer" />
      <n-button type="primary" :loading="pushing" @click="doPush">推送升级</n-button>
    </template>
  </StepShell>
</template>

<style scoped lang="scss">
.summary {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;

  &__item {
    padding: 12px 14px;
    background: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 4px;
    min-width: 0;

    span {
      display: block;
      font-size: 11px;
      color: #64748b;
      margin-bottom: 4px;
    }

    strong {
      display: block;
      font-size: 14px;
      font-weight: 600;
      color: #0f172a;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
  }
}

.versions {
  &__head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 8px;
  }

  .section__title {
    font-size: 13px;
    font-weight: 600;
    color: #0f172a;
  }

  :deep(.row-selected td) {
    background: #ecfeff !important;
  }
}

.reason-field {
  width: 100%;

  &__tip {
    margin: 6px 0 0;
    font-size: 12px;
    color: #64748b;
    line-height: 1.4;
  }
}

.history {
  padding: 12px 14px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 4px;

  &__head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 10px;

    .section__title {
      margin: 0;
    }
  }

  .n-checkbox-group {
    display: flex;
    flex-wrap: wrap;
    gap: 6px 16px;
    max-height: 120px;
    overflow: auto;
  }

  &__item {
    font-variant-numeric: tabular-nums;
  }

  &__meta {
    margin: 10px 0 0;
    font-size: 11px;
    color: #64748b;
  }
}

.fold-bar {
  margin-bottom: 10px;
}

.fold-empty {
  margin: 0;
  font-size: 12px;
  color: #64748b;
}

.form-stack {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.spacer {
  flex: 1;
}
</style>
