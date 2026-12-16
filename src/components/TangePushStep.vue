<script setup lang="ts">
import { computed, h, ref, watch } from "vue";
import {
  NButton,
  NCheckbox,
  NCheckboxGroup,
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

/** 当前目标版本是否已在探鸽登记 */
function isVersionRegistered(ver: string): boolean {
  const key = ver.replace(/^V/i, "").toLowerCase();
  if (!key) return false;
  return versions.value.some((item) => item.version_number.replace(/^V/i, "").toLowerCase() === key);
}

/** 推送升级，成功后记录本次设备 */
async function doPush() {
  if (!store.config) return message.error("请先配置账号信息");
  if (!versionNumber.value) return message.error("请先选择或登记要推送的版本");
  const ids = selectedIds.value;
  if (ids.length === 0) return message.error("请勾选或填写设备 ID");
  // 未登记探鸽的版本，推送前必须有版本说明
  if (!isVersionRegistered(versionNumber.value)) {
    const desc = (store.description || reason.value || "").trim();
    if (!desc) return message.error("该版本尚未登记探鸽，请先填写版本说明");
  }
  if (!reason.value.trim()) return message.error("请填写推送原因");
  pushing.value = true;
  try {
    await tangeAddRule(
      { ...store.config.tange, firmwareId: store.firmwareId },
      versionNumber.value,
      reason.value,
      ids,
    );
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

const showRevokeModal = ref(false);
const revokeTargetVersion = ref("");
const revokeSelectedIds = ref<string[]>([]);
const revokeReason = ref("");
const revoking = ref(false);

function normVer(v: string): string {
  return v.replace(/^V/i, "").toLowerCase();
}

/** 某版本在本地记下的推送记录 */
function pushRecordsForVersion(ver: string): PushRecord[] {
  return firmwareHistory.value.filter((item) => normVer(item.versionNumber) === normVer(ver));
}

/** 某版本推送过的设备（去重） */
function devicesForVersion(ver: string): string[] {
  const seen = new Set<string>();
  const list: string[] = [];
  for (const record of pushRecordsForVersion(ver)) {
    for (const id of record.deviceIds) {
      if (seen.has(id)) continue;
      seen.add(id);
      list.push(id);
    }
  }
  return list;
}

const revokeRecords = computed(() =>
  revokeTargetVersion.value ? pushRecordsForVersion(revokeTargetVersion.value) : [],
);

const revokeDevices = computed(() =>
  revokeTargetVersion.value ? devicesForVersion(revokeTargetVersion.value) : [],
);

function openRevoke(row: TangeVersionItem) {
  revokeTargetVersion.value = row.version_number;
  const devices = devicesForVersion(row.version_number);
  revokeSelectedIds.value = [...devices];
  revokeReason.value = `撤回 ${row.version_number}`;
  showRevokeModal.value = true;
  if (!devices.length) {
    message.warning(`本地没有 ${row.version_number} 的推送设备记录`);
  }
}

function isRevokeSelected(id: string): boolean {
  return revokeSelectedIds.value.includes(id);
}

function toggleRevokeDevice(id: string, checked: boolean) {
  if (checked) {
    if (!revokeSelectedIds.value.includes(id)) {
      revokeSelectedIds.value = [...revokeSelectedIds.value, id];
    }
    return;
  }
  revokeSelectedIds.value = revokeSelectedIds.value.filter((item) => item !== id);
}

function selectAllRevokeDevices() {
  revokeSelectedIds.value = [...revokeDevices.value];
}

function clearRevokeDevices() {
  revokeSelectedIds.value = [];
}

async function confirmRevoke() {
  if (!store.config) return message.error("请先配置账号信息");
  const ids = revokeSelectedIds.value;
  if (ids.length === 0) return message.error("请勾选要撤回的设备");
  if (!revokeReason.value.trim()) return message.error("请填写取消理由");
  revoking.value = true;
  try {
    await tangeRemoveRule(
      { ...store.config.tange, firmwareId: store.firmwareId },
      revokeReason.value,
      ids,
    );
    const record: PushRecord = {
      firmwareId: store.firmwareId,
      versionNumber: revokeTargetVersion.value,
      reason: revokeReason.value,
      deviceIds: ids,
      time: new Date().toLocaleString("zh-CN"),
    };
    const others = (store.config.removeHistory ?? []).filter((item) => item.firmwareId !== store.firmwareId);
    store.config.removeHistory = [record, ...removeHistory.value.slice(0, 9), ...others];
    await saveConfig(store.config);
    showRevokeModal.value = false;
    message.success(`已撤回 ${ids.length} 台设备`);
  } catch (e) {
    message.error(`撤回失败：${e}`);
  } finally {
    revoking.value = false;
  }
}

const columns: DataTableColumns<TangeVersionItem> = [
  { title: "版本号", key: "version_number", width: 110 },
  { title: "类型", key: "version_type", width: 88 },
  { title: "说明", key: "content", ellipsis: { tooltip: true } },
  {
    title: "操作",
    key: "action",
    width: 220,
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
            { size: "small", type: "warning", ghost: true, onClick: () => openRevoke(row) },
            { default: () => "撤回推送" },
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

/** 查询 Tange 已有版本；仅手动点刷新时显示按钮 loading */
async function doQuery(silent = false) {
  if (!store.config) return;
  if (!silent) loadingVersions.value = true;
  try {
    const res = await tangeListVersions({
      ...store.config.tange,
      firmwareId: store.firmwareId,
    });
    versions.value = res.data.list ?? [];
    if (!silent) message.success(`查询到 ${versions.value.length} 个版本`);
  } catch (e) {
    message.error(`查询失败：${e}`);
  } finally {
    if (!silent) loadingVersions.value = false;
  }
}

/** 用已有版本作为本次推送目标 */
function useVersion(row: TangeVersionItem) {
  store.newVersion = row.version_number;
  if (row.md5) store.md5 = row.md5;
  if (row.download_link) store.cdnUrl = row.download_link;
  if (row.content) {
    store.description = row.content;
    reason.value = row.content;
  }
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

/** 当前固件的取消/撤回记录 */
const removeHistory = computed(
  () => (store.config?.removeHistory ?? []).filter((item) => item.firmwareId === store.firmwareId),
);

/** 推送原因与版本说明同步 */
watch(
  () => store.description,
  (val) => {
    if (val) reason.value = val;
  },
  { immediate: true },
);

/** 每个固件批次第一次进入本步骤时自动刷新，之后只手动刷新 */
const versionsLoadedFor = ref("");

watch(
  () => [store.current, store.firmwareId, !!store.config] as const,
  ([step, firmwareId, ready]) => {
    if (step === 2 && store.description) reason.value = store.description;
    if (step !== 2 || !ready || !firmwareId) return;
    if (versionsLoadedFor.value === firmwareId) return;
    void doQuery(false).finally(() => {
      versionsLoadedFor.value = firmwareId;
    });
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
          <p class="reason-field__tip">默认与版本说明同步；这里不作为展示用，只是探鸽那边查看</p>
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

    <n-modal
      v-model:show="showRevokeModal"
      preset="card"
      :title="`撤回推送 · ${revokeTargetVersion || ''}`"
      style="width: min(860px, 92vw)"
      :bordered="false"
      size="huge"
      :segmented="{ content: true, footer: true }"
    >
      <div class="revoke-modal">
        <p v-if="!revokeDevices.length" class="fold-empty">
          本地没有这个版本的推送设备记录。只有在本工具里推送成功过的设备才会出现在这里。
        </p>
        <template v-else>
          <header class="revoke-modal__toolbar">
            <p class="revoke-modal__hint">
              共 {{ revokeRecords.length }} 次推送记录，{{ revokeDevices.length }} 台设备；已选
              {{ revokeSelectedIds.length }} 台。点击标签切换选中。
            </p>
            <n-space size="small">
              <n-button size="tiny" secondary @click="selectAllRevokeDevices">全选</n-button>
              <n-button size="tiny" secondary @click="clearRevokeDevices">清空</n-button>
            </n-space>
          </header>
          <div class="revoke-modal__tags">
            <n-tag
              v-for="id in revokeDevices"
              :key="id"
              checkable
              :checked="isRevokeSelected(id)"
              :bordered="false"
              class="revoke-modal__tag"
              @update:checked="(checked: boolean) => toggleRevokeDevice(id, checked)"
            >
              {{ id }}
            </n-tag>
          </div>
          <div v-for="(record, index) in revokeRecords" :key="index" class="revoke-modal__record">
            <span>{{ record.time }} · {{ record.deviceIds.length }} 台</span>
            <span v-if="record.reason">{{ record.reason }}</span>
          </div>
        </template>
        <n-form label-placement="top" :show-feedback="false" class="form-stack">
          <n-form-item label="取消理由">
            <n-input v-model:value="revokeReason" placeholder="如：撤回测试推送" />
          </n-form-item>
        </n-form>
      </div>
      <template #footer>
        <n-space justify="end">
          <n-button :disabled="revoking" @click="showRevokeModal = false">取消</n-button>
          <n-button
            type="warning"
            :loading="revoking"
            :disabled="!revokeSelectedIds.length"
            @click="confirmRevoke"
          >
            确认撤回（{{ revokeSelectedIds.length }}）
          </n-button>
        </n-space>
      </template>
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

.revoke-modal {
  display: flex;
  flex-direction: column;
  gap: 12px;
  min-height: 360px;

  &__toolbar {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 12px;
  }

  &__hint {
    margin: 0;
    font-size: 12px;
    color: #64748b;
    line-height: 1.5;
  }

  &__tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    max-height: min(420px, 52vh);
    overflow: auto;
    padding: 12px;
    background: #f8fafc;
    border: 1px solid #e2e8f0;
    border-radius: 4px;
  }

  &__tag {
    font-variant-numeric: tabular-nums;
  }

  &__record {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 12px;
    font-size: 11px;
    color: #94a3b8;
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
