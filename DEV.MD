用VUE写一个数据库等数据的查询、展示、更新的页面框架（模板），方便不懂前端的人直接通过后端即可完成相应的开发。
# 一览表
| **序号** | **配置级别** | **对应接口**       | **对应属性**                                                                                                                   | **功能**                                                | **是否完成** |
|--------|----------|----------------|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|----------|
| 1      | 标签页级别    | tab\_config    | queryform:\{line1:\{position1:\{labelname:姓名,type:str,formtype:input\},position2:\{xxx\},position3:\{xxx\},line2:\{xxx\}\} | 后端可以指定查询表单的字段及其类型                                     |          |
| 2      | 标签页级别    | tab\_config    | table\_headers:\[colname1:\{sortable:true,filterable:true,自适应配置:\{自适应,列宽上限:\},algin:居中或靠左或靠右\}，colname2:\{xxxx\}\]         | 根据数据动态生成表格字段                                          |          |
| 3      | 列级别      | tab\_config    | table\_headers:\[colname1:\{sortable:true,filterable:true,自适应配置:\{自适应,列宽上限:\},algin:居中或靠左或靠右\}，colname2:\{xxxx\}\]         | 后端可以指定可排序的列                                           |          |
| 4      | 列级别      | tab\_config    | table\_headers:\[colname1:\{sortable:true,filterable:true,自适应配置:\{自适应,列宽上限:\},algin:居中或靠左或靠右\}，colname2:\{xxxx\}\]         | 后端可以指定可筛选的列                                           |          |
| 5      | 列级别      | tab\_config    | table\_headers:\[colname1:\{sortable:true,filterable:true,自适应配置:\{自适应,列宽上限:\},algin:居中或靠左或靠右\}，colname2:\{xxxx\}\]         | 列宽自适应（在该列最长字符串长度的基础上加1\.5个字符，防止文字贴着分隔线不方便阅读）          |          |
| 6      | 列级别      | tab\_config    | table\_headers:\[colname1:\{sortable:true,filterable:true,自适应配置:\{自适应,列宽上限:\},algin:居中或靠左或靠右\}，colname2:\{xxxx\}\]         | 列宽自适应的基础上，后端可以指定列宽上限                                  |          |
| 7      | 列级别      | tab\_config    | table\_headers:\[colname1:\{sortable:true,filterable:true,自适应配置:\{自适应,列宽上限:\},algin:居中或靠左或靠右\}，colname2:\{xxxx\}\]         | 内容默认居中显示，可以通过后端指定居中显示还是靠左靠右显示，控制精细到列                  |          |
| 8      | 标签页级别    | tab\_config    | lineheight:\{singleline:true\|false,height:11\(px\)\}（）                                                                    | 默认行高为单行显示，可以通过后端指定行高以及是否多行显示                          |          |
| 9      | 标签页级别    | tab\_config    | pagination:\{enable:true\|false,pagesize:100\}                                                                             | 后端可以指定是否分页展示                                          |          |
| 10     | 标签页级别    | tab\_config    | pagination:\{enable:true\|false,pagesize:100\}                                                                             | 后端可以指定分页的大小                                           |          |
| 11     | 标签页级别    | tab\_config    | edit\_in\_table:true\|false                                                                                                | 后端可以指定是否开启行内编辑（页面表格中双击某单元格即可进入编辑模式修改单元格内容，回车后退出编辑即保存） |          |
| 12     | 标签页级别    | tab\_config    | ensure\_before\_save:true                                                                                                  | 后端可以指定行内编辑保存前是否弹窗确认                                   |          |
| 13     | 硬编码，无需配置 |                |                                                                                                                            | 添加上下、左右的滑块                                            |          |
| 14     | 标签页级别    | tab\_config    | enable\_draw:true                                                                                                          | 后端可以指定是否开启蒙板                                          |          |
| 15     | 标签页级别    | tab\_config    | draw\_table\_view:portrait\|horizontal                                                                                     | 开启蒙板的情况下，单击某行即在蒙板中展示该行数据，（默认纵向表格，可以后端显示指定为横向表格）       |          |
| 16     | 硬编码，无需配置 |                |                                                                                                                            | 支持当前结果二次搜索（对当前结果除手动添加的序号外的所有字段进行搜索，搜索支持正则表达式）         |          |
| 17     | 标签页级别    | add\_records   |                                                                                                                            | 支持添加记录并保存到后端                                          |          |
| 18     | 标签页级别    | update\_record |                                                                                                                            | 支持删除记录并更新到后端                                          |          |
| 19     | 硬编码，无需配置 |                |                                                                                                                            | 鼠标停留某一单元格并按下Ctrl\+C时，可以复制该单元格内容到剪贴板                   |          |
| 20     | 全局       | global\_config |                                                                                                                            | 对匹配到的搜索条件进行高亮（默认红色加粗字体，可以后端修改）                        |          |
| 21     | 全局       | global\_config |                                                                                                                            | 默认微软雅黑字体，可以通过后端指定字体及其大小                               |          |
| 22     | 硬编码，无需配置 |                |                                                                                                                            | 标题加粗                                                  |          |
| 23     | 全局       | global\_config | zebra:\{enable:true\|false,color:\#fff0\}                                                                                  | 奇偶行背景色交错，可以通过后端分别指定奇、偶数行颜色                            |          |
| 24     | 全局       | global\_config | zebra:\{enable:true\|false,color:\#fff0\}                                                                                  | 鼠标停留的行高亮，默认淡蓝色，可以通过后端指定颜色                             |          |
| 25     | 全局       | global\_config | theme:\{light:\{background\_color:\#ffff,font\_color:\#ffff,hightlight\_font\_color:\#ffff\},dark:\{\.\.\.\.\}\}           | 主题颜色                                                  |          |
| 26     | 标签页级别    | tab\_config    | 标签页基础配置import\_able:true\|false，导入数据时通过add\_records接口向后端发送数据                                                               | 导入                                                    |          |
| 27     | 标签页级别    | tab\_config    | 标签页基础配置export\_able:true\|false                                                                                            | 导出当前全部结果为xlsx，前端数据，不再向后端请求                            |          |
| 28     |          | index          | tabs:\[tabname1,tabname2,\.\.\.\]                                                                                          | 支持通过后端添加选项卡（新选项卡界面包含上述所有功能）                           |          |


# 设想的接口
## /tab_config
### 请求
```json
{
    "tabId": 1
}
```
### 响应
```json
{
    "queryform":{"line1":{
                        "position1":{"labelname":"姓名","type":"str","formtype":"组件类型"},
                        "position2":{...},
                        ...
                 
                },
                "line2":{...},
                ....
    }
    ,
    "export":true,
    "import":true,
    "draw":{"enable":true,"view":"portrait|horizontal"},
    "headers":{
        "colname1":{"display":true,"sortable":true,"filterable":true,"列宽自适应配置":{"自适应":true,"列宽上限":200},"algin":"居中或靠左或靠右"},
        "colname2":{....},
        ...
    },
    "lineheight":{"singleline":true,"height":11},
    "pagination":{"enable":true,"pagesize":100},
    "edit_in_table":true,
    "ensure_before_save":true,
    "filter_colname":true
}
```

## /update_record
### 请求
```json
{
    // 页面中的标签页的ID（每个标签页有一个唯一ID）,对应不同的后端处理逻辑，比如保存到哪一个数据表(database table)。
    "tabId": 1,
    // 要添加的数据
    "records":{"colname1":[1,2,3,4,5],"colname2":[1,2,3,4,5],...},
    // 更新数据还是添加记录，添加记录则为add
    "action":"update"
}
```
### 响应
```json
{
    "successed_count":100
}
```

## /global_config
### 请求
首页，普通get请求
### 响应
```json
{
    "title": "",
    "tabs": [{"tabId":1,"tabName":"tabname1"},{"tabId":2,"tabName":"tabname2"},...],
    "theme":{
            "default":"dark",
            "light":{
                "background_color":"#ffff",
                "font_color":"#ffff",
                "hightlight_font_color":"#ffff",
                "zebra":{
                        "enable":true,
                        "odd_line_color":"rgba(219, 213, 213, 0)",
                        "even_line_color":"#520909ff"
                },
                "keyword_in_result":{
                    "bold":true,
                    "color":"rgba(234, 15, 15, 0.81)"
                }
            },
            "dark":{....}
    },
    "font": {
        "font-family":"微软雅黑",
        // px
        "size": 15,
        "title_size": 22,
        "table_content_size": 12,
        "table_header_size": 13
    }
}
```
## getRecords
### 请求
```json
{
    "condition":{}
}
```
# 渲染过程
1. 推送基本框架及数据到前端
2. 前端请求`/global_config`获取`标题`、所有`标签页`名
3. 紧接着前端通过请求`/tab_config`获取“所有`标签页`”中第一个标签页的配置信息进行渲染
4. 再请求获取表格数据信息