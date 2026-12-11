<script setup lang="ts">
import { computed, ref } from "vue";
import { open } from "@tauri-apps/plugin-dialog";
import { NAlert, NButton, NForm, NFormItem, NInput, NInputNumber, NRadio, NRadioGroup, NTag, useMessage } from "naive-ui";
import StepShell from "./StepShell.vue";
import { genataInsertVersion, genataListVersions, tangePublishVersion, uploadSftp } from "../api";
import { buildCdnUrl, currentGenataConfig, currentSftpConfig, store } from "../store";

const emit = defineEmits<{ (e: "next"): void }>();
const message = useMessage();

const content = ref(""); // 版本说明，同时写入 Genata 描述和 Tange
const importance = ref(2);
const versionType = ref("testing");
const running = ref(false);
const doneStep = ref(0); // 已完成的阶段，1-4
const failedStep = ref(0); // 失败停在哪一阶段
const statusText = ref("");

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

/** 从固件文件名解析版本号，如 ...-V1.0.0.5.BIN */
function parseVersionFromFilename(name: string): string {
  const matched = name.match(/-V(\d+(?:\.\d+)*)\.BIN$/i);
  return matched ? `V${matched[1]}` : "";
}

const version = computed(() => parseVersionFromFilename(localName.value));
const tangeVersion = computed(() => version.value.replace(/^V/i, ""));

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
    await tangePublishVersion(store.config.tange, {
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
