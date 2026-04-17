# Boyang Technology - 外贸网站

根据 PDF 产品样册创建的全英文外贸网站，采用独特的深绿色 + 金色主题设计。

## 📁 网站结构

```
boyang-website/
├── index.html          # 首页
├── products.html       # 产品页面 (7 大类产品)
├── about.html          # 关于我们
├── contact.html        # 联系我们
├── css/
│   └── style.css       # 深绿 + 金色主题样式
├── js/
│   └── main.js         # JavaScript 交互
└── images/             # 图片文件夹
```

## 🚀 如何运行

### 方法 1：直接打开
直接在浏览器中打开 `index.html` 文件即可预览。

### 方法 2：使用本地服务器（推荐）
```bash
# 进入网站目录
cd C:\Users\komal\Desktop\boyang-website

# 使用 Python
python -m http.server 8080

# 或使用 Node.js
npx serve

# 或使用 PHP
php -S localhost:8080
```

然后在浏览器中访问：`http://localhost:8080`

## 📄 页面说明

### 1. 首页 (index.html)
- 英雄横幅区（渐变背景 + 几何动画）
- 6 大产品类别展示
- 公司优势（Why Boyang）
- 行业应用领域
- CTA 行动号召

### 2. 产品页面 (products.html)
- 7 大产品分类：
  - Flanges（法兰）
  - Fittings（管件）
  - Valves（阀门）
  - Pipes（管道）
  - 3PE Coating Lines（防腐生产线）⭐ 主打产品
  - Fasteners（紧固件）
  - Gaskets（垫片）
- 详细的产品规格参数
- OEM/ODM 服务介绍

### 3. 关于我们 (about.html)
- 公司简介（根据 PDF 真实信息）
- 数据统计（20+ 年经验、80+ 专利、50+ 国家）
- 使命与愿景
- 资质认证（ISO、RoHS、CE）
- 全球出口市场（泰国、俄罗斯、沙特等 10 国展示）
- 选择我们的理由

### 4. 联系我们 (contact.html)
- 联系表单（带产品兴趣选择）
- 4 种联系方式卡片
- 直接联系按钮（邮件/电话）
- FAQ 常见问题（6 个外贸常见问题）
- 地图位置占位符

## 🎨 设计特点（与 kingvanlaser.com 差异化）

| 设计元素 | kingvanlaser.com | 新设计 |
|----------|-----------------|--------|
| **主色调** | 工业蓝色 | **深绿色 (#2E7D32) + 金色 (#FFA000)** |
| **布局风格** | 传统 B2B 模块化 | **现代极简 + 不对称布局** |
| **英雄区** | 静态产品图 | **渐变背景 + 浮动几何动画** |
| **字体** | 标准无衬线 | **Poppins (标题) + Inter (正文)** |
| **卡片设计** | 直角卡片 | **圆角卡片 (16px) + 柔和阴影** |
| **导航** | 顶部横条 | **带金色下划线效果** |
| **视觉特色** | 产品网格 | **视差滚动 + 悬浮动画 + 计数器动画** |

## 📊 从 PDF 提取的真实信息

### 公司信息
- **公司名**: Boyang (Tianjin) Technology Development Co., Ltd.
- **地址**: Room 1902, Door 1, Zhangjiawo Town, Xiqing District, Tianjin
- **电话**: +86-18722349319
- **邮箱**: boyang2022@sina.com
- **微信**: dongxingxing1982

### 产品范围
- 法兰 (GB/ANSI/JIS/DIN 标准)
- 管件 (DIN/ANSI 标准)
- 阀门、管道、紧固件
- 3PE 防腐生产线 (DN159-3000mm)
- 钢管除锈设备
- 自动焊接机器人

### 出口国家
泰国、俄罗斯、沙特阿拉伯、阿联酋、伊朗、土耳其、波兰、荷兰、哈萨克斯坦、乌兹别克斯坦等

## 🛠️ 技术特点

- **响应式设计**: 支持桌面、平板、手机
- **现代 UI**: 深绿 + 金色主题，圆角设计
- **CSS 变量**: 易于主题定制
- **动画效果**: 滚动动画、悬浮效果、计数器动画
- **表单验证**: 联系表单前端验证
- **SEO 友好**: 语义化 HTML 标签
- **性能优化**: 防抖/节流函数

## 🎯 颜色方案

```css
:root {
    --primary: #2E7D32;        /* 深绿色 - 主色调 */
    --primary-dark: #1B5E20;   /* 更深的绿色 */
    --primary-light: #4CAF50;  /* 浅绿色 */
    --accent-gold: #FFA000;    /* 金色 - 强调色 */
    --accent-gold-light: #FFC107;
}
```

## 📝 需要自定义的内容

### 1. 产品图片
将实际产品图片放入 `images/` 文件夹，然后替换 HTML 中的占位 SVG：
```html
<div class="placeholder-img">
    <!-- 替换为实际图片 -->
    <img src="../images/flanges.jpg" alt="Flanges">
</div>
```

### 2. 社交媒体链接
在页脚更新社交媒体链接：
```html
<a href="YOUR_LINKEDIN_URL" aria-label="LinkedIn">...</a>
<a href="YOUR_FACEBOOK_URL" aria-label="Facebook">...</a>
```

### 3. 表单后端
联系表单目前仅前端验证，需要集成后端服务：
- **Formspree**: https://formspree.io/
- **EmailJS**: https://www.emailjs.com/
- 或自建 API

### 4. Google 地图
在 contact.html 的地图占位符处嵌入 Google Maps:
```html
<iframe src="YOUR_GOOGLE_MAPS_EMBED_URL" ...></iframe>
```

## 🌐 部署建议

### 免费托管
- **GitHub Pages**: `git push` 即可部署
- **Netlify**: 拖拽文件夹即可部署
- **Vercel**: 连接 Git 仓库自动部署

### 商业托管
- 阿里云
- 腾讯云
- AWS
- Google Cloud

## 📦 下一步建议

1. **添加真实产品图片** - 拍摄或使用 PDF 中的产品图片
2. **创建产品详情页** - 为每个产品类别创建独立页面
3. **集成表单后端** - 使用 Formspree 或自建 API
4. **添加 Google Analytics** - 进行访问统计
5. **配置 SSL 证书** - 使用 HTTPS
6. **购买域名并部署** - 如 boyang-technology.com

---

**创建日期**: 2025 年 4 月 17 日  
**版本**: 2.0 (全新设计)  
**设计风格**: 现代极简 - 深绿 + 金色主题