<template>
  <Select
    class="w-full @4xl/header:w-48"
    classesForInput="af-filter-dropdown-button"
    :options="selectOptions"
    :placeholder="filter.name"
    v-model="selected"
    searchDisabled
    teleportToBody
  />
</template>

<script lang="ts" setup>
import { computed } from 'vue';
import { Select } from '@/afcl';
import type { Filter } from './types';
import { useAdminforth } from '@/adminforth';
import { useFiltersStore } from '@/stores/filters';
import { AdminForthFilterOperators } from '@/types/Common';

const { list } = useAdminforth();

const props = defineProps<{
  filter: Filter,
  // an inline list passes its own store, on a list page the filters are global
  filtersStore?: any
}>();
const filtersStore = props.filtersStore ?? useFiltersStore();

const field = `_qf_${props.filter.name}`;
const selectOptions = props.filter.enum!.map(option => ({
  label: option.label,
  value: option.label
}));

// the filters store is the source of truth: it is restored from the URL and emptied by "clear filters"
const selected = computed({
  get: () => filtersStore.filters.find((f: any) => f.field === field)?.value ?? null,
  // Select emits undefined when the picked option is clicked again, setFilter then removes the filter
  set: (value) => (props.filtersStore ?? list).setFilter({
    field,
    operator: AdminForthFilterOperators.EQ,
    value,
  }),
});

</script>
