# DRESSVERSE — 衣境

AI 数字衣橱与虚拟时尚社区。当前为 Phase 1 前端原型。

## 当前已实现
- 响应式手机 / 桌面端布局
- Three.js / React Three Fiber 程序化 3D 人物预览，可拖动旋转
- 本地图片上传（支持手机相机/相册选择）
- 服饰分类与本地电子衣橱
- 配色换装原型、套装保存与重新穿戴
- 本地浏览器持久化（localStorage）

## 尚未接入
- 真实 AI 服装分割、服装细节重建与图像向量检索
- 照片生成专属人物、真实服装 3D 模型与布料物理
- 云端账号、跨设备同步、好友共享与社区
- 现实场景照片级虚拟试穿
- 内容审核、隐私授权与正式排行榜

## 本地运行
需要 Node.js 20.19+ 或 22.12+。

```bash
npm install
npm run dev
```

## 构建检查
```bash
npm run build
```

## 技术栈
React 19 / TypeScript / Vite / Three.js / React Three Fiber / Drei。

## 隐私说明
当前上传图片只保存在当前浏览器的本地存储中，不会上传到云端。请勿将私密照片用于公开演示.
