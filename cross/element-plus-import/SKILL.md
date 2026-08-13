---
name: madong-cross-element-plus-import
description: mono 框架 Element Plus 按需导入规范，PascalCase 显式 import + 全量提示函数例外；模板中必须使用 PascalCase 标签
globs:
  - "apps/admin/src/**/*.vue"
  - "apps/admin/src/**/*.tsx"
  - "apps/admin/src/**/*.ts"
  - "apps/platform/src/**/*.vue"
  - "apps/platform/src/**/*.tsx"
  - "apps/platform/src/**/*.ts"
  - "apps/install/src/**/*.vue"
  - "apps/install/src/**/*.tsx"
  - "apps/install/src/**/*.ts"
---

## 概述

mono 框架下 `unplugin-element-plus` 已配置按需引入（见 `apps/{admin,platform}/vite.config.ts`），但 **该插件在 monorepo + 复杂场景下并不 100% 可靠**（缓存失效、deep 组件扫描不到、HMR 偶尔不更新等），一旦失效就会出现：

- 标签变成原生 HTML，无样式（看起来"很糟糕"）
- 提示函数（`ElMessage` / `ElMessageBox` / `ElNotification`）正常，但表单类组件全部失效
- 排查成本极高，必须清缓存重启

因此本项目约定 **必须显式 import Element Plus 组件**（PascalCase 命名 + ESM 子路径），不依赖 `unplugin-element-plus` 的模板扫描兜底。

## 核心规则（一句话）

> **任何 `*.vue` / `*.tsx` 文件中使用 Element Plus 组件，必须在 `<script setup>`（或 `<script>`）中显式 `import { ElXxx } from 'element-plus'`，template 中必须使用 PascalCase 标签 `<ElXxx>`。**

## ✅ 正确写法

```vue
<script setup lang="ts">
import { ref } from 'vue';
import {
  ElButton,
  ElDialog,
  ElForm,
  ElFormItem,
  ElInput,
  ElMessage,
  ElRadio,
  ElRadioGroup,
  ElTag,
} from 'element-plus';
</script>

<template>
  <ElDialog v-model="visible" title="审核">
    <ElForm :model="form" label-width="80px">
      <ElFormItem label="结果">
        <ElRadioGroup v-model="action">
          <ElRadio value="approve">通过</ElRadio>
          <ElRadio value="reject">拒绝</ElRadio>
        </ElRadioGroup>
      </ElFormItem>
      <ElFormItem label="意见">
        <ElInput v-model="reason" type="textarea" :rows="4" />
      </ElFormItem>
    </ElForm>
    <template #footer>
      <ElButton @click="visible = false">取消</ElButton>
      <ElButton type="primary" @click="submit">确定</ElButton>
    </template>
  </ElDialog>
</template>
```

## ❌ 错误写法（严禁）

```vue
<!-- 错误1: 模板小写标签 + 无显式 import，依赖 unplugin 自动扫描 -->
<template>
  <el-dialog v-model="visible">
    <el-form>
      <el-form-item>
        <el-radio-group v-model="action">
          <el-radio value="approve">通过</el-radio>
        </el-radio-group>
      </el-form-item>
    </el-form>
  </el-dialog>
</template>

<!-- 错误2: 仅 import 但模板仍用小写 -->
<script setup lang="ts">
import { ElDialog, ElForm } from 'element-plus';
</script>
<template>
  <el-dialog><!-- 仍然可能因为模板解析时机问题失效 --></el-dialog>
</template>

<!-- 错误3: 整包 import（破坏按需加载） -->
<script setup lang="ts">
import * as ElPlus from 'element-plus'; // ❌ 禁止
</script>
```

## 全量提示函数例外

以下 **全量引入的提示/指令函数** 是允许的（且推荐从主入口 import，使用更简洁）：

| 名称 | 用途 | import 方式 |
|------|------|-------------|
| `ElMessage` | 消息提示 | `import { ElMessage } from 'element-plus'` |
| `ElMessageBox` | 弹窗确认/输入 | `import { ElMessageBox } from 'element-plus'` |
| `ElNotification` | 通知 | `import { ElNotification } from 'element-plus'` |
| `ElLoading` | 加载指令 | `import { ElLoading } from 'element-plus'` |
| `ElMessage` 的 `ElMessage.success/warning/error` | 同上 | 同上 |

它们在 `bootstrap.ts` 中已通过 `@vben/styles/ele` 引入全局样式，按需 tree-shaking 后体积可忽略。

## 自动注册 vs 显式 import

- ❌ **不要** 依赖 `app.use(ElPlus)` / `app.use(ElementPlus)` 全量注册
- ❌ **不要** 在模板中写 `<el-xxx>` 寄希望 `unplugin-element-plus` 兜底扫描
- ✅ **必须** 显式 import + PascalCase 标签

## 常见组件 import 一览

```typescript
import {
  ElAlert,
  ElButton,
  ElCheckbox,
  ElCheckboxGroup,
  ElDescriptions,
  ElDescriptionsItem,
  ElDialog,
  ElDivider,
  ElDrawer,
  ElEmpty,
  ElForm,
  ElFormItem,
  ElIcon,
  ElInput,
  ElInputNumber,
  ElLoading,
  ElMessage,
  ElMessageBox,
  ElNotification,
  ElOption,
  ElRadio,
  ElRadioButton,
  ElRadioGroup,
  ElSelect,
  ElSpace,
  ElSwitch,
  ElTabPane,
  ElTable,
  ElTableColumn,
  ElTabs,
  ElTag,
  ElTimePicker,
  ElTimeline,
  ElTimelineItem,
  ElTreeSelect,
  ElUpload,
} from 'element-plus';
```

## lint 规则（待补）

后续在 `eslint.config.mjs` 中可加规则禁止模板小写标签：

```javascript
// vue/no-restricted-syntax 禁止 <el-xxx>
```

## 故障排查 Checklist

当发现"表单看起来很糟糕"时：

- [ ] 检查是否漏写 import（搜索 `from 'element-plus'`）
- [ ] 检查模板标签是否是 PascalCase
- [ ] 清除 `node_modules/.vite` 缓存并重启 dev server
- [ ] 检查 `vite.config.ts` 中 `unplugin-element-plus` 是否配置 `format: 'esm'`

## 关键约定

- **PascalCase 标签 + 显式 import** 是唯一允许的 Element Plus 引入方式
- 提示函数（ElMessage 等）允许从主入口 import
- 禁止整包 import，禁止依赖 unplugin 自动扫描
- `admin` / `platform` / `install` 三个应用统一遵守

## 检查清单

- [ ] template 中的所有 `el-` 标签是否改为 PascalCase
- [ ] 是否有遗漏 import 的 Element Plus 组件
- [ ] 是否避免了整包 import
- [ ] 修改后是否重启 dev server 验证
