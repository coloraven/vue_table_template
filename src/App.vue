<template>
  <div class="table-container">
    <h1>Vue Table Template</h1>
    
    <TabbedTable 
      :tabs="tableTabs"
      @cell-edit="handleCellEdit"
      @add-record="handleAddRecord"
      @delete-record="handleDeleteRecord"
    />
  </div>
</template>

<script>
import DynamicTable from './components/DynamicTable.vue'
import TabbedTable from './components/TabbedTable.vue'

export default {
  name: 'App',
  components: {
    DynamicTable,
    TabbedTable
  },
  data() {
    return {
      // 示例选项卡配置
      tableTabs: [
        {
          name: 'User List',
          config: {
            columns: [
              { key: 'id', label: 'ID', type: 'number', sortable: true, filterable: true, widthLimit: 100 },
              { key: 'name', label: 'Name', type: 'string', sortable: true, filterable: true },
              { key: 'email', label: 'Email', type: 'string', sortable: true, filterable: true },
              { key: 'age', label: 'Age', type: 'number', sortable: true, filterable: true }
            ],
            pagination: {
              enabled: true,
              pageSize: 10
            },
            editable: {
              enabled: true,
              confirmBeforeSave: true
            },
            search: {
              enabled: true,
              regexEnabled: true
            },
            styling: {
              fontFamily: 'Microsoft YaHei',
              headerBold: true,
              oddRowColor: '#f9f9f9',
              evenRowColor: '#ffffff',
              hoverRowColor: '#e6f3ff'
            },
            numbering: true,
            modal: {
              enabled: true,
              horizontalView: false
            }
          },
          data: [
            { id: 1, name: 'Zhang San', email: 'zhangsan@example.com', age: 25 },
            { id: 2, name: 'Li Si', email: 'lisi@example.com', age: 30 },
            { id: 3, name: 'Wang Wu', email: 'wangwu@example.com', age: 28 }
          ]
        },
        {
          name: 'Product List',
          config: {
            columns: [
              { key: 'id', label: 'Product ID', type: 'number', sortable: true, filterable: true },
              { key: 'name', label: 'Product Name', type: 'string', sortable: true, filterable: true },
              { key: 'price', label: 'Price', type: 'number', sortable: true, filterable: true },
              { key: 'stock', label: 'Stock', type: 'number', sortable: true, filterable: true }
            ],
            pagination: {
              enabled: true,
              pageSize: 10
            },
            editable: {
              enabled: true,
              confirmBeforeSave: true
            },
            search: {
              enabled: true,
              regexEnabled: true
            },
            styling: {
              fontFamily: 'Microsoft YaHei',
              headerBold: true,
              oddRowColor: '#f9f9f9',
              evenRowColor: '#ffffff',
              hoverRowColor: '#e6f3ff'
            },
            numbering: true,
            modal: {
              enabled: true,
              horizontalView: false
            }
          },
          data: [
            { id: 1, name: 'Laptop', price: 5999, stock: 50 },
            { id: 2, name: 'Phone', price: 3999, stock: 100 },
            { id: 3, name: 'Tablet', price: 2999, stock: 30 }
          ]
        }
      ]
    }
  },
  methods: {
    handleCellEdit({ tab, row, key, oldValue, newValue }) {
      console.log('Editing cell:', { tab, row, key, oldValue, newValue });
      // 实际应用中这里会发送请求到后端更新数据
      alert(`Update data: ${key} from "${oldValue}" to "${newValue}"`);
    },
    
    handleAddRecord({ tab, record }) {
      console.log('Adding record:', { tab, record });
      // 实际应用中这里会发送请求到后端添加数据
      alert(`Add record: ${JSON.stringify(record)}`);
    },
    
    handleDeleteRecord({ tab, record }) {
      console.log('Deleting record:', { tab, record });
      // 实际应用中这里会发送请求到后端删除数据
      alert(`Delete record ID: ${record.id}`);
    }
  }
}
</script>

<style scoped>
.table-container {
  padding: 20px;
}
</style>