# 前端视图代码参考

## 1. 页面基础骨架

```html
{extend name="base" /}

{block name="css"}
<style>
/* 页面私有样式 */
</style>
{/block}

{block name="body"}
{include file="common/bread" title="页面标题" /}
<div class="page-content" id="app" v-cloak>
    <!-- 页面内容 -->
</div>
{/block}

{block name="script"}
<script src="__JS__/zhubaoe/element-ui/element-ui.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            // 数据定义
        },
        created() {
            this.init();
        },
        methods: {
            init() {
                // 初始化
            }
        }
    });
</script>
{/block}
```

---

## 2. 完整列表页模板

```html
{extend name="base" /}

{block name="css"}
<style>
    .table td { max-width: 300px; vertical-align: middle !important; }
    .search-body .form-group { margin: 0; }
    .search-body .el-select, .search-body .el-input { width: 100%; }
    .cursor-pointer { cursor: pointer; }
</style>
{/block}

{block name="body"}
{include file="common/bread" title="列表页面" /}
<div class="page-content" id="app" v-cloak>
    <!-- 搜索区域 -->
    <div class="panel panel-primary panel-line">
        <div class="panel-body container-fluid mt-30 search-body">
            <div class="row row-lg">
                <div class="col-sm-2 col-xl-2">
                    <div class="form-group">
                        <label>关键词</label>
                        <el-input v-model="search.keyword" placeholder="请输入" size="small" clearable></el-input>
                    </div>
                </div>
                <div class="col-sm-2 col-xl-2">
                    <div class="form-group">
                        <label>状态</label>
                        <el-select v-model="search.status" filterable clearable placeholder="请选择" size="small">
                            <el-option v-for="item in statusOptions" :key="item.value" :label="item.label" :value="item.value"></el-option>
                        </el-select>
                    </div>
                </div>
                <div class="col-sm-2 col-xl-2">
                    <div class="form-group">
                        <label>日期范围</label>
                        <el-date-picker v-model="search.dateRange" type="daterange" range-separator="至" start-placeholder="开始日期" end-placeholder="结束日期" size="small" value-format="yyyy-MM-dd"></el-date-picker>
                    </div>
                </div>
                <div class="col-sm-2 col-xl-2">
                    <label>&nbsp;</label><br>
                    <el-button type="primary" size="small" :loading="loading" @click="handleSearch">
                        {{loading ? '查询中...' : '查询'}}
                    </el-button>
                    <el-button size="small" @click="handleReset">重置</el-button>
                </div>
            </div>
        </div>
    </div>

    <!-- 操作按钮区域（带权限控制） -->
    <div class="panel">
        <div class="panel-body container-fluid">
            <el-button type="primary" size="small" @click="handleAdd" v-if="authList.create === 1">
                <i class="el-icon-plus"></i> 新增
            </el-button>
            <el-button type="success" size="small" @click="handleExport" v-if="authList.export === 1">
                <i class="el-icon-download"></i> 导出
            </el-button>
        </div>
    </div>

    <!-- 数据列表 -->
    <div class="panel">
        <div class="panel-body container-fluid">
            <el-table :data="list" border v-loading="loading" element-loading-text="拼命加载中">
                <el-table-column type="index" label="序号" width="60" align="center"></el-table-column>
                <el-table-column prop="name" label="名称" min-width="150"></el-table-column>
                <el-table-column prop="status" label="状态" width="100">
                    <template slot-scope="{row}">
                        <el-tag :type="row.status === 1 ? 'success' : 'info'">
                            {{row.status === 1 ? '启用' : '禁用'}}
                        </el-tag>
                    </template>
                </el-table-column>
                <el-table-column prop="create_time" label="创建时间" width="180"></el-table-column>
                <el-table-column label="操作" width="200" fixed="right">
                    <template slot-scope="{row}">
                        <el-button type="text" @click="handleEdit(row)" v-if="authList.update === 1">编辑</el-button>
                        <el-button type="text" @click="handleView(row)" v-if="authList.select === 1">查看</el-button>
                        <el-button type="text" class="text-danger" @click="handleDelete(row)" v-if="authList.delete === 1">删除</el-button>
                    </template>
                </el-table-column>
            </el-table>

            <!-- 分页 -->
            <custom-pagination
                v-if="total > 0"
                :page-total="total"
                :page-disabled="loading"
                :page.sync="search.page"
                :limit.sync="search.pageSize"
                :page-config="[10, 20, 50, 100]"
                @pageinfo="handlePageChange">
            </custom-pagination>

            <!-- 空数据提示 -->
            <div v-if="list.length === 0 && !loading" class="empty-data text-center py-30">
                <img src="__IMAGES__/pic_data_empty.png" alt="暂无数据">
                <p class="text-muted">暂无数据</p>
            </div>
        </div>
    </div>

    <!-- 新增/编辑弹窗 -->
    <el-dialog :title="dialogTitle" :visible.sync="dialogVisible" width="600px" :close-on-click-modal="false">
        <el-form :model="form" :rules="rules" ref="formRef" label-width="100px">
            <el-form-item label="名称" prop="name">
                <el-input v-model="form.name" placeholder="请输入名称" maxlength="50"></el-input>
            </el-form-item>
            <el-form-item label="状态" prop="status">
                <el-radio-group v-model="form.status">
                    <el-radio :label="1">启用</el-radio>
                    <el-radio :label="0">禁用</el-radio>
                </el-radio-group>
            </el-form-item>
        </el-form>
        <span slot="footer">
            <el-button @click="dialogVisible = false">取 消</el-button>
            <el-button type="primary" @click="handleSave" :loading="saveLoading">确 定</el-button>
        </span>
    </el-dialog>
</div>
{/block}

{block name="script"}
<script src="__JS__/zhubaoe/element-ui/element-ui.js"></script>
<script>
    const app = new Vue({
        el: '#app',
        data: {
            authList: {},
            search: {
                keyword: '',
                status: '',
                dateRange: [],
                page: 1,
                pageSize: 10
            },
            statusOptions: [
                { label: '全部', value: '' },
                { label: '启用', value: 1 },
                { label: '禁用', value: 0 }
            ],
            list: [],
            total: 0,
            loading: false,
            dialogVisible: false,
            dialogTitle: '新增',
            isEdit: false,
            currentId: null,
            saveLoading: false,
            form: {
                name: '',
                status: 1
            },
            rules: {
                name: [{ required: true, message: '请输入名称', trigger: 'blur' }]
            }
        },

        created() {
            this.authList = kobe_common.show();
            this.getList();
        },

        methods: {
            getList() {
                const params = {
                    keyword: this.search.keyword,
                    status: this.search.status,
                    page: this.search.page,
                    page_size: this.search.pageSize
                };
                if (this.search.dateRange && this.search.dateRange.length === 2) {
                    params.start_date = this.search.dateRange[0];
                    params.end_date = this.search.dateRange[1];
                }
                this.loading = true;
                api.post('{:url("_get_list")}', params,
                    () => {},
                    () => { this.loading = false; },
                    (res) => {
                        if (res.code === 0) {
                            this.list = res.data.list || [];
                            this.total = res.data.count || 0;
                        } else {
                            toastr.error(res.msg);
                        }
                    }
                );
            },

            handleSearch() {
                this.search.page = 1;
                this.getList();
            },

            handleReset() {
                this.search = { keyword: '', status: '', dateRange: [], page: 1, pageSize: 10 };
                this.getList();
            },

            handlePageChange(data) {
                if (data.page) this.search.page = data.page;
                if (data.page_size) this.search.pageSize = data.page_size;
                this.getList();
            },

            handleAdd() {
                if (this.authList.create !== 1) { toastr.error('暂无权限'); return; }
                this.isEdit = false;
                this.dialogTitle = '新增';
                this.form = { name: '', status: 1 };
                this.dialogVisible = true;
                this.$nextTick(() => {
                    this.$refs.formRef && this.$refs.formRef.clearValidate();
                });
            },

            handleEdit(row) {
                if (this.authList.update !== 1) { toastr.error('暂无权限'); return; }
                this.isEdit = true;
                this.dialogTitle = '编辑';
                this.currentId = row.id;
                this.form = { name: row.name, status: row.status };
                this.dialogVisible = true;
            },

            handleView(row) {
                // 查看逻辑，可打开详情弹窗或跳转
            },

            handleSave() {
                this.$refs.formRef.validate(valid => {
                    if (!valid) return;
                    const url = this.isEdit ? '{:url("_edit")}' : '{:url("_add")}';
                    const params = { ...this.form };
                    if (this.isEdit) params.id = this.currentId;
                    this.saveLoading = true;
                    api.post(url, params,
                        () => {},
                        () => { this.saveLoading = false; },
                        (res) => {
                            if (res.code === 0) {
                                toastr.success('保存成功');
                                this.dialogVisible = false;
                                this.getList();
                            } else {
                                toastr.error(res.msg);
                            }
                        }
                    );
                });
            },

            handleDelete(row) {
                if (this.authList.delete !== 1) { toastr.error('暂无权限'); return; }
                if (!confirm('确认删除该数据？')) return;
                api.post('{:url("_delete")}', { id: row.id },
                    () => {},
                    () => {},
                    (res) => {
                        if (res.code === 0) {
                            toastr.success('删除成功');
                            this.getList();
                        } else {
                            toastr.error(res.msg);
                        }
                    }
                );
            },

            handleExport() {
                if (this.authList.export !== 1) { toastr.error('暂无权限'); return; }
                api.ExportFile('{:url("_export")}', 'post', {
                    keyword: this.search.keyword,
                    status: this.search.status
                });
            }
        }
    });
</script>
{/block}
```

---

## 3. 权限控制 HTML

### 按钮级权限（v-if）

```html
<!-- 操作按钮 -->
<el-button type="primary" @click="handleAdd" v-if="authList.create === 1">新增</el-button>
<el-button @click="handleEdit" v-if="authList.update === 1">编辑</el-button>
<el-button @click="handleDelete" v-if="authList.delete === 1">删除</el-button>
<el-button @click="handleExport" v-if="authList.export === 1">导出</el-button>

<!-- 表格操作列 -->
<el-table-column label="操作">
    <template slot-scope="{row}">
        <el-button type="text" @click="edit(row)" v-if="authList.update === 1">编辑</el-button>
        <el-button type="text" @click="del(row)" v-if="authList.delete === 1">删除</el-button>
    </template>
</el-table-column>
```

### 表单只读控制

```html
<el-input v-model="form.name" :disabled="authList.update !== 1"></el-input>
<el-switch v-model="form.status" :disabled="authList.update !== 1"></el-switch>
```

---

## 4. Element UI 常用组件

### 表单组件

```html
<!-- 输入框 -->
<el-input v-model="form.name" placeholder="请输入" size="small" clearable maxlength="50" show-word-limit></el-input>

<!-- 下拉选择 -->
<el-select v-model="form.status" filterable clearable placeholder="请选择" size="small">
    <el-option v-for="item in options" :key="item.value" :label="item.label" :value="item.value"></el-option>
</el-select>

<!-- 日期选择 -->
<el-date-picker v-model="form.date" type="date" placeholder="选择日期" value-format="yyyy-MM-dd" size="small"></el-date-picker>

<!-- 日期范围 -->
<el-date-picker v-model="dateRange" type="daterange" range-separator="至" start-placeholder="开始日期" end-placeholder="结束日期" value-format="yyyy-MM-dd" size="small"></el-date-picker>

<!-- 单选 -->
<el-radio-group v-model="form.type">
    <el-radio :label="1">选项1</el-radio>
    <el-radio :label="2">选项2</el-radio>
</el-radio-group>

<!-- 开关 -->
<el-switch v-model="form.enabled" active-text="启用" inactive-text="禁用" :active-value="1" :inactive-value="0"></el-switch>
```

### 表格组件

```html
<el-table :data="list" border v-loading="loading" element-loading-text="拼命加载中">
    <el-table-column type="index" label="序号" width="60" align="center"></el-table-column>
    <el-table-column prop="name" label="名称" min-width="150"></el-table-column>
    <el-table-column label="状态" width="100">
        <template slot-scope="{row}">
            <el-tag :type="row.status === 1 ? 'success' : 'info'">{{row.status === 1 ? '启用' : '禁用'}}</el-tag>
        </template>
    </el-table-column>
    <el-table-column label="操作" width="200" fixed="right">
        <template slot-scope="{row}">
            <el-button type="text" @click="handleEdit(row)">编辑</el-button>
        </template>
    </el-table-column>
</el-table>
```

### 弹窗组件

```html
<el-dialog :title="dialogTitle" :visible.sync="dialogVisible" width="600px" :close-on-click-modal="false">
    <div>弹窗内容</div>
    <span slot="footer">
        <el-button @click="dialogVisible = false">取 消</el-button>
        <el-button type="primary" @click="handleConfirm" :loading="saveLoading">确 定</el-button>
    </span>
</el-dialog>
```

---

## 5. 前端 API 请求写法

### TP5 接口（当前域名）

```javascript
// 获取列表（完整写法）
api.post('{:url("_get_list")}', {
    page: this.search.page,
    page_size: this.search.pageSize,
    keyword: this.search.keyword
}, () => { /* beforeSend */ }, () => { this.loading = false; }, (res) => {
    if (res.code === 0) {
        this.list = res.data.list || [];
        this.total = res.data.count || 0;
    } else {
        toastr.error(res.msg);
    }
});

// 简化 POST
api.httpPost('{:url("_save")}', data, (res) => {
    if (res.code === 0) {
        toastr.success('操作成功');
    } else {
        toastr.error(res.msg);
    }
});

// 文件导出
api.ExportFile('{:url("_export")}', 'post', { keyword: this.search.keyword });
```

### Kobe/CRM 接口

```javascript
api.httpKobe('/customer/guide/list', 'post', {
    page: this.page,
    page_size: this.pageSize
}, (res) => {
    const { return_code, data, return_message } = res;
    if (return_code !== '000000') {
        return toastr.error(return_message);
    }
    this.list = data.datas;
});
```

### kobe_common 工具类

```javascript
this.authList = kobe_common.show();     // 获取权限列表（created 中调用）
kobe_common.token();                    // 获取 access_token
kobe_common.init();                     // 获取完整 auth_kobe 对象
kobe_common.settings();                 // 获取设置
kobe_common.role();                     // 获取角色ID列表
kobe_common.fields();                   // 获取禁止访问的字段
kobe_common.private();                  // 判断是否私密数据权限
```
