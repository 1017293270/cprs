<script setup lang="ts">
import type { CcSwitchImportAction } from '@/components/api-key-config-modal/client'
import type { BuiltinProvider } from '@/providers/catalog'
import { ZDialog, ZIconButton, ZMenuItem, ZTooltip } from '@codex-proxy/ui'
import { AppWindow, Copy } from '@lucide/vue'
import { shallowRef } from 'vue'
import { useI18n } from 'vue-i18n'
import ProviderSelect from '@/components/ProviderSelect.vue'
import { platformIcon } from '@/providers/platformIcons'

const props = defineProps<{ provider?: BuiltinProvider }>()
const emit = defineEmits<{
  select: [provider: BuiltinProvider]
  copy: [provider: BuiltinProvider]
  closed: []
}>()
const open = defineModel<boolean>({ default: false })
const selectedProvider = shallowRef<BuiltinProvider>('openai')
const { t } = useI18n({ useScope: 'global' })

function handleAction(action: CcSwitchImportAction) {
  const provider = props.provider ?? selectedProvider.value
  if (action === 'copy')
    emit('copy', provider)
  else
    emit('select', provider)
  open.value = false
}
</script>

<template>
  <ZDialog
    v-model="open"
    :title="t('keys.configuration.importTo')"
    :description="t('keys.configuration.selectImportTool')"
    width="24rem"
    @closed="emit('closed')"
  >
    <div class="grid gap-2">
      <ProviderSelect v-if="!provider" v-model="selectedProvider" :aria-label="t('keys.configuration.platform')" />
      <div
        class="flex items-center gap-1 rounded-z-sm bg-z-fill-quaternary pr-3 shadow-z-tertiary transition-colors hover:bg-z-bg-text-hover has-focus-visible:bg-z-bg-text-hover motion-reduce:transition-none"
      >
        <ZMenuItem class="min-h-18 min-w-0 py-3 hover:bg-transparent!" @click="handleAction('open')">
          <template #icon>
            <span class="grid size-9 place-items-center rounded-z bg-z-fill-quaternary text-z-text-secondary">
              <AppWindow class="size-5" aria-hidden="true" />
            </span>
          </template>
          <span class="grid gap-1 whitespace-normal">
            <span>CC Switch</span>
            <span class="text-xs leading-5 font-normal text-z-text-secondary">{{ t('keys.configuration.ccSwitchDescription') }}</span>
          </span>
        </ZMenuItem>
        <ZTooltip :content="t('keys.configuration.copyImportLink')" placement="top">
          <ZIconButton text class="shrink-0" :aria-label="t('keys.configuration.copyImportLink')" @click="handleAction('copy')">
            <Copy class="size-4" aria-hidden="true" />
          </ZIconButton>
        </ZTooltip>
        <a
          href="https://github.com/farion1231/cc-switch"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="t('keys.configuration.viewOnGitHub', { name: 'CC Switch' })"
          class="inline-grid size-9 shrink-0 place-items-center rounded-z-sm text-z-text-tertiary outline-none transition-colors hover:text-z-text focus-visible:ring-2 focus-visible:ring-z-control-outline focus-visible:ring-inset motion-reduce:transition-none"
        >
          <component :is="platformIcon('Github')" class="size-6" aria-hidden="true" />
        </a>
      </div>
    </div>
  </ZDialog>
</template>
