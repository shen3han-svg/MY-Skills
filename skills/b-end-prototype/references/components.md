# 组件规范 (Components)

各组件规格与可复用 HTML 片段。完整可运行示例见 `assets/template.html`。

## 1. 统计卡片 (Stat Card)
- 白色背景，圆角 12px，内边距 18px 20px，**图标居左、文字居右**（图标 44×44 圆角方块在前，`gap:16px`），数值 24px 粗体。
- 片段：
```html
<div class="stat-card">
  <div class="stat-icon"><i class="fa-solid fa-ticket"></i></div>
  <div class="stat-meta">
    <div class="stat-label">工单总数</div>
    <div class="stat-value">1,284</div>
    <div class="stat-trend up">↑ 12.5% 较上周</div>
  </div>
</div>
```

## 2. 筛选工具栏 (Filter Toolbar)
- flex 布局，左侧为下拉框/输入框组合，右侧为"导出"和"新建"按钮（主色填充）。表格选中行时，左侧滑出批量操作区（如"批量删除"）。
- 片段：
```html
<div class="toolbar">
  <div class="filters">
    <select class="input"><option>全部状态</option></select>
    <input class="input" placeholder="搜索 keyword" />
  </div>
  <div class="actions">
    <button class="btn ghost"><i class="fa-solid fa-download"></i> 导出</button>
    <button class="btn primary" onclick="openCreate()"><i class="fa-solid fa-plus"></i> 新建</button>
  </div>
</div>
```

## 3. 表格 (Table)
- 表头背景 `#f8fafc`，文字 `#475569`；行悬停背景 `#f8fafc`。
- 首列为 Checkbox，支持全选与多选。
- 状态标签：圆角 30px，内边距 2px 12px，字体 12px/500，背景与文字参考语义色（如发行期→蓝，存续期→成功色，已结束→警告色）。
- 操作列：图标按钮（查看、编辑、删除），悬停背景变化。
- 内容溢出：单元格内容超出宽度时显示省略号，Hover 显示原生 Title 或自定义 Tooltip。
- **对齐规范**：文本类（名称/编号/负责人/状态）左对齐；数值类（金额/数量/占比/价格等）右对齐且启用等宽数字，在 `th`/`td` 上加 `class="num"`（表头与数据列需同时加）。日期时间默认左对齐，整列保持一致。
- 片段：
```html
<table class="data-table">
  <thead>
    <tr>
      <th class="col-check"><input type="checkbox" onchange="toggleAll(this)" /></th>
      <th>编号</th><th>名称</th><th>状态</th><th>负责人</th><th class="num">金额</th><th>更新时间</th><th class="col-op">操作</th>
    </tr>
  </thead>
  <tbody id="tbody"><!-- rows rendered by JS --></tbody>
</table>
```

## 4. 分页器 (Pagination)
- 表格底部右侧，包含"总条数、每页条数下拉(10/20/50)、页码跳转"，样式与表格一致。
- 片段：
```html
<div class="pagination">
  <span class="total">共 128 条</span>
  <select class="input page-size"><option>10</option><option>20</option><option>50</option></select>
  <button class="page-btn">‹</button>
  <span class="page-now">1 / 13</span>
  <button class="page-btn">›</button>
</div>
```

## 5. 表单弹窗 (Form Modal)
- 居中显示，背景模糊，标题 + 表单字段（标签在上，输入框在下），底部取消/确认按钮。
- 必填项标签前加红色 `*`，校验失败时输入框边框标红（`#FFA39E`）并在下方显示 12px 错误提示文字（`#8B1A1A`），提交时滚动定位至第一个错误字段。
- 片段：
```html
<div class="modal-mask" id="formModal" hidden>
  <div class="modal">
    <div class="modal-head"><span>新建工单</span><i class="fa-solid fa-xmark" onclick="closeModal()"></i></div>
    <div class="modal-body">
      <label class="field"><span class="req">*</span>名称
        <input class="input" id="f-name" />
        <span class="err" id="err-name">请输入名称</span>
      </label>
    </div>
    <div class="modal-foot">
      <button class="btn ghost" onclick="closeModal()">取消</button>
      <button class="btn primary" onclick="submitForm()">确认</button>
    </div>
  </div>
</div>
```

## 6. 危险确认弹窗 (Danger Confirm)
- 删除等危险操作不可直接执行，需弹出居中确认框，确认按钮使用危险文字色（`#8B1A1A`）或危险背景色（`#FFF0EE`）搭配边框（`#FFA39E`）。
- 片段：
```html
<div class="modal-mask" id="confirmModal" hidden>
  <div class="modal confirm">
    <div class="modal-body center">
      <i class="fa-solid fa-triangle-exclamation danger-icon"></i>
      <p>确认删除该条记录？此操作不可撤销。</p>
    </div>
    <div class="modal-foot center">
      <button class="btn ghost" onclick="closeConfirm()">取消</button>
      <button class="btn danger" onclick="doDelete()">确认删除</button>
    </div>
  </div>
</div>
```

## 7. 加载与骨架屏 (Skeleton)
- 数据未加载完成时，表格区域显示 3-5 行灰色骨架屏动画。
- 片段：
```html
<tr class="skeleton-row"><td colspan="6"><div class="skeleton-bar"></div></td></tr>
```

## 8. Toast 提示 (Toast)
- 右上角滑入，3 秒后自动消失，带图标，按状态使用语义化色彩：
  - 成功：浅绿背景 `#F0F9EC`、深绿文字 `#2E5C1A`、图标 `#8BC34A`
  - 错误：浅红背景 `#FFF0EE`、深红文字 `#8B1A1A`、图标 `#FF6B5E`
- 片段：
```html
<div class="toast success"><i class="fa-solid fa-circle-check"></i><span>操作成功</span></div>
```

## 9. 空状态 (Empty State)
- 列表无数据时显示占位图标与"暂无数据"。
- 片段：
```html
<div class="empty">
  <i class="fa-regular fa-folder-open"></i>
  <p>暂无数据</p>
</div>
```

## 10. 交互与反馈 (Interaction)
- 所有按钮有 `:hover` 和 `:active` 状态。
- 表格行支持点击高亮（可扩展）。
- 必须包含：侧边栏折叠/展开、Modal 打开/关闭、表单提交校验、操作成功/失败的 Toast 提示。
