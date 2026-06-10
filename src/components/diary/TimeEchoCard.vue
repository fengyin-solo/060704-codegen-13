<script setup lang="ts">
import { computed } from 'vue'
import type { TimeEcho } from '@/types'
import { ECHO_MOOD_NAMES, ECHO_MOOD_COLORS, ECHO_MOOD_ICONS, ARCHIVE_REASON_NAMES } from '@/types'
import { pluginLoader } from '@/engine/PluginLoader'

interface Props {
  echo: TimeEcho
  selected?: boolean
}

const props = defineProps<Props>()
const emit = defineEmits<{
  (e: 'select', echoId: string): void
  (e: 'delete', echoId: string): void
}>()

const moodColor = computed(() => ECHO_MOOD_COLORS[props.echo.mood])
const moodName = computed(() => ECHO_MOOD_NAMES[props.echo.mood])
const moodIcon = computed(() => ECHO_MOOD_ICONS[props.echo.mood])
const archiveReasonName = computed(() => ARCHIVE_REASON_NAMES[props.echo.archiveReason])

const diaryTypeName = computed(() => {
  const dt = pluginLoader.getDiaryType(props.echo.diaryType)
  return dt?.name || '未知'
})

const lifespanDisplay = computed(() => {
  const units = Math.floor(props.echo.diaryLifespan / 100)
  return `${units} 时间单位`
})

function handleClick() {
  emit('select', props.echo.id)
}

function handleDelete(e: Event) {
  e.stopPropagation()
  emit('delete', props.echo.id)
}
</script>

<template>
  <div
    class="time-echo-card rounded-lg cursor-pointer transition-all p-4"
    :class="{ 'time-echo-card-selected': selected }"
    :style="{ borderLeftColor: moodColor }"
    @click="handleClick"
  >
    <div class="flex items-start gap-3">
      <div
        class="w-10 h-10 rounded-lg flex items-center justify-center text-xl shrink-0"
        :style="{ backgroundColor: moodColor + '20', border: `1px solid ${moodColor}40` }"
      >
        {{ moodIcon }}
      </div>

      <div class="flex-1 min-w-0">
        <div class="flex items-center gap-2 mb-1">
          <h3
            class="font-vt323 text-base truncate"
            :style="{ color: selected ? moodColor : '#fff' }"
          >
            {{ echo.diaryTitle }}
          </h3>
          <span
            class="px-2 py-0.5 rounded text-xs font-vt323 whitespace-nowrap"
            :style="{ backgroundColor: moodColor + '20', color: moodColor, border: `1px solid ${moodColor}40` }"
          >
            {{ moodName }}
          </span>
        </div>

        <p class="text-gray-400 text-xs font-vt323 line-clamp-2 mb-2">
          {{ echo.echoText }}
        </p>

        <div class="flex items-center gap-3 text-xs text-gray-500 font-vt323">
          <span>类型: {{ diaryTypeName }}</span>
          <span>寿命: {{ lifespanDisplay }}</span>
          <span>归因: {{ archiveReasonName }}</span>
          <span v-if="echo.repairCount > 0" class="text-diary-gold">
            修复 {{ echo.repairCount }} 次
          </span>
        </div>
      </div>

      <button
        class="text-gray-600 hover:text-red-400 transition-colors text-sm shrink-0"
        title="删除回声"
        @click="handleDelete"
      >
        ✕
      </button>
    </div>
  </div>
</template>

<style scoped>
.time-echo-card {
  @apply bg-gray-900/60 border-2 border-gray-700;
  border-left: 3px solid;
}

.time-echo-card:hover {
  opacity: 1;
  transform: translateY(-1px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.3);
}

.time-echo-card-selected {
  box-shadow: 0 0 20px v-bind(moodColor + '40');
  border-color: v-bind(moodColor + '60');
}

.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
