<template>
  <div class="tabbed-table">
    <div class="tabs">
      <button 
        v-for="(tab, index) in tabs" 
        :key="index"
        :class="{ active: activeTab === index }"
        @click="activeTab = index"
        class="tab-button"
      >
        {{ tab.name }}
      </button>
    </div>
    
    <div class="tab-content">
      <DynamicTable 
        v-if="activeTab < tabs.length"
        :config="tabs[activeTab].config" 
        :data="tabs[activeTab].data"
        @cell-edit="handleCellEdit"
        @add-record="handleAddRecord"
        @delete-record="handleDeleteRecord"
      />
    </div>
  </div>
</template>

<script>
import DynamicTable from './DynamicTable.vue';

export default {
  name: 'TabbedTable',
  components: {
    DynamicTable
  },
  props: {
    tabs: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      activeTab: 0
    }
  },
  methods: {
    handleCellEdit(payload) {
      this.$emit('cell-edit', { tab: this.activeTab, ...payload });
    },
    
    handleAddRecord(payload) {
      this.$emit('add-record', { tab: this.activeTab, ...payload });
    },
    
    handleDeleteRecord(payload) {
      this.$emit('delete-record', { tab: this.activeTab, ...payload });
    }
  }
}
</script>

<style scoped>
.tabbed-table {
  margin: 20px 0;
}

.tabs {
  display: flex;
  border-bottom: 1px solid #ddd;
  margin-bottom: 20px;
}

.tab-button {
  padding: 10px 20px;
  background-color: #f8f9fa;
  border: 1px solid #ddd;
  border-bottom: none;
  cursor: pointer;
  margin-right: 5px;
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
}

.tab-button.active {
  background-color: #fff;
  border-bottom: 1px solid #fff;
  margin-bottom: -1px;
  font-weight: bold;
}

.tab-button:hover:not(.active) {
  background-color: #e9ecef;
}

.tab-content {
  min-height: 300px;
}
</style>