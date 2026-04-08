# 后端接口开发参考（PHP ThinkPHP5）

## 新接口生成顺序

新增接口时，必须按以下顺序依次生成，不得跳步：

1. **Model** — 通过 MySQL MCP 查询表结构，编写增删改查方法
2. **Domain** — 编写业务逻辑，调用 Model
3. **Controller** — 接收请求，调用 Domain，返回响应

---

## 1. 分层规范

### 职责划分

| 层 | 路径 | 职责 |
|----|------|------|
| Controller | `application/{模块}/controller/Xxx.php` | 接收请求、参数校验、返回响应，**不直接调用 Model** |
| Domain | `application/{模块}/domain/Xxx.php` | 业务逻辑处理，调用 Model |
| Model | `application/{模块}/model/Xxx.php` | 只做增删改查，不含业务逻辑 |

调用链：**Controller → Domain → Model**

> **Domain 目录说明**：目前已有 domain 目录的模块为 `erp`、`api`、`merchant`、`mp`。其他模块（scrm、micro、admin 等）如需新建，手动创建对应目录即可，路径保持一致。

---

## 2. Controller 规范

### 继承关系

所有基类均位于 `app\common\controller\` 下。

| 模块 | 继承基类 |
|------|----------|
| erp | `ErpBase` |
| scrm | `ScrmBase` |
| merchant | `MerchantBase` |
| micro | `MicroBase` |
| mp | `MpBase` |
| admin | `AdminBase` |
| api | `ApiBase` |
| emp | `EmpBase` |
| report | `ReportBase` |

**新接口**统一使用 `RequestTool::request()` 封装，自动处理 POST 校验、try/catch、日志记录。闭包内 `throw new \Exception('错误')` 返回失败，`return $data` 返回成功。

**老接口修改**时保持原有写法不变，不做迁移。

### ErpBase 系模块示例（erp / scrm / merchant / mp 等）

`$this->merchant_id` 由基类注入，可直接使用。

```php
<?php

namespace app\erp\controller;

use app\common\controller\ErpBase;
use app\erp\domain\CustomerDomain;
use app\utils\controller\RequestTool;

class Customer extends ErpBase
{
    // 页面渲染（GET）
    public function index()
    {
        return $this->fetch();
    }

    // AJAX 接口（POST）
    public function getList()
    {
        $merchantId = $this->merchant_id;
        return RequestTool::request(__CLASS__, __FUNCTION__, $this->request, function ($param) use ($merchantId) {
            $param['merchant_id'] = $merchantId;
            return (new CustomerDomain())->getList($param);
        });
    }
}
```

### ApiBase 模块示例（api）

`$this->merchant_id` 不可用，`merchant_id` 从请求参数中获取。

```php
<?php

namespace app\api\controller;

use app\common\controller\ApiBase;
use app\api\domain\CustomerDomain;
use app\utils\controller\RequestTool;

class Customer extends ApiBase
{
    public function getList()
    {
        return RequestTool::request(__CLASS__, __FUNCTION__, $this->request, function ($param) {
            if (empty($param['merchant_id']) || empty($param['brand_id'])) throw new \Exception('参数错误');
            return (new CustomerDomain())->getList($param);
        });
    }
}
```

---

## 3. 响应方法速查

| 方法 | 适用 | 用途 |
|------|------|------|
| `RequestTool::request(__CLASS__, __FUNCTION__, $this->request, $fn)` | 新接口 | 统一处理 POST/try-catch/日志（推荐） |
| `$this->json(['code'=>0,'msg'=>'success','data'=>$data])` | ErpBase 系 | 手动 JSON 响应（带链路追踪） |
| `$this->ajaxMsg($msg, $code, $url, $data)` | ErpBase 系 | 兼容旧写法 |
| `$this->apiMsg($data, $code, $msg)` | ApiBase | 手动 JSON 响应 |
| `$this->fetch()` | ErpBase 系 | 渲染模板页面 |

---

## 4. Domain 规范

文件路径：`application/{模块}/domain/XxxDomain.php`

```php
<?php

namespace app\erp\domain;  // 对应模块替换 erp

use app\erp\model\Customer;

class CustomerDomain
{
    public function getList(array $param): array
    {
        // 业务逻辑写这里，调用 Model
        return (new Customer())->getList($param);
    }
}
```

---

## 5. Model 规范

### 命名规范

表名去掉 `zby_` 前缀后转大驼峰即为类名，无需加 `Model` 后缀。

| 表名 | 类名 |
|------|------|
| `zby_customer` | `Customer` |
| `zby_sale_order` | `SaleOrder` |
| `zby_goods_type` | `GoodsType` |

### 强制要求

编写任何 Model 方法（查询、新增、编辑、删除）前，必须先通过 MySQL MCP 查询表结构，确认字段名称后再编写代码，不得跳过此步骤。

```sql
DESCRIBE zby_your_table;
```

### Model 示例

Model 只处理增删改查，不含业务逻辑。

```php
<?php

// 表名去掉 zby_ 前缀转大驼峰即为类名，如 zby_sale_order → SaleOrder
namespace app\erp\model;  // 或 app\api\model 等

use think\Model;
use config\Globalconfig;

class Customer extends Model
{
    // 状态常量（根据实际表结构定义）
    const STATUS_NORMAL  = 1;
    const STATUS_DELETED = 2;

    /**
     * 获取分页列表
     */
    public function getList(array $param): array
    {
        $page     = $param['page']      ?? Globalconfig::PAGE_DEFAULT;
        $pageSize = $param['page_size'] ?? Globalconfig::PAGE_SIZE;

        $query = $this->where('merchant_id', $param['merchant_id'])
                      ->where('status', '<>', self::STATUS_DELETED);

        if (!empty($param['keyword'])) {
            $query->where('name', 'like', '%' . $param['keyword'] . '%');
        }
        if (isset($param['status']) && $param['status'] !== '') {
            $query->where('status', $param['status']);
        }
        if (!empty($param['start_date'])) {
            $query->where('create_time', '>=', $param['start_date'] . ' 00:00:00');
        }
        if (!empty($param['end_date'])) {
            $query->where('create_time', '<=', $param['end_date'] . ' 23:59:59');
        }

        $count = $query->count();
        $list  = $query->order('id desc')
                       ->page($page, $pageSize)
                       ->select()
                       ->toArray();

        return ['list' => $list, 'count' => $count];
    }

    /**
     * 新增
     */
    public function addData(array $data): bool
    {
        return $this->insert($data);
    }

    /**
     * 编辑
     */
    public function editData(int $id, array $data): bool
    {
        return $this->where('id', $id)->update($data) !== false;
    }

    /**
     * 软删除
     */
    public function deleteData(int $id, int $merchantId): bool
    {
        return $this->where('id', $id)
                    ->where('merchant_id', $merchantId)
                    ->update(['status' => self::STATUS_DELETED]) !== false;
    }
}
```

### 关联查询

```php
// hasMany 一对多
public function items()
{
    return $this->hasMany(OrderItem::class, 'parent_id', 'id');
}

// 使用关联（预加载）
$list = $this->with('items')->where('merchant_id', $merchantId)->select()->toArray();
```

---

## 6. 常用查询片段

```php
// 单条查询
$row = $this->where('id', $id)->find();
$row = $this->where(['id' => $id, 'merchant_id' => $merchantId])->find();

// 列表查询
$list = $this->where('merchant_id', $merchantId)
             ->order('id desc')
             ->select()
             ->toArray();

// 取单列
$ids = $this->where('merchant_id', $merchantId)->column('id');

// 更新
$this->where('id', $id)->update(['status' => 1, 'update_time' => date('Y-m-d H:i:s')]);

// 插入并返回自增 ID
$this->insert($data);
$newId = $this->getLastInsID();

// 原生 SQL（复杂场景）
use think\Db;
$list = Db::table('zby_your_table')
          ->where('merchant_id', $merchantId)
          ->select();
Db::execute("UPDATE zby_your_table SET status=:status WHERE id=:id", ['status' => 1, 'id' => $id]);
```
