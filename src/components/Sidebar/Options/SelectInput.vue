<script setup lang="ts">
import { computed } from 'vue'
import { useStore } from '../../../store'

interface Props {
  label: string
  options: string[]
  property: string
  value?: string
}

const props = defineProps<Props>()
const emit = defineEmits(['handleChange'])

const store = useStore()
const propertyValue = computed(() => typeof props.value !== 'undefined' ? props.value : store.chart[props.property])

function updateValue(event: Event) {
  const val = (event.target as HTMLInputElement).value
  return emit('handleChange', val)
}

function formatOptionLabel(opt: string): string {
  // Font weight labels
  const fontWeightLabels: { [key: string]: string } = {
    '100': '100 - Thin',
    '200': '200 - Extra Light',
    '300': '300 - Light',
    '400': '400 - Regular',
    '500': '500 - Medium',
    '600': '600 - Semi Bold',
    '700': '700 - Bold',
    '800': '800 - Extra Bold',
    '900': '900 - Black',
  }

  if (fontWeightLabels[opt]) {
    return fontWeightLabels[opt]
  }

  // If the first letter is already uppercase, return as-is
  if (opt[0] === opt[0].toUpperCase()) {
    return opt
  }
  // Otherwise capitalize the first letter
  return `${opt[0].toLocaleUpperCase()}${opt.slice(1)}`
}
</script>

<template>
  <div class="select-input-container">
    <label :for="props.property">
      {{ props.label }}
    </label>
    <select
      :id="props.property"
      :name="props.property"
      :value="propertyValue"
      @change="updateValue"
    >
      <option v-for="opt in props.options" :key="opt" :value="opt">
        {{ formatOptionLabel(opt) }}
      </option>
    </select>
  </div>
</template>

<style scoped>
.select-input-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

select {
  display: inline;
  width: 60px;
  border: none;
  min-width: 120px;
}

select:hover {
  cursor: pointer;
}
</style>
