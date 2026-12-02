# 心象 Vistelle

**想象如何成形** · [在线体验](https://xinxiang-payathon.onrender.com/) · [打开《雾地》示例](https://xinxiang-payathon.onrender.com/?sample=poster)

心象是一款面向个人创作者的网页设计工具。用户把照片和文字放上自由画布，描述自己想表达的感觉，再根据 AI 对构图、文字层级和留白的点评，决定怎样修改作品。项目已提交 PAYATHON 2026 Vibe Pay 主赛道。

![心象桌面首页与《雾地》海报](images/desktop.webp)

## 体验一件作品

1. 在首页选择「浏览示例」打开《雾地》，或通过「开始创作」选择作品类型。
2. 在画布上移动标题、裁切照片、调整留白。例如，尝试让树成为第一眼看到的重点，再比较两种版面。
3. 登录后使用「AI 排版助手」描述你的意图，阅读点评，选择是否采用建议。完成后可预览并导出作品。

## 产品与工程

| 设计问题 | 实现 |
|---|---|
| 怎样保留创作者的决定权？ | 用 React、TypeScript 和 Konva 实现图层编辑。文字和照片在采用排版建议后仍可调整。 |
| 如何把 AI 指导与实际作品关联？ | 通过爱猹收接入支付宝收款。单件档 ¥2／3 轮绑定当前作品，跨作品档 ¥6／12 轮由同一账号共享。服务端记录订单和次数，处理重复查询。 |
| 弱网下怎样让首页及时可见、可点？ | 构建时预渲染封面，按视口加载样作图片，并为两个主入口提供原生导航。一次同设备、同条件的本地生产构建对比中，手机限速首访的海报首次可见时间从 1.08 秒降至 0.41 秒（390 × 844，1.6 Mbps，CPU 四倍降速）。 |

[查看手机端界面](images/mobile.webp)

## 权利与署名

本仓库用于项目展示。应用源码保留在私有仓库。项目原创文字、界面及品牌保留相应权利。截图中的摄影素材按各自的 Unsplash License 使用，摄影作者及原片如下。

- 《潮线》 · Angel Chavez · [摄影原页](https://unsplash.com/photos/dark-rugged-cliffs-meet-foamy-turbulent-ocean-water-uQSkhskPtrE) · [Unsplash License](https://unsplash.com/license)
- 《雾地》 · Mohammad Harris · [摄影原页](https://unsplash.com/photos/a-lone-tree-in-the-fog-on-a-hill-ONcgFgomO6M) · [Unsplash License](https://unsplash.com/license)
- 《光的剖面》 · The D · [摄影原页](https://unsplash.com/photos/abstract-architectural-forms-in-grayscale-o6Xy6Cd3Bdc) · [Unsplash License](https://unsplash.com/license)
- 《隔着一层光》 · Barney Goodman · [摄影原页](https://unsplash.com/photos/morning-light-casts-floppy-eared-dog-shadow-on-linen-curtain-NeNf5-byTSk) · [Unsplash License](https://unsplash.com/license)
