<template>
  <div class="dynamic-table">
    <!-- 控制按钮 -->
    <div class="controls">
      <button @click="showAddForm" class="add-btn">添加记录</button>
    </div>

    <!-- 搜索框 -->
    <div v-if="config.search?.enabled" class="search-box">
      <input 
        v-model="searchText" 
        placeholder="搜索..." 
        @input="handleSearch"
        class="search-input"
      />
      <span v-if="config.search.regexEnabled" class="regex-hint">支持正则表达式</span>
    </div>

    <!-- 表格容器 -->
    <div class="table-wrapper" ref="tableWrapper">
      <table 
        :style="{ fontFamily: config.styling?.fontFamily || 'Microsoft YaHei' }"
        class="table"
      >
        <!-- 表头 -->
        <thead>
          <tr>
            <!-- 序号列 -->
            <th v-if="config.numbering" class="header-cell numbering">#</th>
            
            <!-- 数据列 -->
            <th 
              v-for="column in config.columns" 
              :key="column.key"
              :style="getHeaderStyle(column)"
              class="header-cell"
              @click="column.sortable && sortColumn(column.key)"
            >
              {{ column.label }}
              <span v-if="column.sortable" class="sort-indicator">
                <span 
                  class="sort-arrow" 
                  :class="{ active: sortKey === column.key && sortOrder === 'asc' }"
                >▲</span>
                <span 
                  class="sort-arrow" 
                  :class="{ active: sortKey === column.key && sortOrder === 'desc' }"
                >▼</span>
              </span>
            </th>
            
            <!-- 操作列 -->
            <th v-if="config.editable?.enabled" class="header-cell actions">操作</th>
          </tr>
        </thead>
        
        <!-- 表体 -->
        <tbody>
          <tr 
            v-for="(row, index) in displayedData" 
            :key="row.id || index"
            :style="getRowStyle(index)"
            @mouseenter="hoveredRow = index"
            @mouseleave="hoveredRow = null"
            @click="config.modal?.enabled && showDetailDrawer(row)"
            class="data-row"
          >
            <!-- 序号 -->
            <td v-if="config.numbering" class="data-cell numbering">
              {{ getCurrentPageFirstIndex() + index + 1 }}
            </td>
            
            <!-- 数据单元格 -->
            <td 
              v-for="column in config.columns" 
              :key="column.key"
              :style="getCellStyle(column)"
              :class="{ 'editable': config.editable?.enabled }"
              @dblclick="config.editable?.enabled && startEdit(row, column.key, $event)"
              @keydown.ctrl.c="copyCellContent($event, row[column.key])"
              class="data-cell"
              :data-label="column.label"
            >
              <span v-html="highlightSearchText(formatValue(row[column.key]))" @dblclick.stop></span>
            </td>
            
            <!-- 操作单元格 -->
            <td v-if="config.editable?.enabled" class="data-cell actions">
              <button @click.stop="deleteRow(row)" class="delete-btn">删除</button>
            </td>
          </tr>
        </tbody>
      </table>
      
      <!-- 分页控件 -->
      <div v-if="config.pagination?.enabled" class="pagination">
        <button 
          @click="currentPage > 1 && currentPage--" 
          :disabled="currentPage === 1"
          class="page-btn"
        >
          上一页
        </button>
        <span class="page-info">
          第 {{ currentPage }} 页，共 {{ totalPages }} 页
        </span>
        <button 
          @click="currentPage < totalPages && currentPage++" 
          :disabled="currentPage === totalPages"
          class="page-btn"
        >
          下一页
        </button>
      </div>
    </div>
    
    <!-- 添加记录表单模态框 -->
    <div v-if="showAddFormFlag" class="modal-overlay" @click="showAddFormFlag = false">
      <div class="modal-content" @click.stop>
        <h3>添加记录</h3>
        <div class="add-form">
          <div 
            v-for="column in config.columns" 
            :key="'add-' + column.key"
            class="form-group"
          >
            <label>{{ column.label }}:</label>
            <input 
              v-model="newRecord[column.key]" 
              :type="column.type === 'number' ? 'number' : 'text'"
              class="form-control"
            />
          </div>
        </div>
        <div class="edit-buttons">
          <button @click="saveNewRecord" class="save-btn">保存</button>
          <button @click="showAddFormFlag = false" class="cancel-btn">取消</button>
        </div>
      </div>
    </div>
    
    <!-- 抽屉详情 -->
    <div v-if="showDrawer && config.modal?.enabled" class="drawer-overlay" @click="showDrawer = false">
      <div class="drawer-content" @click.stop :class="{ 'drawer-open': showDrawer }">
        <div class="drawer-header">
          <h3>详细信息</h3>
          <button @click="showDrawer = false" class="drawer-close">×</button>
        </div>
        <div class="drawer-body">
          <div v-if="!config.modal?.horizontalView" class="vertical-detail">
            <div 
              v-for="column in config.columns" 
              :key="column.key"
              class="detail-item"
            >
              <strong>{{ column.label }}:</strong>
              <span>{{ selectedRow[column.key] }}</span>
            </div>
          </div>
          <div v-else class="horizontal-detail">
            <table>
              <tbody>
                <tr v-for="column in config.columns" :key="column.key">
                  <th>{{ column.label }}</th>
                  <td>{{ selectedRow[column.key] }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
    
    <!-- 单元格编辑模态框 -->
    <div v-if="editingCell" class="modal-overlay" @click="cancelEdit">
      <div class="modal-content" @click.stop>
        <h3>编辑</h3>
        <div class="edit-form">
          <label>{{ editingCell.column.label }}:</label>
          <input 
            v-model="editingCell.value" 
            ref="editInput"
            @keyup.enter="saveEdit"
            class="edit-input"
          />
        </div>
        <div class="edit-buttons">
          <button @click="saveEdit" class="save-btn">保存</button>
          <button @click="cancelEdit" class="cancel-btn">取消</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DynamicTable',
  props: {
    config: {
      type: Object,
      required: true
    },
    data: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      searchText: '',
      filteredData: [],
      sortKey: '',
      sortOrder: 'asc', // 'asc' 或 'desc'
      currentPage: 1,
      hoveredRow: null,
      editingCell: null,
      showDrawer: false,
      selectedRow: null,
      columnWidths: {},
      showAddFormFlag: false,
      newRecord: {}
    }
  },
  mounted() {
    this.calculateColumnWidths();
  },
  computed: {
    processedData() {
      let result = [...this.data];
      
      // 排序
      if (this.sortKey) {
        result.sort((a, b) => {
          const aVal = a[this.sortKey];
          const bVal = b[this.sortKey];
          
          let comparison = 0;
          if (typeof aVal === 'string' && typeof bVal === 'string') {
            comparison = aVal.localeCompare(bVal);
          } else {
            comparison = aVal < bVal ? -1 : aVal > bVal ? 1 : 0;
          }
          
          return this.sortOrder === 'asc' ? comparison : -comparison;
        });
      }
      
      // 搜索过滤
      if (this.searchText && this.config.search?.enabled) {
        try {
          const regex = this.config.search.regexEnabled ? 
            new RegExp(this.searchText, 'i') : 
            null;
          
          result = result.filter(row => {
            return this.config.columns.some(column => {
              const value = row[column.key];
              if (regex) {
                return regex.test(String(value));
              } else {
                return String(value).toLowerCase().includes(this.searchText.toLowerCase());
              }
            });
          });
        } catch (e) {
          // 正则表达式无效时，当作普通文本搜索
          result = result.filter(row => {
            return this.config.columns.some(column => {
              const value = row[column.key];
              return String(value).toLowerCase().includes(this.searchText.toLowerCase());
            });
          });
        }
      }
      
      return result;
    },
    displayedData() {
      if (!this.config.pagination?.enabled) {
        return this.processedData;
      }
      
      const pageSize = this.config.pagination.pageSize || 10;
      const start = (this.currentPage - 1) * pageSize;
      return this.processedData.slice(start, start + pageSize);
    },
    totalPages() {
      if (!this.config.pagination?.enabled) {
        return 1;
      }
      
      const pageSize = this.config.pagination.pageSize || 10;
      return Math.ceil(this.processedData.length / pageSize);
    }
  },
  methods: {
    handleSearch() {
      this.currentPage = 1; // 搜索时重置到第一页
    },
    
    sortColumn(key) {
      if (this.sortKey === key) {
        // 切换排序顺序
        this.sortOrder = this.sortOrder === 'asc' ? 'desc' : 'asc';
      } else {
        // 新的排序键
        this.sortKey = key;
        this.sortOrder = 'asc';
      }
    },
    
    calculateColumnWidths() {
      // 在下次DOM更新后计算列宽
      this.$nextTick(() => {
        const table = this.$refs.tableWrapper?.querySelector('table');
        if (!table) return;
        
        const rows = table.querySelectorAll('tbody tr');
        if (rows.length === 0) return;
        
        // 初始化列宽记录
        const widths = {};
        
        // 遍历每一列
        this.config.columns.forEach((column, colIndex) => {
          let maxWidth = 0;
          
          // 遍历每一行，找到该列的最大宽度
          rows.forEach(row => {
            const cells = row.querySelectorAll('td');
            if (cells[colIndex]) {
              // 创建临时元素来测量文本宽度
              const tempElement = document.createElement('div');
              tempElement.style.position = 'absolute';
              tempElement.style.visibility = 'hidden';
              tempElement.style.whiteSpace = 'nowrap';
              tempElement.style.fontFamily = this.config.styling?.fontFamily || 'Microsoft YaHei';
              tempElement.style.fontSize = '14px';
              tempElement.textContent = cells[colIndex].textContent;
              document.body.appendChild(tempElement);
              
              // 获取文本宽度并加上一些padding
              const textWidth = tempElement.offsetWidth;
              maxWidth = Math.max(maxWidth, textWidth + 24); // 增加padding以避免文字贴边
              
              document.body.removeChild(tempElement);
            }
          });
          
          // 应用列宽限制
          if (column.widthLimit && maxWidth > column.widthLimit) {
            maxWidth = column.widthLimit;
          }
          
          widths[column.key] = maxWidth;
        });
        
        this.columnWidths = widths;
      });
    },
    
    getHeaderStyle(column) {
      const style = {};
      
      // 字体加粗
      if (this.config.styling?.headerBold) {
        style.fontWeight = 'bold';
      }
      
      // 设置计算后的列宽
      if (this.columnWidths[column.key]) {
        style.width = `${this.columnWidths[column.key]}px`;
        style.minWidth = `${this.columnWidths[column.key]}px`;
        style.maxWidth = `${this.columnWidths[column.key]}px`;
      } else if (column.widthLimit) {
        style.maxWidth = `${column.widthLimit}px`;
      }
      
      // 可排序列的样式
      if (column.sortable) {
        style.cursor = 'pointer';
      }
      
      style.overflow = 'hidden';
      style.textOverflow = 'ellipsis';
      style.whiteSpace = 'nowrap';
      
      return style;
    },
    
    getCellStyle(column) {
      const style = {};
      
      // 设置计算后的列宽
      if (this.columnWidths[column.key]) {
        style.width = `${this.columnWidths[column.key]}px`;
        style.minWidth = `${this.columnWidths[column.key]}px`;
        style.maxWidth = `${this.columnWidths[column.key]}px`;
      } else if (column.widthLimit) {
        style.maxWidth = `${column.widthLimit}px`;
      }
      
      // 文本对齐方式（如果有指定）
      if (column.align) {
        style.textAlign = column.align;
      } else {
        style.textAlign = 'center'; // 默认居中
      }
      
      style.overflow = 'hidden';
      style.textOverflow = 'ellipsis';
      style.whiteSpace = 'nowrap';
      
      return style;
    },
    
    getRowStyle(index) {
      const style = {};
      
      // 奇偶行背景色
      if (this.config.styling?.oddRowColor && this.config.styling?.evenRowColor) {
        style.backgroundColor = index % 2 === 0 ? 
          this.config.styling.evenRowColor : 
          this.config.styling.oddRowColor;
      }
      
      // 鼠标悬停高亮
      if (this.hoveredRow === index && this.config.styling?.hoverRowColor) {
        style.backgroundColor = this.config.styling.hoverRowColor;
      }
      
      return style;
    },
    
    formatValue(value) {
      return value !== null && value !== undefined ? String(value) : '';
    },
    
    highlightSearchText(text) {
      if (!this.searchText || !this.config.search?.enabled) {
        return text;
      }
      
      try {
        const regex = this.config.search.regexEnabled ? 
          new RegExp(`(${this.searchText})`, 'gi') : 
          new RegExp(`(${this.searchText.replace(/[.*+?^${}()|[\\]\\$]/g, '\\$&')})`, 'gi');
        
        return text.replace(regex, '<span class="highlight">$1</span>');
      } catch (e) {
        // 正则表达式无效时返回原文本
        return text;
      }
    },
    
    copyCellContent(event, content) {
      event.preventDefault();
      navigator.clipboard.writeText(content).catch(err => {
        console.error('Failed to copy: ', err);
      });
    },
    
    startEdit(row, key, event) {
      const column = this.config.columns.find(col => col.key === key);
      this.editingCell = {
        row: {...row},
        key,
        column,
        value: row[key],
        originalValue: row[key]
      };
      
      this.$nextTick(() => {
        if (this.$refs.editInput) {
          this.$refs.editInput.focus();
        }
      });
    },
    
    saveEdit() {
      if (!this.editingCell) return;
      
      // 如果需要确认，则显示确认对话框
      if (this.config.editable?.confirmBeforeSave) {
        if (!confirm('确定要保存更改吗？')) {
          return;
        }
      }
      
      // 这里应该触发事件通知父组件数据已更改
      this.$emit('cell-edit', {
        row: this.editingCell.row,
        key: this.editingCell.key,
        oldValue: this.editingCell.originalValue,
        newValue: this.editingCell.value
      });
      
      this.editingCell = null;
    },
    
    cancelEdit() {
      this.editingCell = null;
    },
    
    showDetailDrawer(row) {
      this.selectedRow = row;
      this.showDrawer = true;
    },
    
    getCurrentPageFirstIndex() {
      if (!this.config.pagination?.enabled) {
        return 0;
      }
      
      const pageSize = this.config.pagination.pageSize || 10;
      return (this.currentPage - 1) * pageSize;
    },
    
    showAddForm() {
      // 初始化新记录对象
      const record = {};
      this.config.columns.forEach(column => {
        if (column.type === 'number') {
          record[column.key] = 0;
        } else {
          record[column.key] = '';
        }
      });
      this.newRecord = record;
      this.showAddFormFlag = true;
    },
    
    saveNewRecord() {
      // 触发事件通知父组件添加新记录
      this.$emit('add-record', { ...this.newRecord });
      this.showAddFormFlag = false;
      
      // 重置表单
      const record = {};
      this.config.columns.forEach(column => {
        if (column.type === 'number') {
          record[column.key] = 0;
        } else {
          record[column.key] = '';
        }
      });
      this.newRecord = record;
    },
    
    deleteRow(row) {
      if (confirm('确定要删除这条记录吗？')) {
        // 触发事件通知父组件删除记录
        this.$emit('delete-record', row);
      }
    }
  },
  
  watch: {
    data: {
      handler() {
        this.filteredData = [...this.data];
        this.currentPage = 1;
        // 数据变化时重新计算列宽
        this.calculateColumnWidths();
      },
      immediate: true
    },
    
    currentPage() {
      // 页面改变时可能需要的操作
    },
    
    showDrawer(visible) {
      if (!visible) {
        this.selectedRow = null;
      }
    }
  }
}
</script>

<style scoped>
.dynamic-table {
  position: relative;
}

.controls {
  margin-bottom: 15px;
}

.add-btn {
  padding: 8px 16px;
  background-color: #28a745;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.add-btn:hover {
  background-color: #218838;
}

.search-box {
  margin-bottom: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.search-input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

.regex-hint {
  font-size: 12px;
  color: #666;
}

.table-wrapper {
  overflow-x: auto;
  max-width: 100%;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.header-cell {
  background-color: #f5f5f5;
  padding: 12px 15px;
  text-align: center;
  border-bottom: 2px solid #ddd;
  position: relative;
}

.header-cell.numbering {
  width: 50px;
}

.sort-indicator {
  display: inline-flex;
  flex-direction: column;
  margin-left: 5px;
  vertical-align: middle;
}

.sort-arrow {
  font-size: 10px;
  color: #ccc;
}

.sort-arrow.active {
  color: #333;
}

.data-row {
  border-bottom: 1px solid #eee;
}

.data-cell {
  padding: 10px 15px;
  text-align: center;
  transition: background-color 0.2s;
}

.data-cell.numbering {
  width: 50px;
}

.data-cell.editable {
  cursor: pointer;
}

.data-cell.editable:hover {
  background-color: rgba(0, 0, 0, 0.05);
}

.highlight {
  background-color: yellow;
  font-weight: bold;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 20px;
  gap: 15px;
}

.page-btn {
  padding: 6px 12px;
  border: 1px solid #ddd;
  background: white;
  cursor: pointer;
  border-radius: 4px;
}

.page-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.page-info {
  font-size: 14px;
  color: #666;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 20px;
  border-radius: 8px;
  max-width: 500px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
}

.drawer-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1000;
}

.drawer-content {
  position: fixed;
  top: 0;
  right: 0;
  height: 100%;
  width: 500px;
  max-width: 90%;
  background: white;
  transform: translateX(100%);
  transition: transform 0.3s ease-in-out;
  z-index: 1001;
  display: flex;
  flex-direction: column;
}

.drawer-content.drawer-open {
  transform: translateX(0);
}

.drawer-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  border-bottom: 1px solid #eee;
}

.drawer-header h3 {
  margin: 0;
}

.drawer-close {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  padding: 0;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.drawer-body {
  padding: 20px;
  flex: 1;
  overflow-y: auto;
}

.vertical-detail .detail-item {
  margin-bottom: 10px;
}

.horizontal-detail table {
  width: 100%;
}

.horizontal-detail th {
  text-align: left;
  padding-right: 15px;
  white-space: nowrap;
}

.close-btn, .save-btn, .cancel-btn {
  margin-top: 15px;
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  margin-right: 10px;
}

.close-btn, .save-btn {
  background-color: #007bff;
  color: white;
}

.close-btn:hover, .save-btn:hover {
  background-color: #0056b3;
}

.cancel-btn {
  background-color: #6c757d;
  color: white;
}

.cancel-btn:hover {
  background-color: #545b62;
}

.edit-form, .add-form {
  margin-bottom: 15px;
}

.edit-form label, .add-form label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.edit-input, .form-control {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  box-sizing: border-box;
}

.actions {
  width: 100px;
  text-align: center;
}

.delete-btn {
  padding: 4px 8px;
  background-color: #dc3545;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
}

.delete-btn:hover {
  background-color: #c82333;
}

.add-form .form-group {
  margin-bottom: 15px;
}
</style>