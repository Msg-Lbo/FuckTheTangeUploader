<script setup lang="ts">
import { computed, h, ref, watch } from "vue";
import { open } from "@tauri-apps/plugin-dialog";
import {
  NAlert,
  NButton,
  NDataTable,
  NForm,
  NFormItem,
  NInput,
  NInputNumber,
  NModal,
  NRadio,
  NRadioGroup,
  NSpace,
  NTag,
  useMessage,
} from "naive-ui";
import type { DataTableColumns } from "naive-ui";
import StepShell from "./StepShell.vue";
import {
  genataInsertVersion,
  genataListVersions,
  sftpDeleteFile,
  sftpListFiles,
  sftpRemoteMd5,
  tangeListVersions,
  tangePublishVersion,
  uploadSftp,
} from "../api";
import { buildCdnUrl, currentGenataConfig, currentSftpConfig, store } from "../store";
import type { SftpFileEntry } from "../types";

const emit = defineEmits<{ (e: "next"): void }>();
const message = useMessage();

const content = ref(store.description || ""); // 版本说明，同时写入 Genata / 探鸽 / 推送原因
const importance = ref(2);
const versionType = ref("testing");

watch(content, (val) => {
  store.description = val;
});
const running = ref(false);
const doneStep = ref(0); // 已完成的阶段，1-4
const failedStep = ref(0); // 失败停在哪一阶段
const statusText = ref("");
const remoteFiles = ref<SftpFileEntry[]>([]);
const registeredNames = ref<Set<string>>(new Set());
const listing = ref(false);
const registeringName = ref("");
const deletingName = ref("");
const deleteTarget = ref("");
const showDeleteConfirm = ref(false);

const stages = [
  { id: 1, label: "上传固件并计算 MD5" },
  { id: 2, label: "查询最新版本" },
  { id: 3, label: "登记到探鸽" },
];

let waitTimer = 0;

function formatElapsed(ms: number): string {
  const total = Math.max(0, Math.floor(ms / 1000));
  const minutes = Math.floor(total / 60);
  const seconds = total % 60;
  return `${minutes}:${String(seconds).padStart(2, "0")}`;
}

/** 探鸽登记通常要 4～5 分钟，持续刷新已等待时间 */
function beginTangeWait() {
  const started = Date.now();
  const tick = () => {
    statusText.value = `正在登记到探鸽，通常需要 4～5 分钟（已等待 ${formatElapsed(Date.now() - started)}）`;
  };
  tick();
  waitTimer = window.setInterval(tick, 1000);
}

function endTangeWait() {
  if (!waitTimer) return;
  window.clearInterval(waitTimer);
  waitTimer = 0;
}

/** 从路径提取文件名 */
function baseName(p: string): string {
  return p.split(/[\\/]/).pop() ?? "";
}

const localName = computed(() => (store.localPath ? baseName(store.localPath) : ""));

/**
 * 从固件文件名解析版本号：匹配 V/v 开头的数字版本
 * 如 V1.0.0.20、v1.0.0.5；同一文件名有多处时取数字段最多的
 */
function parseVersionFromFilename(name: string): string {
  const matches = [...name.matchAll(/[Vv](\d+(?:\.\d+)*)/g)];
  if (!matches.length) return "";
  const best = matches.reduce((current, item) =>
    item[1].split(".").length >= current[1].split(".").length ? item : current,
  );
  return `V${best[1]}`;
}

const version = computed(() => parseVersionFromFilename(localName.value));
const tangeVersion = computed(() => version.value.replace(/^V/i, ""));

function formatSize(size: number): string {
  if (size < 1024) return `${size} B`;
  if (size < 1024 * 1024) return `${(size / 1024).toFixed(1)} KB`;
  return `${(size / 1024 / 1024).toFixed(1)} MB`;
}

/** 探鸽版本号（不带 V） */
function toTangeVersion(v: string): string {
  return v.replace(/^V/i, "");
}

/** 当前 Tange 配置（固件 ID 跟顶栏批次走） */
function currentTangeConfig() {
  return {
    ...store.config!.tange,
    firmwareId: store.firmwareId,
  };
}

/** 列出当前固件目录里的 .BIN，并对照探鸽是否已经登记 */
async function loadRemote() {
  if (!store.config || !store.firmwareId) return;
  listing.value = true;
  try {
    const sftpCfg = currentSftpConfig();
    const [filesResult, tangeResult] = await Promise.allSettled([
      sftpListFiles(sftpCfg, sftpCfg.remoteDir),
      tangeListVersions(currentTangeConfig()),
    ]);
    if (filesResult.status === "fulfilled") {
      remoteFiles.value = filesResult.value
        .filter((item) => !item.isDir && /\.bin$/i.test(item.name))
        .sort((a, b) => a.name.localeCompare(b.name));
    } else {
      message.error(`读取服务器文件失败：${filesResult.reason}`);
    }
    if (tangeResult.status === "fulfilled") {
      registeredNames.value = new Set(
        (tangeResult.value.data.list ?? []).map((item) => toTangeVersion(item.version_number).toLowerCase()),
      );
    } else {
      message.error(`查询探鸽登记状态失败：${tangeResult.reason}`);
    }
  } finally {
    listing.value = false;
  }
}

/**
 * 把服务器上已有的固件登记到探鸽（必要时先补 CDN 登记）
 * 不再上传，MD5 直接从远程文件计算
 */
async function registerRemote(name: string) {
  if (!store.config) return message.error("请先配置账号信息");
  const fileVersion = parseVersionFromFilename(name);
  if (!fileVersion) return message.error("文件名需包含版本号，如 ...-V1.0.0.5.BIN");
  const tangeVersion = toTangeVersion(fileVersion);
  if (registeredNames.value.has(tangeVersion.toLowerCase())) {
    return message.info(`探鸽已有版本 ${tangeVersion}`);
  }
  if (!content.value.trim()) return message.error("请先填写版本说明");

  registeringName.value = name;
  running.value = true;
  failedStep.value = 0;
  doneStep.value = 0;
  store.remoteFilename = name;
  store.newVersion = fileVersion;
  store.description = content.value;
  store.localPath = "";

  try {
    statusText.value = `正在计算 ${name} 的 MD5…`;
    store.md5 = await sftpRemoteMd5(currentSftpConfig(), name);
    doneStep.value = 1;

    statusText.value = "正在查询最新版本…";
    const list = await genataListVersions(currentGenataConfig());
    const latest = list.reduce<(typeof list)[number] | null>(
      (current, item) => (!current || item.id > current.id ? item : current),
      null,
    );
    store.latestPId = latest?.id ?? 0;
    store.latestVersion = latest?.version ?? "";
    doneStep.value = 2;

    const same = list.find((item) => item.version === fileVersion || item.filename === name);
    const sameFile = !!same?.md5 && same.md5.toLowerCase() === store.md5.toLowerCase();
    beginTangeWait();
    if (same && sameFile) {
      store.cdnUrl = buildCdnUrl(same.filename || name);
    } else {
      await genataInsertVersion(currentGenataConfig(), fileVersion, name, store.latestPId, content.value);
      store.cdnUrl = buildCdnUrl(name);
    }
    await tangePublishVersion(currentTangeConfig(), {
      firmwareId: store.firmwareId,
      versionNumber: tangeVersion,
      versionType: versionType.value,
      downloadLink: store.cdnUrl,
      md5: store.md5,
      content: content.value,
      importance: importance.value ?? 2,
    });
    endTangeWait();
    doneStep.value = 3;
    statusText.value = `登记成功：${store.firmwareId} / ${tangeVersion}`;
    message.success(`已登记到探鸽：${tangeVersion}`);
    emit("next");
  } catch (e) {
    endTangeWait();
    failedStep.value = doneStep.value + 1;
    statusText.value = `${e}`;
    message.error(`登记失败：${e}`);
  } finally {
    registeringName.value = "";
    running.value = false;
  }
}

function askDelete(name: string) {
  deleteTarget.value = name;
  showDeleteConfirm.value = true;
}

async function confirmDelete() {
  if (!deleteTarget.value || !store.config) return;
  const name = deleteTarget.value;
  deletingName.value = name;
  try {
    await sftpDeleteFile(currentSftpConfig(), name);
    message.success(`已删除 ${name}`);
    await loadRemote();
  } catch (e) {
    message.error(`删除失败：${e}`);
  } finally {
    deletingName.value = "";
  }
}

const remoteColumns = computed<DataTableColumns<SftpFileEntry>>(() => {
  const busyName = registeringName.value;
  const removingName = deletingName.value;
  const publishRunning = running.value;
  const registered = registeredNames.value;
  return [
  { title: "文件名", key: "name", ellipsis: { tooltip: true } },
  { title: "版本", key: "version", width: 110, render: (row) => parseVersionFromFilename(row.name) || "—" },
  { title: "大小", key: "size", width: 90, render: (row) => formatSize(row.size) },
  {
    title: "探鸽",
    key: "tange",
    width: 88,
    render: (row) => {
      const ver = toTangeVersion(parseVersionFromFilename(row.name));
      if (!ver) return "无版本号";
      return registered.has(ver.toLowerCase()) ? "已登记" : "未登记";
    },
  },
  {
    title: "操作",
    key: "action",
    width: 180,
    render: (row) => {
      const fileVersion = parseVersionFromFilename(row.name);
      const ver = toTangeVersion(fileVersion);
      const already = !!ver && registered.has(ver.toLowerCase());
      const canRegister = !!ver && !already && !publishRunning;
      return h(NSpace, { size: "small" }, {
        default: () => [
          h(
            NButton,
            {
              size: "small",
              type: already ? "success" : "primary",
              disabled: !canRegister,
              loading: busyName === row.name,
              title: !ver
                ? "文件名需包含版本号，如 ...-V1.0.0.5.BIN"
                : already
                  ? `探鸽已有版本 ${ver}`
                  : "登记到探鸽",
              onClick: () => registerRemote(row.name),
            },
            { default: () => (already ? "已登记" : "登记到探鸽") },
          ),
          h(
            NButton,
            {
              size: "small",
              type: "error",
              ghost: true,
              disabled: publishRunning,
              loading: removingName === row.name,
              onClick: () => askDelete(row.name),
            },
            { default: () => "删除" },
          ),
        ],
      });
    },
  },
];
});

function stageClass(id: number): string {
  if (failedStep.value === id) return "is-fail";
  if (doneStep.value >= id) return "is-done";
  if (running.value && doneStep.value + 1 === id) return "is-run";
  return "";
}

/** 选择本地 Bin 文件，文件名即远程文件名 */
async function pickFile() {
  const path = await open({
    multiple: false,
    filters: [{ name: "固件文件", extensions: ["bin", "BIN"] }],
  });
  if (typeof path !== "string") return;
  store.localPath = path;
  store.remoteFilename = baseName(path);
  store.newVersion = parseVersionFromFilename(store.remoteFilename);
  store.md5 = "";
  store.cdnUrl = "";
  store.latestPId = 0;
  doneStep.value = 0;
  failedStep.value = 0;
  statusText.value = "";
}

/**
 * 一次做完：SFTP 上传 → 查 p_id → CDN 登记 → Tange 登记
 * 同一文件且 MD5 一致时跳过已完成的上传和 CDN 登记，方便中途失败后重试
 */
async function doPublish() {
  if (!store.config) return message.error("请先配置账号信息");
  if (!store.firmwareId) return message.error("请先在顶部选择固件 ID");
  if (!store.localPath) return message.error("请先选择本地文件");
  if (!version.value) return message.error("文件名需包含版本号，如 ...-V1.0.0.5.BIN");
  if (!content.value.trim()) return message.error("请先填写版本说明");

  const filename = localName.value;
  const alreadyUploaded = !!store.md5 && store.remoteFilename === filename;
  running.value = true;
  failedStep.value = 0;
  doneStep.value = 0;
  store.remoteFilename = filename;
  store.newVersion = version.value;
  store.description = content.value;

  try {
    if (alreadyUploaded) {
      doneStep.value = 1;
    } else {
      statusText.value = "正在上传并计算 MD5…";
      store.md5 = await uploadSftp(store.localPath, filename, currentSftpConfig());
      doneStep.value = 1;
    }

    statusText.value = "正在查询最新版本…";
    const list = await genataListVersions(currentGenataConfig());
    const latest = list.reduce<(typeof list)[number] | null>(
      (current, item) => (!current || item.id > current.id ? item : current),
      null,
    );
    store.latestPId = latest?.id ?? 0;
    store.latestVersion = latest?.version ?? "";
    doneStep.value = 2;

    const same = list.find((item) => item.version === version.value || item.filename === filename);
    const sameFile = !!same?.md5 && same.md5.toLowerCase() === store.md5.toLowerCase();
    beginTangeWait();
    if (same && sameFile) {
      store.cdnUrl = buildCdnUrl(same.filename || filename);
    } else {
      await genataInsertVersion(
        currentGenataConfig(),
        version.value,
        filename,
        store.latestPId,
        content.value,
      );
      store.cdnUrl = buildCdnUrl(filename);
    }
    await tangePublishVersion(currentTangeConfig(), {
      firmwareId: store.firmwareId,
      versionNumber: tangeVersion.value,
      versionType: versionType.value,
      downloadLink: store.cdnUrl,
      md5: store.md5,
      content: content.value,
      importance: importance.value ?? 2,
    });
    endTangeWait();
    doneStep.value = 3;
    statusText.value = `登记成功：${store.firmwareId} / ${tangeVersion.value}`;
    message.success("登记成功");
    emit("next");
  } catch (e) {
    endTangeWait();
    failedStep.value = doneStep.value + 1;
    statusText.value = `${e}`;
    message.error(`${e}`);
  } finally {
    running.value = false;
  }
}

/** 每个固件批次第一次进入本步骤时自动刷新，之后只手动刷新 */
const remoteLoadedFor = ref("");

watch(
  () => [store.current, store.firmwareId, !!store.config] as const,
  ([step, firmwareId, ready]) => {
    if (step !== 1 || !ready || !firmwareId) return;
    if (remoteLoadedFor.value === firmwareId) return;
    void loadRemote().finally(() => {
      remoteLoadedFor.value = firmwareId;
    });
  },
  { immediate: true },
);
</script>

<template>
  <StepShell title="发布新版本" desc="上传后会登记到探鸽，这一步通常需要 4～5 分钟">
    <template #extra>
      <n-tag :bordered="false" type="info">{{ version || "未识别版本号" }}</n-tag>
    </template>

    <button type="button" class="file-drop" :disabled="running" @click="pickFile">
      <span class="file-drop__title">{{ localName || "点击选择本地固件" }}</span>
      <span class="file-drop__hint">{{ store.localPath || "仅支持 .BIN，文件名需带版本号，如 ...-V1.0.0.5.BIN" }}</span>
    </button>

    <n-alert v-if="localName && !version" type="warning" :bordered="false">
      文件名里没有版本号，无法继续。请使用形如 GENATA_xxx-V1.0.0.5.BIN 的文件。
    </n-alert>

    <section class="remote">
      <header class="remote__head">
        <span class="remote__title">服务器上的固件</span>
        <n-button size="small" :loading="listing" :disabled="running" @click="loadRemote">刷新</n-button>
      </header>
      <p class="remote__hint">包含手动上传到 {{ store.serverDir || "当前目录" }} 的 .BIN。点「登记到探鸽」会算 MD5 并登记，通常需要 4～5 分钟，不会再上传。</p>
      <n-data-table
        v-if="remoteFiles.length"
        :columns="remoteColumns"
        :data="remoteFiles"
        :bordered="true"
        :striped="true"
        size="small"
        :loading="listing"
        :max-height="220"
      />
      <p v-else class="remote__empty">{{ listing ? "正在读取…" : "这个目录下还没有 .BIN 文件" }}</p>
    </section>

    <n-form label-placement="left" label-width="80" :show-feedback="false" class="pub-form">
      <n-form-item label="版本类型">
        <n-radio-group v-model:value="versionType" :disabled="running">
          <n-radio value="testing">testing</n-radio>
          <n-radio value="release">release</n-radio>
        </n-radio-group>
      </n-form-item>
      <n-form-item label="重要性">
        <n-input-number v-model:value="importance" :min="1" :max="3" :disabled="running" style="width: 120px" />
      </n-form-item>
      <n-form-item label="版本说明">
        <div class="content-field">
          <n-input
            v-model:value="content"
            type="textarea"
            placeholder="版本说明"
            :disabled="running"
            :autosize="{ minRows: 3, maxRows: 6 }"
          />
          <p class="content-field__tip">当前版本说明会显示到 app 的检查更新处，并同时作为 CDN 登记描述</p>
        </div>
      </n-form-item>
    </n-form>

    <ol v-if="running || doneStep || failedStep" class="stages">
      <li v-for="stage in stages" :key="stage.id" :class="stageClass(stage.id)">
        <span class="stages__mark">{{ doneStep >= stage.id ? "✓" : failedStep === stage.id ? "!" : stage.id }}</span>
        <span>{{ stage.label }}</span>
      </li>
    </ol>
    <p v-if="statusText" class="status-text" :class="{ 'is-fail': !!failedStep }">{{ statusText }}</p>

    <n-modal
      v-model:show="showDeleteConfirm"
      preset="dialog"
      title="确认删除"
      positive-text="确认删除"
      negative-text="取消"
      @positive-click="confirmDelete"
    >
      确认删除服务器上的 {{ deleteTarget }}？删除后无法恢复。
    </n-modal>

    <template #footer>
      <n-button type="primary" :loading="running" :disabled="!version" @click="doPublish">上传并登记</n-button>
      <span class="spacer" />
      <n-button :disabled="running" @click="emit('next')">去推送</n-button>
    </template>
  </StepShell>
</template>

<style scoped lang="scss">
.file-drop {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  width: 100%;
  min-height: 96px;
  padding: 16px 20px;
  border: 1.5px dashed #94a3b8;
  border-radius: 6px;
  background: #f8fafc;
  cursor: pointer;
  color: inherit;
  font-family: inherit;
  appearance: none;

  &:hover:not(:disabled) {
    border-color: #0e7490;
    background: #ecfeff;
  }

  &:disabled {
    cursor: default;
    opacity: 0.7;
  }

  &__title {
    font-size: 14px;
    font-weight: 600;
    color: #0f172a;
  }

  &__hint {
    font-size: 12px;
    color: #64748b;
    word-break: break-all;
    text-align: center;
  }
}

.remote {
  &__head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  &__title {
    font-size: 13px;
    font-weight: 600;
    color: #0f172a;
  }

  &__hint,
  &__empty {
    margin: 8px 0 0;
    font-size: 12px;
    color: #64748b;
    line-height: 1.4;
  }
}

.pub-form {
  display: grid;
  grid-template-columns: 1fr 180px;
  gap: 14px 20px;

  :deep(.n-form-item) {
    margin-bottom: 0;
  }

  :deep(.n-form-item:last-child) {
    grid-column: 1 / -1;
  }
}

.content-field {
  width: 100%;

  &__tip {
    margin: 6px 0 0;
    font-size: 12px;
    color: #64748b;
    line-height: 1.4;
  }
}

.stages {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin: 0;
  padding: 0;
  list-style: none;

  li {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 13px;
    color: #64748b;
  }

  &__mark {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 18px;
    height: 18px;
    border-radius: 999px;
    background: #e2e8f0;
    font-size: 11px;
    font-weight: 700;
  }

  .is-done {
    color: #047857;

    .stages__mark {
      background: #d1fae5;
      color: #047857;
    }
  }

  .is-run {
    color: #0e7490;
    font-weight: 600;

    .stages__mark {
      background: #cffafe;
      color: #0e7490;
    }
  }

  .is-fail {
    color: #b91c1c;

    .stages__mark {
      background: #fee2e2;
      color: #b91c1c;
    }
  }
}

.status-text {
  margin: 0;
  font-size: 12px;
  color: #334155;
  word-break: break-all;

  &.is-fail {
    color: #b91c1c;
  }
}

.spacer {
  flex: 1;
}
</style>
