<script setup lang="ts">
import { MIGRATION_NOTICE } from '~/data/migrationNotice';

// 服务端没有 localStorage：先按展示渲染，挂载后再按用户此前的选择收起，
// 与 ThemeToggle 同一套 hydration 处理；无 JS 时公告照常可见。
const DISMISS_KEY = 'openpidanui:migration-banner-dismissed';
const visible = ref(true);

onMounted(() => {
  try {
    visible.value = window.localStorage.getItem(DISMISS_KEY) !== '1';
  } catch {
    // 隐私模式禁用存储时保持展示
  }
});

function dismiss() {
  visible.value = false;
  try {
    window.localStorage.setItem(DISMISS_KEY, '1');
  } catch {
    // 存储不可用时只在本次会话收起
  }
}
</script>

<template>
  <div
    v-if="visible"
    role="region"
    aria-label="站点迁移公告"
    class="border-b border-brand-200 bg-brand-50 text-brand-950 dark:border-brand-900 dark:bg-brand-950 dark:text-brand-50"
  >
    <UContainer class="flex items-center gap-3 py-2.5">
      <UIcon name="i-lucide-circle-alert" class="size-4 shrink-0" aria-hidden="true" />
      <p class="min-w-0 flex-1 text-sm leading-snug">
        {{ MIGRATION_NOTICE.bannerText }}
        <a
          :href="MIGRATION_NOTICE.destination"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center gap-0.5 font-medium underline underline-offset-2 hover:text-brand-700 dark:hover:text-brand-300"
        >
          了解详情
          <UIcon name="i-lucide-arrow-up-right" class="size-3" aria-hidden="true" />
        </a>
      </p>
      <UButton
        icon="i-lucide-x"
        color="neutral"
        variant="ghost"
        size="xs"
        square
        aria-label="关闭公告横幅"
        @click="dismiss"
      />
    </UContainer>
  </div>
</template>
