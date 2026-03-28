+++
title = '第二章：商品与 SKU 体系'
date = '2026-03-28T08:37:53+08:00'
draft = false
toc = true
categories = ['电商']
tags = ["电商", "商品系统", "SKU体系"]
description = '第二章：商品与 SKU 体系 - 电商订单系统核心技术详解'
+++

<!-- 章节内容保持原始 HTML 结构以保留样式 -->
<h1 id="第二章-商品与-SKU-体系">第二章：商品与 SKU 体系</h1>

<hr>

<h2 id="2-1-为什么商品模型这么复杂">2.1 为什么商品模型这么复杂</h2>

<p>很多初学者认为商品就是一张表：<code>id</code>、<code>name</code>、<code>price</code>、<code>stock</code>。但真实的电商商品系统远比这复杂。</p>

<p>考虑这样一个场景：一款 Nike Air Max 运动鞋，有红色/蓝色/白色三种颜色，每种颜色有 36~45 共 10 个尺码，还分国内版和海外版。这就是 3 × 10 × 2 = <strong>60 个库存单元</strong>，但在用户眼中，它只是"一款鞋"。</p>

<p>这就是商品系统需要解决的核心矛盾：<strong>用户看到的是一个商品，系统管理的是数十甚至数百个库存单元。</strong></p>

<hr>

<h2 id="2-2-核心概念-SPU-与-SKU">2.2 核心概念：SPU 与 SKU</h2>

<h3 id="2-2-1-SPU-Standard-Product-Unit-标准产品单元">2.2.1 SPU（Standard Product Unit，标准产品单元）</h3>

<p>SPU 是<strong>商品的抽象描述</strong>，代表一类商品的公共属性。</p>

<p>例如：</p>
<li style="margin-left:0px">"Nike Air Max 2024 运动鞋" 是一个 SPU</li>
<li style="margin-left:0px">"iPhone 15 Pro" 是一个 SPU</li>
<li style="margin-left:0px">"农夫山泉 550ml 矿泉水" 是一个 SPU</li>

<p>SPU 包含的信息：</p>
<li style="margin-left:0px">商品名称、品牌</li>
<li style="margin-left:0px">商品主图、详情图</li>
<li style="margin-left:0px">商品描述、卖点</li>
<li style="margin-left:0px">所属类目</li>
<li style="margin-left:0px">公共属性（材质、产地等）</li>

<h3 id="2-2-2-SKU-Stock-Keeping-Unit-库存量单元">2.2.2 SKU（Stock Keeping Unit，库存量单元）</h3>

<p>SKU 是<strong>可以独立销售的最小库存单元</strong>，是真正卖给用户的东西。</p>

<p>同一个 SPU 下，不同规格组合就构成不同的 SKU：</p>

<pre><code class="language-">SPU: Nike Air Max 2024 运动鞋
  ├── SKU-001: 红色 + 39码  → 库存: 50件, 价格: 899元
  ├── SKU-002: 红色 + 40码  → 库存: 30件, 价格: 899元
  ├── SKU-003: 蓝色 + 39码  → 库存: 0件,  价格: 929元
  ├── SKU-004: 蓝色 + 40码  → 库存: 20件, 价格: 929元
  └── ...（共60个SKU）</code></pre>

<p><strong>关键区别</strong>：</p>

<table>
<tr>
<th>维度</th>
<th>SPU</th>
<th>SKU</th>
</tr>
<tr>
<td>---</td>
<td>---</td>
<td>---</td>
</tr>
<tr>
<td>粒度</td>
<td>商品级</td>
<td>规格级</td>
</tr>
<tr>
<td>库存</td>
<td>无（汇总值）</td>
<td>有（精确到规格）</td>
</tr>
<tr>
<td>价格</td>
<td>显示范围（899-999元）</td>
<td>精确价格</td>
</tr>
<tr>
<td>用途</td>
<td>商品展示、搜索</td>
<td>下单、库存管理</td>
</tr>
</table>

<h3 id="2-2-3-规格-Specification-与规格值">2.2.3 规格（Specification）与规格值</h3>

<p>规格是 SKU 之间区分的维度，规格值是具体的取值。</p>

<pre><code class="language-">规格: 颜色      规格值: [红色, 蓝色, 白色]
规格: 尺码      规格值: [36, 37, 38, 39, 40, 41, 42, 43, 44, 45]
规格: 版本      规格值: [国内版, 海外版]</code></pre>

<p>每个 SKU 对应规格值的一个组合：<code>{颜色: 红色, 尺码: 39, 版本: 国内版}</code>。</p>

<hr>

<h2 id="2-3-类目体系">2.3 类目体系</h2>

<h3 id="2-3-1-什么是类目">2.3.1 什么是类目</h3>

<p>类目（Category）是商品的分类体系，通常是树形结构：</p>

<pre><code class="language-">电子产品（一级）
  ├── 手机（二级）
  │     ├── 苹果手机（三级，叶子节点）
  │     ├── 华为手机（三级）
  │     └── 小米手机（三级）
  ├── 电脑（二级）
  │     ├── 笔记本电脑（三级）
  │     └── 台式机（三级）
  └── 平板（二级）

服装（一级）
  ├── 男装（二级）
  │     ├── T恤（三级）
  │     └── 裤子（三级）
  └── 女装（二级）</code></pre>

<p>阿里的类目体系有<strong>数万个叶子节点</strong>，每个叶子类目对应一套专属的属性模板（卖手机需要填屏幕尺寸、内存；卖食品需要填保质期、产地）。</p>

<h3 id="2-3-2-类目与属性的关系">2.3.2 类目与属性的关系</h3>

<p>类目决定了商品需要填写哪些属性。属性分两种：</p>

<p>1. <strong>销售属性</strong>：直接影响 SKU 区分，用于生成 SKU 矩阵，如颜色、尺码</p>
<p>2. <strong>非销售属性</strong>：用于搜索和展示，如材质、产地、品牌</p>

<pre><code class="language-">叶子类目: 运动鞋
  销售属性:
    - 颜色（必填）
    - 尺码（必填）
  非销售属性:
    - 品牌（必填）
    - 材质（选填）
    - 鞋跟高度（选填）
    - 适用季节（选填）</code></pre>

<h3 id="2-3-3-类目的树形存储">2.3.3 类目的树形存储</h3>

<p>类目树最常用的存储方式是<strong>邻接表</strong>加<strong>路径枚举</strong>：</p>

<pre><code class="language-sql">CREATE TABLE category (
    id          BIGINT      NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(64) NOT NULL COMMENT '类目名称',
    parent_id   BIGINT      NOT NULL DEFAULT 0 COMMENT '父类目ID，根节点为0',
    level       TINYINT     NOT NULL COMMENT '层级，从1开始',
    path        VARCHAR(256) NOT NULL COMMENT '路径，如 /1/10/100/',
    sort_order  INT         NOT NULL DEFAULT 0 COMMENT '同级排序',
    is_leaf     TINYINT     NOT NULL DEFAULT 0 COMMENT '是否叶子节点',
    status      TINYINT     NOT NULL DEFAULT 1 COMMENT '状态：1启用 0禁用',
    created_at  DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_parent_id (parent_id),
    INDEX idx_path (path)
) COMMENT='商品类目表';</code></pre>

<p><code>path</code> 字段存储从根到当前节点的完整路径，查询某节点的所有子节点只需：</p>

<pre><code class="language-sql">SELECT * FROM category WHERE path LIKE '/1/10/%';</code></pre>

<hr>

<h2 id="2-4-数据模型设计">2.4 数据模型设计</h2>

<h3 id="2-4-1-完整的商品数据模型">2.4.1 完整的商品数据模型</h3>

<pre><code class="language-">category（类目）
    │
    └── spu（商品）
          ├── spu_attribute（商品属性值）
          ├── spu_image（商品图片）
          └── sku（库存单元）
                ├── sku_spec（SKU规格值）
                └── sku_snapshot（SKU快照，随订单创建）</code></pre>

<h3 id="2-4-2-核心表-SQL">2.4.2 核心表 SQL</h3>

<p><strong>SPU 表</strong>：</p>

<pre><code class="language-sql">CREATE TABLE spu (
    id              BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    spu_code        VARCHAR(32)  NOT NULL UNIQUE COMMENT 'SPU编码，对外展示',
    name            VARCHAR(256) NOT NULL COMMENT '商品名称',
    category_id     BIGINT       NOT NULL COMMENT '叶子类目ID',
    brand_id        BIGINT       COMMENT '品牌ID',
    merchant_id     BIGINT       NOT NULL COMMENT '商家ID',
    main_image      VARCHAR(512) NOT NULL COMMENT '主图URL',
    description     TEXT         COMMENT '商品详情（富文本）',
    status          TINYINT      NOT NULL DEFAULT 0 COMMENT '0草稿 1上架 2下架 3违规下架',
    sale_count      BIGINT       NOT NULL DEFAULT 0 COMMENT '累计销量',
    created_at      DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_category_id (category_id),
    INDEX idx_merchant_id (merchant_id)
) COMMENT='SPU商品主表';</code></pre>

<p><strong>SKU 表</strong>：</p>

<pre><code class="language-sql">CREATE TABLE sku (
    id              BIGINT      NOT NULL AUTO_INCREMENT PRIMARY KEY,
    sku_code        VARCHAR(32) NOT NULL UNIQUE COMMENT 'SKU编码',
    spu_id          BIGINT      NOT NULL COMMENT '所属SPU',
    merchant_id     BIGINT      NOT NULL COMMENT '商家ID',
    price           BIGINT      NOT NULL COMMENT '销售价格，单位分',
    original_price  BIGINT      NOT NULL COMMENT '划线价（原价），单位分',
    cost_price      BIGINT      COMMENT '成本价，单位分（仅商家可见）',
    stock           INT         NOT NULL DEFAULT 0 COMMENT '可售库存',
    locked_stock    INT         NOT NULL DEFAULT 0 COMMENT '锁定库存（已下单未支付）',
    spec_json       VARCHAR(512) NOT NULL COMMENT '规格JSON，如{"颜色":"红色","尺码":"39"}',
    weight          INT         COMMENT '重量，单位克',
    status          TINYINT     NOT NULL DEFAULT 1 COMMENT '1正常 0下架',
    created_at      DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      DATETIME    NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_spu_id (spu_id),
    INDEX idx_merchant_id (merchant_id)
) COMMENT='SKU库存单元表';</code></pre>

<p><strong>规格定义表</strong>：</p>

<pre><code class="language-sql">CREATE TABLE spec_definition (
    id          BIGINT      NOT NULL AUTO_INCREMENT PRIMARY KEY,
    spu_id      BIGINT      NOT NULL COMMENT '所属SPU',
    name        VARCHAR(64) NOT NULL COMMENT '规格名，如"颜色"',
    sort_order  INT         NOT NULL DEFAULT 0,
    INDEX idx_spu_id (spu_id)
) COMMENT='规格定义表';

CREATE TABLE spec_value (
    id                  BIGINT      NOT NULL AUTO_INCREMENT PRIMARY KEY,
    spec_definition_id  BIGINT      NOT NULL COMMENT '所属规格定义',
    spu_id              BIGINT      NOT NULL COMMENT '所属SPU',
    value               VARCHAR(64) NOT NULL COMMENT '规格值，如"红色"',
    image               VARCHAR(512) COMMENT '规格图片（颜色规格通常有图）',
    sort_order          INT         NOT NULL DEFAULT 0,
    INDEX idx_spu_id (spu_id)
) COMMENT='规格值表';</code></pre>

<hr>

<h2 id="2-5-商品快照机制">2.5 商品快照机制</h2>

<h3 id="2-5-1-为什么需要快照">2.5.1 为什么需要快照</h3>

<p>商品价格随时可能变化：促销打折、价格调整、商家修改。如果订单直接关联 SKU 的当前价格，就会出现这样的问题：</p>

<blockquote><p>用户 2024年1月1日下单购买了一双鞋，价格 899 元。商家在 2024年2月1日将价格改为 999 元。用户查询历史订单时看到的价格是 999 元——这显然是错误的。</p></blockquote>

<p>因此，<strong>下单时必须对 SKU 的关键信息做快照</strong>，永久保存在订单中。</p>

<h3 id="2-5-2-快照存什么">2.5.2 快照存什么</h3>

<p>快照需要保存的信息：</p>

<table>
<tr>
<th>字段</th>
<th>原因</th>
</tr>
<tr>
<td>---</td>
<td>---</td>
</tr>
<tr>
<td>商品名称</td>
<td>商品可能被修改名称或下架</td>
</tr>
<tr>
<td>商品主图</td>
<td>图片可能被替换</td>
</tr>
<tr>
<td>SKU 规格</td>
<td>规格描述可能变化</td>
</tr>
<tr>
<td>SKU 价格</td>
<td>核心：锁定下单时的价格</td>
</tr>
<tr>
<td>商家信息</td>
<td>商家可能更名</td>
</tr>
</table>

<p><strong>快照 SQL</strong>：</p>

<pre><code class="language-sql">CREATE TABLE sku_snapshot (
    id              BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    order_id        VARCHAR(32)  NOT NULL COMMENT '关联订单号',
    sub_order_id    VARCHAR(32)  NOT NULL COMMENT '关联子单号',
    sku_id          BIGINT       NOT NULL COMMENT '原始SKU ID',
    spu_id          BIGINT       NOT NULL COMMENT '原始SPU ID',
    spu_name        VARCHAR(256) NOT NULL COMMENT '商品名称快照',
    main_image      VARCHAR(512) NOT NULL COMMENT '商品主图快照',
    spec_json       VARCHAR(512) NOT NULL COMMENT '规格快照，如{"颜色":"红色","尺码":"39"}',
    price           BIGINT       NOT NULL COMMENT '下单时价格，单位分',
    quantity        INT          NOT NULL COMMENT '购买数量',
    merchant_id     BIGINT       NOT NULL COMMENT '商家ID快照',
    merchant_name   VARCHAR(128) NOT NULL COMMENT '商家名称快照',
    created_at      DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_order_id (order_id),
    INDEX idx_sub_order_id (sub_order_id)
) COMMENT='SKU下单快照表';</code></pre>

<h3 id="2-5-3-快照的存储优化">2.5.3 快照的存储优化</h3>

<p>快照表数据量巨大（每笔订单至少一条快照），阿里的优化方案：</p>

<p>1. <strong>快照去重</strong>：同一个 SKU 在同一个价格下的快照，多个订单共用一份，通过 <code>content_hash</code> 去重</p>
<p>2. <strong>冷热分离</strong>：超过 6 个月的快照归档到低成本存储（OSS/HDFS）</p>
<p>3. <strong>压缩存储</strong>：对快照的 JSON 内容进行压缩</p>

<pre><code class="language-sql">CREATE TABLE sku_snapshot_content (
    content_hash    VARCHAR(64)  NOT NULL PRIMARY KEY COMMENT 'MD5(快照内容)',
    content         TEXT         NOT NULL COMMENT '快照内容JSON',
    created_at      DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP
) COMMENT='SKU快照内容去重表';

CREATE TABLE sku_snapshot_ref (
    sub_order_id    VARCHAR(32)  NOT NULL PRIMARY KEY COMMENT '子单号',
    content_hash    VARCHAR(64)  NOT NULL COMMENT '指向快照内容',
    INDEX idx_content_hash (content_hash)
) COMMENT='子单到快照的引用表';</code></pre>

<hr>

<h2 id="2-6-SKU-状态管理">2.6 SKU 状态管理</h2>

<h3 id="2-6-1-SKU-状态机">2.6.1 SKU 状态机</h3>

<pre><code class="language-">草稿(DRAFT)
    │ 商家提交审核
    ▼
审核中(REVIEWING)
    ├── 审核通过 ──→ 上架(ON_SALE)
    └── 审核拒绝 ──→ 已拒绝(REJECTED)

上架(ON_SALE)
    ├── 商家手动下架 ──→ 已下架(OFF_SALE)
    ├── 库存售罄 ────→ 已售罄(SOLD_OUT)  [自动]
    └── 平台违规处理 → 违规下架(BANNED)

已下架(OFF_SALE)
    └── 商家重新上架 ──→ 上架(ON_SALE)

已售罄(SOLD_OUT)
    └── 商家补充库存 ──→ 上架(ON_SALE)  [自动]</code></pre>

<h3 id="2-6-2-库存状态的精细化管理">2.6.2 库存状态的精细化管理</h3>

<p>SKU 的库存不是一个简单的数字，而是由多个状态组成：</p>

<pre><code class="language-">总库存 = 可售库存 + 锁定库存 + 已售库存

可售库存：用户可以购买的数量
锁定库存：用户已下单但未支付，库存被预占
已售库存：已支付完成，库存被最终扣减</code></pre>

<p>状态流转：</p>

<pre><code class="language-">下单 → 可售库存 -1，锁定库存 +1
支付成功 → 锁定库存 -1，已售库存 +1
取消/超时 → 锁定库存 -1，可售库存 +1（归还）
退货完成 → 已售库存 -1，可售库存 +1（归还，若商品可二次销售）</code></pre>

<hr>

<h2 id="2-7-商品搜索与索引">2.7 商品搜索与索引</h2>

<h3 id="2-7-1-为什么不能用-MySQL-做商品搜索">2.7.1 为什么不能用 MySQL 做商品搜索</h3>

<p>MySQL 的 <code>LIKE '%运动鞋%'</code> 无法利用索引，全表扫描在千万级数据下性能极差。商品搜索需要：</p>

<li style="margin-left:0px">全文检索（支持分词）</li>
<li style="margin-left:0px">多维度筛选（类目 + 品牌 + 价格区间 + 规格）</li>
<li style="margin-left:0px">按销量、价格、评分等多字段排序</li>
<li style="margin-left:0px">近似搜索（用户输入"耐克"也能找到"Nike"）</li>

<p>因此商品搜索通常使用 <strong>Elasticsearch</strong>。</p>

<h3 id="2-7-2-商品-ES-索引设计">2.7.2 商品 ES 索引设计</h3>

<pre><code class="language-json">{
  "mappings": {
    "properties": {
      "spu_id":       { "type": "long" },
      "name":         { "type": "text", "analyzer": "ik_max_word" },
      "category_id":  { "type": "long" },
      "brand_id":     { "type": "long" },
      "merchant_id":  { "type": "long" },
      "min_price":    { "type": "long" },
      "max_price":    { "type": "long" },
      "sale_count":   { "type": "long" },
      "status":       { "type": "integer" },
      "specs": {
        "type": "nested",
        "properties": {
          "name":  { "type": "keyword" },
          "value": { "type": "keyword" }
        }
      },
      "created_at":   { "type": "date" }
    }
  }
}</code></pre>

<h3 id="2-7-3-数据同步方案">2.7.3 数据同步方案</h3>

<p>MySQL → Elasticsearch 的数据同步方案：</p>

<p><strong>方案A：双写</strong></p>

<p>商品更新时，同时写 MySQL 和 ES。缺点：双写失败会导致数据不一致。</p>

<p><strong>方案B：监听 binlog</strong>（推荐）</p>

<p>使用 Canal 或 Debezium 监听 MySQL binlog，异步同步到 ES：</p>

<pre><code class="language-">MySQL binlog → Canal → Kafka → ES Consumer → Elasticsearch</code></pre>

<p>优点：与业务代码解耦，ES 数据最终一致；缺点：有延迟（通常 1 秒内）。</p>

<hr>

<h2 id="2-8-商品上架流程">2.8 商品上架流程</h2>

<h3 id="2-8-1-商家发布商品的完整流程">2.8.1 商家发布商品的完整流程</h3>

<pre><code class="language-">1. 选择类目
      ↓
2. 填写基础信息（名称、品牌、主图）
      ↓
3. 填写类目属性（根据类目模板动态渲染表单）
      ↓
4. 配置销售规格（选择规格维度，如颜色+尺码）
      ↓
5. 生成 SKU 矩阵（系统自动生成所有规格组合）
      ↓
6. 填写各 SKU 的价格和库存
      ↓
7. 提交审核
      ↓
8. 平台审核（人工+AI）
      ↓
9. 审核通过 → 上架</code></pre>

<h3 id="2-8-2-SKU-矩阵生成">2.8.2 SKU 矩阵生成</h3>

<p>当商家选择了颜色（3个值）× 尺码（10个值）时，系统需要生成 30 个 SKU 的录入表格：</p>

<pre><code class="language-java">public List<SkuMatrix> generateSkuMatrix(List<SpecDefinition> specs) {
    List<List<SpecValue>> specValueGroups = specs.stream()
            .map(SpecDefinition::getValues)
            .collect(Collectors.toList());
    List<List<SpecValue>> combinations = cartesianProduct(specValueGroups);
    return combinations.stream()
            .map(combo -> {
                SkuMatrix matrix = new SkuMatrix();
                Map<String, String> specMap = combo.stream()
                        .collect(Collectors.toMap(
                                v -> v.getSpecDefinition().getName(),
                                SpecValue::getValue));
                matrix.setSpecJson(JSON.toJSONString(specMap));
                return matrix;
            })
            .collect(Collectors.toList());
}

private <T> List<List<T>> cartesianProduct(List<List<T>> lists) {
    List<List<T>> result = new ArrayList<>();
    result.add(new ArrayList<>());
    for (List<T> list : lists) {
        List<List<T>> newResult = new ArrayList<>();
        for (List<T> existing : result) {
            for (T item : list) {
                List<T> newCombination = new ArrayList<>(existing);
                newCombination.add(item);
                newResult.add(newCombination);
            }
        }
        result = newResult;
    }
    return result;
}</code></pre>

<hr>

<h2 id="2-9-大厂方案对比">2.9 大厂方案对比</h2>

<h3 id="2-9-1-阿里-庞大的类目体系与属性继承">2.9.1 阿里：庞大的类目体系与属性继承</h3>

<p>阿里淘宝/天猫的商品体系管理着数十亿 SKU，其类目体系的特点：</p>

<p>1. <strong>属性继承</strong>：子类目可以继承父类目的属性，减少重复配置</p>
<p>2. <strong>属性库共享</strong>：同一个属性（如"颜色"）在多个类目间复用，保证属性值的标准化</p>
<p>3. <strong>类目运营团队</strong>：专门的团队负责维护类目树和属性模板，防止属性爆炸</p>

<p>阿里的商品中心（IC，Item Center）是一个独立的平台，对外提供统一的商品数据服务，淘宝、天猫、盒马都使用同一套商品数据。</p>

<p><strong>典型挑战</strong>：类目迁移。当平台决定将"运动鞋"从"服装鞋帽"迁移到"运动户外"时，涉及数千万 SKU 的批量更新，需要严谨的迁移方案。</p>

<h3 id="2-9-2-京东-自营与-POP-的双轨制">2.9.2 京东：自营与 POP 的双轨制</h3>

<p>京东有两类商家：</p>

<p>1. <strong>自营（JD）</strong>：京东自己采购、销售、发货</p>
<p>2. <strong>POP（Platform Open Plan）</strong>：第三方商家入驻</p>

<p>这两类商家的 SKU 管理逻辑不同：</p>

<table>
<tr>
<th>维度</th>
<th>自营</th>
<th>POP</th>
</tr>
<tr>
<td>---</td>
<td>---</td>
<td>---</td>
</tr>
<tr>
<td>商品录入</td>
<td>采购团队统一录入，质量高</td>
<td>商家自行录入，质量参差</td>
</tr>
<tr>
<td>价格控制</td>
<td>京东定价，可以实现全网最低价承诺</td>
<td>商家自主定价</td>
</tr>
<tr>
<td>库存管理</td>
<td>与仓储系统深度集成</td>
<td>商家自管</td>
</tr>
<tr>
<td>同款商品</td>
<td>不同商家的同款商品会关联到同一个 SPU</td>
<td>可能出现重复商品</td>
</tr>
</table>

<p>京东的"一品多商家"模式：同一个 SPU（如 iPhone 15）可以由京东自营和多个 POP 商家同时销售，用户在商品详情页可以切换购买渠道。这在技术上需要 SKU 和商家的解耦设计。</p>

<h3 id="2-9-3-拼多多-SKU-合并与爆款治理">2.9.3 拼多多：SKU 合并与爆款治理</h3>

<p>拼多多面临严重的<strong>重复商品问题</strong>：同一款商品被数百个商家重复发布，搜索结果充斥着低质重复 SKU。</p>

<p>拼多多的解决方案：</p>

<p>1. <strong>商品聚合</strong>：通过图片相似度 + 标题语义相似度，自动将同款商品聚合为一个展示卡片</p>
<p>2. <strong>爆款 SKU</strong>：聚合后，销量最高的 SKU 成为"爆款"，获得更多流量</p>
<p>3. <strong>商家竞价</strong>：多个商家的同款商品，通过价格竞争决定谁的商品在聚合卡片中展示</p>

<p>这带来了独特的技术挑战：需要实时计算数十亿 SKU 之间的相似度。</p>

<h3 id="2-9-4-字节-抖音电商-内容与商品的绑定">2.9.4 字节（抖音电商）：内容与商品的绑定</h3>

<p>抖音电商的商品有一个额外维度：<strong>内容关联</strong>。</p>

<p>每个商品需要关联到对应的短视频/直播间，这影响：</p>

<p>1. <strong>商品排序</strong>：与高播放量视频绑定的商品会获得更多曝光</p>
<p>2. <strong>佣金计算</strong>：同一个 SKU 通过不同达人的链接售出，佣金费率不同</p>
<p>3. <strong>商品链接</strong>：达人推广时使用专属的商品链接（携带达人 ID），用于后续分佣</p>

<hr>

<h2 id="2-10-踩坑经验">2.10 踩坑经验</h2>

<h3 id="2-10-1-规格组合爆炸">2.10.1 规格组合爆炸</h3>

<p><strong>问题</strong>：某商家销售定制 T 恤，支持 10 种颜色 × 15 个尺码 × 5 种款式 × 3 种材质 = <strong>2250 个 SKU</strong>。系统允许用户选择任意规格组合，SKU 录入页面直接崩溃。</p>

<p><strong>解决方案</strong>：</p>
<p>1. 限制规格维度数量（建议不超过 3 个）</p>
<p>2. 限制每个规格的取值数量（建议不超过 20 个）</p>
<p>3. 对于极端场景（定制类），采用"按需生成 SKU"——用户选择规格后实时生成，而不是预先穷举所有组合</p>

<h3 id="2-10-2-价格精度问题">2.10.2 价格精度问题</h3>

<p><strong>问题</strong>：原价 99.9 元，打 8 折后应为 79.92 元。但系统存储时用整型（分），79.92 元 = 7992 分，没问题。然而如果折扣是 7.7 折，99.9 × 0.77 = 76.923 元 = 7692.3 分，需要取整。</p>

<p><strong>解决方案</strong>：</p>
<p>1. 统一<strong>向下取整</strong>（对用户有利）</p>
<p>2. 或者先计算分，再取整：<code>Math.floor(9990 * 77 / 100)</code> = 7692 分</p>
<p>3. 禁止使用 <code>float</code> 或 <code>double</code> 做价格计算，全程使用 <code>BigDecimal</code> 或整型</p>

<pre><code class="language-java">// 错误做法（精度丢失）
double price = 99.9 * 0.77; // 76.92299999999999

// 正确做法
long priceInFen = 9990L; // 99.9元 = 9990分
long discountedPrice = priceInFen * 77 / 100; // 整型运算，7692分</code></pre>

<h3 id="2-10-3-商品下架后的历史订单查询">2.10.3 商品下架后的历史订单查询</h3>

<p><strong>问题</strong>：商品下架后，历史订单详情页需要展示商品信息。如果直接关联 SKU 表查询，下架的 SKU 可能已被删除或状态变更，导致查询失败。</p>

<p><strong>解决方案</strong>：</p>
<p>1. 下单时强制创建快照，订单详情永远读快照，不读 SKU 表</p>
<p>2. SKU 不允许物理删除，只能逻辑删除（status = 0）</p>

<h3 id="2-10-4-库存数字不一致">2.10.4 库存数字不一致</h3>

<p><strong>问题</strong>：Redis 中的可售库存为 10，MySQL 中的库存为 12，两者不一致，以哪个为准？</p>

<p>这是典型的<strong>缓存与数据库不一致</strong>问题。</p>

<p><strong>解决方案</strong>：</p>
<p>1. 下单时扣 Redis（高性能），支付回调时同步更新 MySQL（最终一致）</p>
<p>2. 定时任务每分钟对账，发现不一致时以 MySQL 为准修正 Redis</p>
<p>3. 大促结束后全量同步一次</p>

<h3 id="2-10-5-多语言商品名称">2.10.5 多语言商品名称</h3>

<p><strong>问题</strong>：海外电商需要支持多语言，同一个 SKU 在不同语言环境下展示不同名称。</p>

<p><strong>错误做法</strong>：在 SKU 表加 <code>name_en</code>、<code>name_zh</code>、<code>name_ja</code> 等字段——每新增一种语言就要改表结构。</p>

<p><strong>正确做法</strong>：独立的多语言翻译表：</p>

<pre><code class="language-sql">CREATE TABLE spu_translation (
    spu_id      BIGINT      NOT NULL,
    locale      VARCHAR(16) NOT NULL COMMENT '语言代码，如zh-CN, en-US',
    name        VARCHAR(256) NOT NULL COMMENT '翻译后的名称',
    description TEXT COMMENT '翻译后的描述',
    PRIMARY KEY (spu_id, locale)
) COMMENT='SPU多语言翻译表';</code></pre>

<hr>

<h2 id="2-11-商品审核系统">2.11 商品审核系统</h2>

<h3 id="2-11-1-为什么需要商品审核">2.11.1 为什么需要商品审核</h3>

<p>电商平台需要防止：</p>
<li style="margin-left:0px">违禁商品（武器、违禁药品）</li>
<li style="margin-left:0px">假冒伪劣商品（仿名牌）</li>
<li style="margin-left:0px">违规内容（违规描述、侵权图片）</li>
<li style="margin-left:0px">价格欺诈（虚高原价，实际未优惠）</li>

<h3 id="2-11-2-审核流程">2.11.2 审核流程</h3>

<pre><code class="language-">商家提交 → 机器审核（秒级）→ 通过？
                              ├── 是 → 直接上架
                              └── 否 → 人工审核队列
                                        ├── 通过 → 上架
                                        └── 拒绝 → 通知商家，给出拒绝原因</code></pre>

<p><strong>机器审核</strong>覆盖：</p>
<li style="margin-left:0px">图片违禁内容识别（AI 模型）</li>
<li style="margin-left:0px">关键词过滤（违禁词库）</li>
<li style="margin-left:0px">价格合理性校验（与市场价格对比）</li>
<li style="margin-left:0px">品牌词保护（防止仿冒）</li>

<p><strong>人工审核</strong>处理：</p>
<li style="margin-left:0px">机器审核无法确定的灰色地带</li>
<li style="margin-left:0px">高风险类目（食品、医疗、儿童用品）强制人工审核</li>

<hr>

<h2 id="章节小结">章节小结</h2>

<p>本章建立了完整的商品与 SKU 知识体系：</p>

<li style="margin-left:0px"><strong>SPU</strong> 是商品的抽象描述，<strong>SKU</strong> 是可独立销售的最小单元</li>
<li style="margin-left:0px"><strong>类目体系</strong>是树形结构，决定商品的属性模板</li>
<li style="margin-left:0px"><strong>商品快照</strong>在下单时创建，锁定价格和规格信息，永久保存</li>
<li style="margin-left:0px"><strong>库存</strong>分为可售、锁定、已售三种状态，精确管理每个环节</li>
<li style="margin-left:0px"><strong>ES</strong> 负责商品搜索，MySQL 负责数据存储，通过 binlog 同步</li>

<p>大厂差异：阿里强调类目标准化和属性共享；京东区分自营/POP 双轨制；拼多多解决重复商品聚合；字节将内容与商品深度绑定。</p>

<p><strong>下一章</strong>：购物车与结算——用户选好商品后，在点击"提交订单"之前，系统需要做哪些复杂的计算？</p>

<hr>

<p><em>第二章完</em></p>


<hr>


