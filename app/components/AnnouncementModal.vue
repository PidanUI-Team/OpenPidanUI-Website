<script setup lang="ts">
import { MIGRATION_NOTICE } from '~/data/migrationNotice';

// 公告弹窗只在每个新会话首次访问时弹出一次；关闭后记入 sessionStorage，
// 避免站内跳转或刷新反复打扰。服务端没有 sessionStorage，先按关闭渲染，
// 挂载后再决定是否打开，与 ThemeToggle 同一套 hydration 处理。
const SEEN_KEY = 'openpidanui:migration-notice-seen';
const open = ref(false);

onMounted(() => {
  try {
    if (window.sessionStorage.getItem(SEEN_KEY) !== '1') open.value = true;
  } catch {
    // 隐私模式禁用存储时本次访问照常弹出
    open.value = true;
  }
});

// 无论点按钮、Esc 还是点遮罩关闭，都记一次已读，避免本次会话内反复弹出。
function onOpenChange(value: boolean) {
  open.value = value;
  if (!value) {
    try {
      window.sessionStorage.setItem(SEEN_KEY, '1');
    } catch {
      // 存储不可用时仅在本次会话不再弹出
    }
  }
}
</script>

<template>
  <UModal :open="open" title="站点迁移公告" :close="false" @update:open="onOpenChange">
    <template #body>
      <div class="space-y-4 text-sm leading-relaxed text-muted">
        <UAlert
          color="primary"
          variant="soft"
          icon="i-lucide-megaphone"
          title="OpenPidanUI 官网将合并至蛋仔资源站"
          description="因架构调整原因，本站将于 2027 年 1 月 1 日关闭。"
        />
        <p>你可以在蛋仔资源站找到 OpenPidanUI 的全部组件资源，后续更新与下载也会迁移到新站。</p>
        <ul class="space-y-2">
          <li class="flex items-start gap-2">
            <UIcon name="i-lucide-globe" class="mt-0.5 size-4 shrink-0" aria-hidden="true" />
            <span>
              蛋仔资源站：
              <a
                :href="MIGRATION_NOTICE.destination"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-0.5 text-primary underline underline-offset-2"
              >
                {{ MIGRATION_NOTICE.destination }}
                <UIcon name="i-lucide-arrow-up-right" class="size-3" aria-hidden="true" />
              </a>
            </span>
          </li>
          <li class="flex items-start gap-2">
            <UIcon name="i-lucide-git-branch" class="mt-0.5 size-4 shrink-0" aria-hidden="true" />
            <span>
              项目仓库：
              <a
                :href="MIGRATION_NOTICE.destinationRepo"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-0.5 break-all text-primary underline underline-offset-2"
              >
                {{ MIGRATION_NOTICE.destinationRepo }}
                <UIcon name="i-lucide-arrow-up-right" class="size-3" aria-hidden="true" />
              </a>
            </span>
          </li>
        </ul>
      </div>
    </template>

    <template #footer>
      <div class="flex justify-end gap-2">
        <UButton
          label="前往蛋仔资源站"
          color="primary"
          trailing-icon="i-lucide-arrow-up-right"
          :to="MIGRATION_NOTICE.destination"
          target="_blank"
        />
        <UButton label="我知道了" color="neutral" variant="subtle" @click="onOpenChange(false)" />
      </div>
    </template>
  </UModal>
</template>
