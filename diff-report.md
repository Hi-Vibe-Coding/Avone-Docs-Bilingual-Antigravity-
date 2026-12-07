# Avone 文档中文化保护元素清单（diff-report）

- **源页面**: `https://www.adornthemes.com/documentation/avone/`
- **输出文件**: `zh.html`（保留原左侧边栏导航 `#documenter_sidebar`、工单按钮 `.support-ticket` 与 `#documenter_content` 主内容区 DOM；已将相对路径的 `images/...`、`css/...`、`js/...` 补全为原站绝对 URL 以便本地直接打开正常加载图片与样式，锚点链接 `#...` 保留本地跳转）
- **忽略项**: 侧边栏外链页签 `Create custom page`（`https://www.adornthemes.com/knowledge-base/how-to-create-a-new-page-template/`）按要求暂不处理。

## 1. 交付自检结果

- **图片数量**: `159 == 159`（主内容区 158 张 + 侧边栏 Logo 1 张；全部引用原站 URL，未下载、未转码；Playwright 本地打开实测 0 张破损）
- **`<code>` / `<pre>` 代码块**: `114 == 114`（逐字节 byte-for-byte 一致）
- **`<a href>` 链接**: `178 == 178`（全部 `href` 与原文一致）
- **可翻译文本节点**: `908` 个，分 `25` 批（每批约 1500 字）完成翻译与校验。

## 2. 全局术语表

| 英文原词 | 中文译法 |
|---|---|
| `Theme` | 主题 |
| `Section` | 区块 |
| `Block` | 子块 |
| `Collection` | 系列 |
| `Preset` | 预设模板 |
| `Swatch` | 色板 |
| `Drawer` | 抽屉式购物车 / 抽屉 |
| `Quick View` | 快速查看 |
| `Megamenu` | 大型下拉菜单 |

## 3. 正文中保留未翻的文件名（共 6 个）

- `avone-install-vx.x.x.zip`
- `footer-group.json`
- `header-group.json`
- `index.json`
- `settings_data.json`
- `womens.jpg`

## 4. 受保护的 `<code>` / `<pre>` 元素清单（共 114 个，逐字节未改动）

| ID | 标签 | 原文文本内容 |
|---|---|---|
| `CODE_000` | `<code>` | `From your store Admin  → Click Settings → Locate Customer accounts` |
| `CODE_001` | `<code>` | `From your store Admin → Click Settings → Locate Shipping and delivery` |
| `CODE_002` | `<code>` | `From your store Admin → Click Settings → Locate General → Store defaults` |
| `CODE_003` | `<code>` | `From your store admin → Click Content → Menus →` |
| `CODE_004` | `<code>` | `In the theme editor →   Click Header →   Add block→   Click Single Link` |
| `CODE_005` | `<code>` | `In the theme editor →   Click  Header  →   Add block→    Click Dropdown Menu` |
| `CODE_006` | `<code>` | `From your store admin → Click Content → Menus → Click Add menu` |
| `CODE_007` | `<code>` | `In the theme editor →   Click  Header  →   Add block→    Click MM Simple` |
| `CODE_008` | `<code>` | `In the theme editor →   Click  Header  →   Add block→    Click MM Products` |
| `CODE_009` | `<code>` | `From your store admin → Click Content → Menus → Click Add menu` |
| `CODE_010` | `<code>` | `In the theme editor →   Click Header →   Add block→    Click MM Top Image Columns` |
| `CODE_011` | `<code>` | `From your store admin → Click Content → Menus → Click Add menu` |
| `CODE_012` | `<code>` | `In the theme editor →   Click  Header  →   Add block→    Click  MM Links with Image` |
| `CODE_013` | `<code>` | `From your store admin → Click Content → Menus → Click Add menu` |
| `CODE_014` | `<code>` | `In the theme editor →   Click  Header  →   Add block→    Click  Add MM Advanced` |
| `CODE_015` | `<code>` | `From your store admin → Click Content → Menus → Click Add menu` |
| `CODE_016` | `<code>` | `In the theme editor →   Click  Header  →   Add block→    Click  Add MM Advanced` |
| `CODE_017` | `<code>` | `In the theme editor → Click Theme settings → Navigation → Scroll down to "Menu labels"` |
| `CODE_018` | `<code>` | `From your store admin → Click Online Store →  Click Content → Menus → Select Menu  → Click on Menu items` |
| `CODE_019` | `<code>` | `In the theme editor → Under Header Group → click on  Add section` |
| `CODE_020` | `<code>` | `In the theme editor → Scroll down to bottom Footer Group → click Footer setion` |
| `CODE_021` | `<code>` | `In the theme editor  → Click "Theme settings" icon → Locate Cart` |
| `CODE_022` | `<code>` | `From your shopify store admin → Click "Online Store" → Locate theme you want to customize →      Click Edit theme but...` |
| `CODE_023` | `<code>` | `In the theme editor →   Click "Add section"  →   Search section "Products Rows" and click to add` |
| `CODE_024` | `<code>` | `In the theme editor →   Click "Add section"  →   Search section "Featured Product" and click to add` |
| `CODE_025` | `<code>` | `In the theme editor →   Click "Add section"  →   Search section "Products : carousel" and click to add` |
| `CODE_026` | `<code>` | `In the theme editor →   Click "Add section"  →   Search section "Products : listing" and click to add.` |
| `CODE_027` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Products : tabs " and click to add` |
| `CODE_028` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Products : with banner " and click to add` |
| `CODE_029` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Shop the look" and click to add` |
| `CODE_030` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Instagram shop" and click to add` |
| `CODE_031` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Lookbook shop" and click to add` |
| `CODE_032` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Shoppable videos" and click to add` |
| `CODE_033` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Gradient overlay" and click to add` |
| `CODE_034` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Text below" and click to add` |
| `CODE_035` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Text on hover" and click to add` |
| `CODE_036` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Text overlay" and click to add` |
| `CODE_037` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Countdown timer" and click to add` |
| `CODE_038` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Offer bar" and click to add` |
| `CODE_039` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Offer bar : columns" and click to add` |
| `CODE_040` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Rich Text Block" and click to add` |
| `CODE_041` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Scrolling content" and click to add` |
| `CODE_042` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Testimonials" and click to add` |
| `CODE_043` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Text with icons" and click to add` |
| `CODE_044` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Slideshow" and click to add` |
| `CODE_045` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Slideshow split" and click to add` |
| `CODE_046` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Brands list" and click to add` |
| `CODE_047` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Image carousel" and click to add` |
| `CODE_048` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Image comparison" and click to add` |
| `CODE_049` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Image gallery" and click to add` |
| `CODE_050` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Image masonry" and click to add` |
| `CODE_051` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Blog posts" and click to add` |
| `CODE_052` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "FAQs" and click to add` |
| `CODE_053` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Featured banner" and click to add` |
| `CODE_054` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Image with text" and click to add` |
| `CODE_055` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Layered images with text" and click to add` |
| `CODE_056` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Multicolumn" and click to add` |
| `CODE_057` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Scrolling image" and click to add` |
| `CODE_058` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Video" and click to add` |
| `CODE_059` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Video in background" and click to add` |
| `CODE_060` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Grid Banners" and click to add` |
| `CODE_061` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Hero banner" and click to add` |
| `CODE_062` | `<code>` | `In the theme editor →   Click "Add section"  → click "Masonry banners"` |
| `CODE_063` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Custom content" and click to add` |
| `CODE_064` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Custom content : masonry" and click to add` |
| `CODE_065` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Contact form" and click to add` |
| `CODE_066` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Map" and click to add` |
| `CODE_067` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Newsletter" and click to add` |
| `CODE_068` | `<code>` | `In the theme editor →   Click "Add section"  →  Search section "Store locator" and click to add` |
| `CODE_069` | `<code>` | `In the theme editor →   Click "Theme settings" icon→` |
| `CODE_070` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Layout Style"` |
| `CODE_071` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "General"` |
| `CODE_072` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Typography and colors"` |
| `CODE_073` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Buttons"` |
| `CODE_074` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Navigation"` |
| `CODE_075` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Search"` |
| `CODE_076` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Products grid"` |
| `CODE_077` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Product swatches"` |
| `CODE_078` | `<code>` | `In the theme editor →   Select "Products → Default product" from top dropdown menu→  Locate "Size chart"` |
| `CODE_079` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Currency & Language"` |
| `CODE_080` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Animaton"` |
| `CODE_081` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Age verification popup"` |
| `CODE_082` | `<code>` | `In the theme editor → Select "Collections → Default collection" from top dropdown menu → Click Collection page (secti...` |
| `CODE_083` | `<code>` | `From theme editor(Edit theme) –> Open the drop-down menu at the top of the page –> Collections  –> Default collection` |
| `CODE_084` | `<code>` | `From Theme editor(Edit theme)→ Scroll down to "Custom Colors" section` |
| `CODE_085` | `<code>` | `From Theme editor(Edit theme) –> Open the drop-down menu at the top of the page –> Collections  –> Default collection` |
| `CODE_086` | `<code>` | `From your store admin → Click "Products" → Click any product → Scroll down to "Tags" block.` |
| `CODE_087` | `<code>` | `From your store admin → Click "Products" → Click any product → Scroll down to "Tags" block.` |
| `CODE_088` | `<code>` | `In the theme editor(Edit theme)→   Select "Products → Default product" from top dropdown menu→  Locate "Product page"` |
| `CODE_089` | `<code>` | `From your shopify store admin→ Click Products → Select any product you want to edit →` |
| `CODE_090` | `<code>` | `From Theme editor(Edit theme)→ Scroll down to Custom Colors section → Add Color` |
| `CODE_091` | `<code>` | `From your Shopify admin → Click Settings → Payments.` |
| `CODE_092` | `<code>` | `From theme editor(Edit theme) –> Open the drop-down menu at the top of the page –> Products  –> Default product  –>  ...` |
| `CODE_093` | `<code>` | `From Theme editor(Edit theme) –> Open the drop-down menu at the top of the page –> Products  –> Default product` |
| `CODE_094` | `<code>` | `From Theme editor(Edit theme) –> Open the drop-down menu at the top of the page –> Products  –> Default product` |
| `CODE_095` | `<code>` | `From Theme editor(Edit theme) –> Click Edit theme button –> Open the drop-down menu at the top of the page –> Product...` |
| `CODE_096` | `<code>` | `From your store admin → Click Online Store→ Pages→ Click Add page:` |
| `CODE_097` | `<code>` | `In the theme editor → Select Contact Page from top dropdown menu` |
| `CODE_098` | `<code>` | `From your store admin → Click Online Store→ Pages→ Click Add page:` |
| `CODE_099` | `<code>` | `In the theme editor → Select About Page from top dropdown menu` |
| `CODE_100` | `<code>` | `From your store admin → Click Online Store→ Pages→ Click Add page:` |
| `CODE_101` | `<code>` | `In the theme editor → Select FAQ Page from top dropdown menu` |
| `CODE_102` | `<code>` | `From your store admin → Click Online Store→ Pages→ Click Add page:` |
| `CODE_103` | `<code>` | `In the theme editor → Theme Settings → General` |
| `CODE_104` | `<code>` | `From your store admin → Click Online Store→ Pages→ Click Add page:` |
| `CODE_105` | `<code>` | `In the theme editor → Select Lookbook Page from top dropdown menu` |
| `CODE_106` | `<code>` | `In the theme editor → Select Blogs → Default blog (from top dropdown menu)` |
| `CODE_107` | `<code>` | `In the theme editor → scroll down to Overlay Group ( right below footer group)` |
| `CODE_108` | `<code>` | `In the theme editor → scroll down to Overlay Group → Click  Exit popup section` |
| `CODE_109` | `<code>` | `In the theme editor → scroll down to Overlay Group → Click  Newsletter popup section` |
| `CODE_110` | `<code>` | `In the theme editor → scroll down to Overlay Group → Click  Products notification section` |
| `CODE_111` | `<code>` | `In the theme editor →   Click "Theme settings"  →  Locate "Quickview` |
| `CODE_112` | `<code>` | `In the theme editor → scroll down to Overlay Group → Click  Mobile toolbar section` |
| `CODE_113` | `<code>` | `From your store admin → Click Online Store → Locate Theme you want to edit  and click on Edit defaul theme content` |

## 5. 受保护的 `<img>` ID 映射清单（共 158 张，原样引用 `src`）

| ID | `src` | `alt` | 尺寸 |
|---|---|---|---|
| `IMG_000` | `images/get15-off.jpg` | Save on Avone shopify theme | - |
| `IMG_001` | `images/free-shopify-store.webp` | Create a free shopify store | 600x800 |
| `IMG_002` | `images/avone-install-1.jpg` | Install avone shopify theme Default Demo | 1000x605 |
| `IMG_003` | `images/avone-install-2.jpg` | Avone shopify theme package | 511x204 |
| `IMG_004` | `images/avone-install-3.jpg?new` | Demo pre-sets | 383x261 |
| `IMG_005` | `images/avone-install-4-new.jpg` | Avone shopify theme demo files | 383x261 |
| `IMG_006` | `images/avone-install-5.jpg` | Shopify theme library: open the Avone theme actions menu and click Edit code | 730x380 |
| `IMG_007` | `images/avone-install-6-new.jpg` | Shopify code editor: open templates/index.json to paste the Avone demo preset | 927x493 |
| `IMG_008` | `images/avone-install-7-new.jpg` | Shopify code editor: open config/settings_data.json to paste the Avone demo preset | 927x420 |
| `IMG_009` | `images/shipping-rate.jpg` | Shopify customer accounts settings: show login links and choose legacy accounts | 725x292 |
| `IMG_010` | `images/currency.jpg` | Shopify store defaults: change store currency formatting | 728x287 |
| `IMG_011` | `images/main-menu-new.jpg` | Shopify admin Content > Menus: create a new menu and add menu items | 1106x539 |
| `IMG_012` | `images/single-link.jpg` | Avone header with single menu links and no dropdown | 628x40 |
| `IMG_013` | `images/single-link-settings.webp` | Avone theme editor: add a Single link block to the header | 964x739 |
| `IMG_014` | `images/dropdown.jpg` | Avone dropdown menu with level 1 to level 4 menu items | 687x241 |
| `IMG_015` | `images/dropdown-1.jpg` | Shopify menu items nested in levels for an Avone dropdown menu | 645x537 |
| `IMG_016` | `images/dropdown-2.webp` | Avone theme editor: add a Dropdown menu block and select its submenu | 911x546 |
| `IMG_017` | `images/mmsimple-1.webp` | Avone simple megamenu with link columns and promo images | 1756x886 |
| `IMG_018` | `images/mmsimple-2.jpg` | Shopify menu items for the Avone simple megamenu | 687x572 |
| `IMG_019` | `images/mmsimple-3.webp` | Avone theme editor: MM Simple block settings with submenu and image column | 1400x799 |
| `IMG_020` | `images/mmsimple-4.webp` | Avone simple megamenu with images shown in a bottom row | 1542x780 |
| `IMG_021` | `images/mmproducts-1.webp` | Avone products megamenu with category links and best seller products | 1536x669 |
| `IMG_022` | `images/mmproducts-2.webp` | Avone theme editor: MM Products block with products and banner settings | 1536x827 |
| `IMG_023` | `images/mmtopimg-1.jpg` | Avone megamenu with top image columns | 827x426 |
| `IMG_024` | `images/mmtopimg-2.webp` | Avone theme editor: MM Top image columns block column settings | 1350x638 |
| `IMG_025` | `images/mmlinksimage-1.jpg` | Avone megamenu links with category images | 780x462 |
| `IMG_026` | `images/mmlinksimage-2.jpg` | Shopify menu items with matching image files for the Avone megamenu | 664x548 |
| `IMG_027` | `images/mmlinksimage-3.webp` | Avone theme editor: MM Links with image block settings | 304x700 |
| `IMG_028` | `images/mm-advanced1.webp` | Avone advanced vertical megamenu with submenu links and products | 1232x478 |
| `IMG_029` | `https://www.adornthemes.com/wp-content/uploads/2019/06/mm-advanced.jpg` | Shopify menu with sub menu items for the Avone advanced megamenu | 900x743 |
| `IMG_030` | `images/mm-collection-1.webp` | Avone collections megamenu showing collection images | 1229x295 |
| `IMG_031` | `images/mm-collection-2.webp` | Shopify Categories menu used for the Avone collections megamenu | 655x671 |
| `IMG_032` | `images/m-labels-1.webp` | Avone theme settings: menu label text and background colors | 333x780 |
| `IMG_033` | `images/m-labels-2.webp` | Avone theme editor: add a label to a megamenu title | 1050x747 |
| `IMG_034` | `images/m-labels-3.webp` | Avone menu labels added to menu item titles | 1520x684 |
| `IMG_035` | `images/header-section-1.webp` | Avone theme editor: add a header section to the header group | 612x450 |
| `IMG_036` | `images/header-section-2.webp` | Avone header layouts with promotion bar, top header and scrolling content | 1546x817 |
| `IMG_037` | `images/header-section-3.webp` | Avone header menu inline section settings | 1543x839 |
| `IMG_038` | `images/footer-section-1.webp` | Avone theme editor: add blocks to the footer section | 862x685 |
| `IMG_039` | `images/footer-section-2.webp` | Avone footer settings: copyright text, payment icons and colors | 1545x843 |
| `IMG_040` | `images/footer-section-3.webp` | Avone footer contact details block settings | 1749x881 |
| `IMG_041` | `images/footer-section-4.webp` | Avone footer menu block settings | 1744x631 |
| `IMG_042` | `images/footer-section-5.webp` | Avone footer newsletter custom block settings | 1500x677 |
| `IMG_043` | `images/cart-1.webp` | Avone theme settings: cart icon style and cart count colors | 1394x616 |
| `IMG_044` | `images/cart-2.webp` | Avone cart drawer settings with notes, coupon and gift wrap | 1428x1025 |
| `IMG_045` | `images/cart-3.webp` | Avone cart drawer with free shipping message and product recommendations | 1403x863 |
| `IMG_046` | `images/section-1.webp` | Avone theme editor: add a banner section | 917x568 |
| `IMG_047` | `images/section-2.webp` | Avone theme editor: collections and contact sections | 648x554 |
| `IMG_048` | `images/section-6.webp` | Avone theme editor: image and layout sections | 648x554 |
| `IMG_049` | `images/section-4.webp` | Avone theme editor: storytelling sections | 648x554 |
| `IMG_050` | `images/section-5.webp` | Avone theme editor: text and testimonials sections | 648x554 |
| `IMG_051` | `images/section-6.webp` | Avone theme editor: image and layout sections | 648x554 |
| `IMG_052` | `images/blocks.webp` | Avone theme editor: blocks available inside a section | 1069x572 |
| `IMG_053` | `images/p-rows-1.jpg` | Avone products rows section | 740x678 |
| `IMG_054` | `images/p-rows-2.jpg` | Avone products rows section settings and design options | 895x812 |
| `IMG_055` | `images/p-slider-1.jpg` | Avone products carousel section | 805x328 |
| `IMG_056` | `images/products-col.jpg` | Avone products listing section | 934x488 |
| `IMG_057` | `images/tab-slider-1.webp` | Avone products tabs section | 1000x559 |
| `IMG_058` | `images/products-banner.webp` | Avone products with banner section | 1156x789 |
| `IMG_059` | `images/shop-the-look.webp` | Avone shop the look section | 1200x699 |
| `IMG_060` | `images/instagram-shop.jpg` | Avone Instagram shop section | 1200x681 |
| `IMG_061` | `images/lb-shop-1.jpg` | Avone lookbook shop section | 1100x802 |
| `IMG_062` | `images/videos.webp` | Avone shoppable videos section | 1200x407 |
| `IMG_063` | `images/collection-list-1.webp` | Avone collections gradient overlay section | 1013x267 |
| `IMG_064` | `images/collection-list-2.webp` | Avone collections text below section | 885x232 |
| `IMG_065` | `images/collection-list-5.webp` | Avone collections text below section, second style | 1000x306 |
| `IMG_066` | `images/collection-list-4.webp` | Avone collections text on hover section | 1000x189 |
| `IMG_067` | `images/collection-list-3.webp` | Avone collections text overlay section | 1000x318 |
| `IMG_068` | `images/countdown.jpg` | Avone countdown section | 1188x89 |
| `IMG_069` | `images/offer-bar.jpg` | Avone offer bar text carousel section | 1231x53 |
| `IMG_070` | `images/offer-bar-columns.jpg` | Avone offer bar columns section | 1200x82 |
| `IMG_071` | `images/scrolling-text-1.webp` | Avone scrolling content section | 1541x543 |
| `IMG_072` | `images/scrolling-text-2.webp` | Avone scrolling content section, second style | 1538x357 |
| `IMG_073` | `images/testimonial-1.jpg` | Avone testimonials section, design 1 | 917x335 |
| `IMG_074` | `images/testimonial-2.jpg` | Avone testimonials section, design 2 | 900x384 |
| `IMG_075` | `images/testimonial-3.jpg` | Avone testimonials section, design 3 | 1279x384 |
| `IMG_076` | `images/testimonial-4.jpg` | Avone testimonials section, design 4 | 1000x459 |
| `IMG_077` | `images/testimonial-5.jpg` | Avone testimonials section, design 5 | 1200x483 |
| `IMG_078` | `images/store-info.jpg` | Avone text with icons section | 1191x99 |
| `IMG_079` | `images/slideshow-1.jpg` | Avone slideshow section | 1200x487 |
| `IMG_080` | `images/slideshow-split-1.webp` | Avone slideshow split section | 1200x418 |
| `IMG_081` | `images/slideshow-split-2.webp` | Avone slideshow split section, second style | 1200x418 |
| `IMG_082` | `images/logo-list.jpg` | Avone brands list section | 862x122 |
| `IMG_083` | `images/image-carousel.webp` | Avone image carousel section | 1222x362 |
| `IMG_084` | `images/before-after.webp` | Avone image comparison before and after section | 1200x639 |
| `IMG_085` | `images/image-gallery.webp` | Avone image gallery section | 786x790 |
| `IMG_086` | `images/instagram-gallery.webp` | Avone image masonry section | 1200x728 |
| `IMG_087` | `images/blog-list.jpg` | Avone blog posts section | 1200x596 |
| `IMG_088` | `images/faqs-1.webp` | Avone FAQs section | 875x644 |
| `IMG_089` | `images/faqs-2.webp` | Avone FAQs section, second style | 1230x600 |
| `IMG_090` | `images/featured-banner.webp` | Premium Shopify Theme -Featured banner | 1170x602 |
| `IMG_091` | `images/img-text.jpg` | Avone image with text section | 926x466 |
| `IMG_092` | `images/image-layer.webp` | Avone layered images with text section | 1215x652 |
| `IMG_093` | `images/multicolumn.webp` | Avone multicolumn section | 1200x614 |
| `IMG_094` | `images/image-scroll.webp` | Avone scrolling image section | 856x892 |
| `IMG_095` | `images/video.webp` | Avone video popup section | 1200x507 |
| `IMG_096` | `images/video-preview.jpg` | Avone video in background section | 1200x854 |
| `IMG_097` | `images/grid-banners-1.jpg` | Avone grid banners section | 870x321 |
| `IMG_098` | `images/hero.webp` | Avone hero banner section | 1000x438 |
| `IMG_099` | `images/cb-1.jpg` | Avone masonry collection banners section | 755x422 |
| `IMG_100` | `images/custom-content.webp` | Avone custom content section | 1200x508 |
| `IMG_101` | `images/c-m-block.jpg` | Avone custom content masonry section | 968x611 |
| `IMG_102` | `images/contact-form.webp` | Avone contact form section | 730x534 |
| `IMG_103` | `images/map.jpg` | Avone map section | 908x403 |
| `IMG_104` | `images/newsletter.jpg` | Avone newsletter section | 672x199 |
| `IMG_105` | `images/newsletter.webp` | Avone newsletter section, second style | 1000x78 |
| `IMG_106` | `images/store-locator.webp` | Avone store locator section | 1000x554 |
| `IMG_107` | `images/theme-settings.webp` | Avone theme settings panel list | 329x870 |
| `IMG_108` | `images/layout.webp` | Avone theme settings: layout and section heading options | 696x885 |
| `IMG_109` | `images/general.webp` | Avone theme settings: general options with free shipping message and scroll to top | 1428x889 |
| `IMG_110` | `images/search.webp` | Avone search page with popular searches and popular products | 770x529 |
| `IMG_111` | `images/grid-1.webp` | Avone products grid settings: grid style and image options | 616x804 |
| `IMG_112` | `images/grid-2.webp` | Avone products grid settings: color swatch, title and price | 1193x819 |
| `IMG_113` | `images/grid-3.webp` | Avone products grid settings: countdown, badges and sale labels | 909x809 |
| `IMG_114` | `images/product-2.webp` | Avone product page color swatches | 1259x682 |
| `IMG_115` | `images/size-chart.webp` | Avone theme settings: size chart link on the product page | 1383x797 |
| `IMG_116` | `images/currrency-settings.webp` | Avone theme settings: currency and language switcher | 1463x842 |
| `IMG_117` | `images/social-media.jpg` | Avone theme settings: social sharing image and social accounts | 526x688 |
| `IMG_118` | `images/social-account.jpg` | Avone theme settings: social media account links | 245x686 |
| `IMG_119` | `images/checkout.jpg` | Shopify checkout settings: banner, logo, colors and typography | 1000x445 |
| `IMG_120` | `images/collection-banner-1.webp` | Avone collection banner compact style | 1200x685 |
| `IMG_121` | `images/collection-banner-3.webp` | Avone collection banner with sub collection carousel | 1231x427 |
| `IMG_122` | `images/collection-banner-2.webp` | Avone theme editor: add blocks to the collection banner | 599x641 |
| `IMG_123` | `images/collection-banner-4.webp` | Avone collection banner height and background settings | 697x883 |
| `IMG_124` | `images/collection-banner-5.webp` | Avone collection banner image style | 1200x685 |
| `IMG_125` | `images/breadcrumb.webp` | Avone collection page breadcrumb block | 1200x643 |
| `IMG_126` | `images/breadcrumb.webp` | Avone collection page breadcrumb block | 1200x643 |
| `IMG_127` | `images/collection-page-1.webp` | Avone collection page settings: description, product toolbar and products per row | 1544x863 |
| `IMG_128` | `images/collection-page-2.webp` | Avone collection page sidebar blocks | 945x516 |
| `IMG_129` | `images/collection-page-4.webp` | Shopify Search & Discovery app: add a product filter | 1215x877 |
| `IMG_130` | `images/collection-page-3.webp` | Avone dynamic filters in the collection page sidebar | 1649x822 |
| `IMG_131` | `images/color-step.jpg` | Avone theme editor: add a Filter by colors block | 257x290 |
| `IMG_132` | `images/color.jpg` | Avone color filter tags and custom colors settings | 828x756 |
| `IMG_133` | `images/color-tags.jpg` | Shopify product tags used for the Avone color filter | 276x252 |
| `IMG_134` | `images/product-filter.jpg` | Avone color filter: sidebar tags, product tags and result | 1032x705 |
| `IMG_135` | `images/size.jpg` | Avone filter by title and filter tags for size | 258x303 |
| `IMG_136` | `images/tags.jpg` | Shopify product tags for size, color and price filters | 281x230 |
| `IMG_137` | `images/size-filter.jpg` | Avone size filter: sidebar tags, product tags and result | 1200x834 |
| `IMG_138` | `images/product-page-1.webp` | Avone product page settings: gallery, navigation and sticky cart | 1274x832 |
| `IMG_139` | `images/product-1.webp` | Avone theme editor: blocks available on the product page | 1248x937 |
| `IMG_140` | `images/product-page-2.webp` | Avone theme settings: product swatches and variant picker | 1464x790 |
| `IMG_141` | `images/product-page-3.webp` | Avone product variant picker styles | 1350x733 |
| `IMG_142` | `images/add-variant-1.jpg` | Shopify admin: add size and color product variants | 628x931 |
| `IMG_143` | `images/image-swatch.jpg` | Avone custom colors: add an image swatch for each variant | 637x726 |
| `IMG_144` | `images/pre-order.jpg` | Shopify payment authorization: manually capture payment for pre-orders | 1065x285 |
| `IMG_145` | `images/product-tab.webp` | Avone product description tabs settings | 1604x868 |
| `IMG_146` | `images/product-related.jpg` | Avone related products section settings | 286x713 |
| `IMG_147` | `images/recommanded-product.jpg` | Avone recommended products section settings | 291x700 |
| `IMG_148` | `images/recently-viewed.jpg` | Avone recently viewed products section settings | 289x698 |
| `IMG_149` | `images/pages.jpg` | Shopify admin: add a page and select a page template | 841x465 |
| `IMG_150` | `images/contact-1.jpg` | Shopify admin: create a Contact Us page with the page.contact template | 841x465 |
| `IMG_151` | `images/contact-2.jpg` | Avone theme editor: select the contact page template | 771x433 |
| `IMG_152` | `images/exit-pop-1.webp` | Avone exit popup with handpicked products | 869x500 |
| `IMG_153` | `images/exit-pop-2.webp` | Avone exit popup with discount code and recommended products | 862x598 |
| `IMG_154` | `images/newsletter-preview.jpg` | Avone newsletter popup designs | 967x395 |
| `IMG_155` | `images/product-notification.jpg` | Avone product notification popup settings | 601x662 |
| `IMG_156` | `images/quickview.webp` | Avone quickview popup and its settings | 1200x666 |
| `IMG_157` | `images/mobile-toolbar.webp` | Avone mobile toolbar with home, menu, search, account and cart | 342x799 |

## 6. 受保护的 `<a href>` 链接清单（共 178 个，`href` 与原文一致）

| ID | `href` | 链接文本 |
|---|---|---|
| `LINK_000` | `./` | Avone 6.0 Shopify Theme Documentation |
| `LINK_001` | `https://www.adornthemes.com/product/avone-shopify-theme/#theme-demo` | View Demos |
| `LINK_002` | `https://www.youtube.com/watch?v=FUz4B4eYa90&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=2&t=0s` | Videos |
| `LINK_003` | `https://www.adornthemes.com/product/avone-shopify-theme/` | Buy Now |
| `LINK_004` | `index-5.x.html` | 👉Click here to view documentation for Version 5.x and earlier versions. |
| `LINK_005` | `https://www.adornthemes.com/support/` | support ticket |
| `LINK_006` | `https://www.adornthemes.com/product/avone-shopify-theme/?add-to-cart=107793` |  |
| `LINK_007` | `https://www.youtube.com/watch?v=FUz4B4eYa90&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=17&t=0s` | Theme Preview |
| `LINK_008` | `https://www.adornthemes.com/support/` | support ticket |
| `LINK_009` | `https://shopify.pxf.io/DVdV3o` |  |
| `LINK_010` | `https://help.shopify.com/` | Shopify Manual |
| `LINK_011` | `mailto:info@adornthemes.com` | info@adornthemes.com |
| `LINK_012` | `mailto:info@adornthemes.com` | info@adornthemes.com |
| `LINK_013` | `https://themeforest.net/downloads` | https://themeforest.net/downloads |
| `LINK_014` | `https://shopify.com/admin/themes` | Click here |
| `LINK_015` | `https://www.adornthemes.com/product/avone-shopify-theme/#theme-demo` | Click here |
| `LINK_016` | `https://apps.shopify.com/search-and-discovery?search_id=aec9a9bf-e8b7-4342-83ed-2feb409eb0ad&surface_detail=+Shopify+Search+%26+Discovery+&surface_inter_position=1&surface_intra_position=4&surface_type=search` | click here to get this app |
| `LINK_017` | `https://loox.io/app/AdornLoox` | Loox Product Review app - Get an extended 30-day free trial |
| `LINK_018` | `https://loox.io/app/AdornLoox` | click here to get this app |
| `LINK_019` | `https://your.omnisend.com/nXgkQM` | Omnisend : Top email & SMS marketing – Get 10% Off |
| `LINK_020` | `https://your.omnisend.com/nXgkQM` | click here to get this app |
| `LINK_021` | `https://vitals.app/shopify/12345289` | Vitals: Reviews, Bundles, AI - Get 40 days Free trial |
| `LINK_022` | `https://vitals.app/shopify/12345289` | click here to get this app |
| `LINK_023` | `https://subscription-admin.appstle.com/affiliates?fpr=adorn` | Appstle Subscriptions App - Free to install. Free trial available. |
| `LINK_024` | `https://subscription-admin.appstle.com/affiliates?fpr=adorn` | click here to get this app and discount |
| `LINK_025` | `https://parcelpanel.com/?ref=5e39Ispm` | Parcel Panel Order Tracking - Free plan & trial available. |
| `LINK_026` | `https://parcelpanel.com/?ref=5e39Ispm` | click here to get this app |
| `LINK_027` | `https://pagefly.io/?ref=gGyCj2T6&target=app-listing` | PageFly Landing Page Builder - Free to install |
| `LINK_028` | `https://pagefly.io/?ref=gGyCj2T6&target=app-listing` | click here to get this app |
| `LINK_029` | `https://partners.secomapp.com/apps/affiliate/adorntm` | UpPromote Affiliate & Referral  - 14-day free trial |
| `LINK_030` | `https://partners.secomapp.com/apps/affiliate/adorntm` | click here to get this app |
| `LINK_031` | `https://www.youtube.com/watch?v=I99LcNsCsag&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=5` | Watch Video |
| `LINK_032` | `https://shopify.com/admin/settings/checkout` | From your store Admin  → Click Settings → LocateCustomer accounts |
| `LINK_033` | `https://shopify.com/admin/settings/shipping` | From your store Admin → Click Settings → LocateShipping and delivery |
| `LINK_034` | `https://help.shopify.com/en/manual/shipping/rates-and-methods` | article by shopify |
| `LINK_035` | `https://shopify.com/admin/settings/general` | From your store Admin → Click Settings → Locate General →Store defaults |
| `LINK_036` | `https://www.youtube.com/watch?v=H2ccQZs0h90&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=2` | Watch Video |
| `LINK_037` | `https://help.shopify.com/en/manual/products/collections` | How to create a collection? |
| `LINK_038` | `https://help.shopify.com/en/manual/products/add-update-products#add-a-new-product` | How to create a product? |
| `LINK_039` | `https://help.shopify.com/en/manual/online-store/menus-and-links/editing-menus#add-menu-item` | How to create a new menu |
| `LINK_040` | `https://help.shopify.com/en/manual/online-store/menus-and-links/drop-down-menus` | How to create a dropdown menu |
| `LINK_041` | `https://shopify.com/admin/admin/menus` | From your store admin → ClickContent→Menus→ |
| `LINK_042` | `https://help.shopify.com/en/manual/sell-online/online-store/menus-and-links/drop-down-menus` | Click here |
| `LINK_043` | `https://shopify.com/admin/admin/menus` | From your store admin → ClickContent→Menus→ ClickAdd menu |
| `LINK_044` | `https://shopify.com/admin/admin/menus` | From your store admin → ClickContent→Menus→ ClickAdd menu |
| `LINK_045` | `https://help.shopify.com/en/manual/sell-online/online-store/menus-and-links#adding-a-new-menu` | How to create Menu? |
| `LINK_046` | `https://shopify.com/admin/admin/menus` | From your store admin → ClickContent→Menus→ ClickAdd menu |
| `LINK_047` | `https://shopify.com/admin/admin/menus` | From your store admin → Click Content → Menus → Click Add menu |
| `LINK_048` | `https://shopify.com/admin/admin/menus` | From your store admin → Click Content → Menus → Click Add menu |
| `LINK_049` | `https://www.youtube.com/watch?v=H1MTOgw51oM&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=10` | Header Configuration |
| `LINK_050` | `https://avon-demo.myshopify.com/pages/header-styles` | header sections |
| `LINK_051` | `https://www.youtube.com/watch?v=MQqor5MPXlw&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=11` | Footer Configuration |
| `LINK_052` | `https://avon-demo.myshopify.com/pages/flexible-footer-styles` | View all footer styles→ |
| `LINK_053` | `#featured_product` | Featured product |
| `LINK_054` | `#products_carousel` | Products carousel |
| `LINK_055` | `#products_listing` | Products listing |
| `LINK_056` | `#products_tabs` | Products tabs |
| `LINK_057` | `#products_banner` | Products with banner |
| `LINK_058` | `#shop_the_look` | Shop the look |
| `LINK_059` | `#instagram_shop` | Instagram shop |
| `LINK_060` | `#lookbook_shop` | Lookbook shop |
| `LINK_061` | `#shoppable_videos` | Shoppable videos |
| `LINK_062` | `#collections_gradient` | Gradient overlay |
| `LINK_063` | `#collections_text_below` | Text below |
| `LINK_064` | `#collections_text_on_hover` | Text on hover |
| `LINK_065` | `#collections_text_overlay` | Text overlay |
| `LINK_066` | `#countdown` | Countdown timer |
| `LINK_067` | `#offer_bar` | Offer bar |
| `LINK_068` | `#offer_bar_columns` | Offer bar : columns |
| `LINK_069` | `#richtext` | Rich text |
| `LINK_070` | `#scrolling_text` | Scrolling content |
| `LINK_071` | `#testimonial` | Testimonial |
| `LINK_072` | `#text_with_icons` | Text with icons |
| `LINK_073` | `#slideshow` | Slideshow |
| `LINK_074` | `#slideshow_split` | Slideshow split |
| `LINK_075` | `#logo_list` | Brands list |
| `LINK_076` | `#image_carousel` | Image carousel |
| `LINK_077` | `#before_after` | Image comparison |
| `LINK_078` | `#image_gallery` | Image gallery |
| `LINK_079` | `#image_masonry` | Instagram |
| `LINK_080` | `#blog_list` | Blog post |
| `LINK_081` | `#faqs` | Faqs |
| `LINK_082` | `#featured_banner` | Featured banner |
| `LINK_083` | `#banner_with_text` | Image with text |
| `LINK_084` | `#layered_images_with_text` | Layered images with text |
| `LINK_085` | `#multicolumn` | Multicolumn |
| `LINK_086` | `#scrolling_image` | Scrolling images |
| `LINK_087` | `#video` | Video |
| `LINK_088` | `#video_in_background` | Video in background |
| `LINK_089` | `#grid_banners` | Grid Banners |
| `LINK_090` | `#hero_banner` | Hero Banner |
| `LINK_091` | `#masonry_banners` | Masonry Banners |
| `LINK_092` | `#custom_content` | Custom content |
| `LINK_093` | `#custom_content_masonry` | Custom content masonry |
| `LINK_094` | `#contact_form` | Contact form |
| `LINK_095` | `#map` | Map |
| `LINK_096` | `#news` | Newsletter signup |
| `LINK_097` | `#store_locator` | Store locator |
| `LINK_098` | `#` | Icon |
| `LINK_099` | `#` | Heading |
| `LINK_100` | `#` | Text |
| `LINK_101` | `#` | Button |
| `LINK_102` | `#` | Button group |
| `LINK_103` | `#` | Image |
| `LINK_104` | `#` | Image banner |
| `LINK_105` | `#` | Video |
| `LINK_106` | `#` | Social media |
| `LINK_107` | `#` | Countdown |
| `LINK_108` | `#` | Collection |
| `LINK_109` | `#` | Product |
| `LINK_110` | `#` | Accordion |
| `LINK_111` | `#` | Email signup |
| `LINK_112` | `#` | Popup links |
| `LINK_113` | `#` | Custom code |
| `LINK_114` | `#` | Group |
| `LINK_115` | `#` | Divider |
| `LINK_116` | `https://www.adornthemes.com/different-collection-banner-style/` | Click here to view more grid style |
| `LINK_117` | `https://www.adornthemes.com/different-grid-style/` | Click here to view all grid style. |
| `LINK_118` | `#blocks` | types of blocks |
| `LINK_119` | `https://www.adornthemes.com/different-collection-banner-style/` | Click here to view more styles |
| `LINK_120` | `https://www.youtube.com/watch?v=evJ_bwItsiQ&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=13` | Setup Collection Page |
| `LINK_121` | `#collection_banner` | Collection Banner– Display a promotional banner, text or featured image at th... |
| `LINK_122` | `#breadcrumb` | Breadcrumbs– Help users easily navigate and understand their current page loc... |
| `LINK_123` | `https://www.adornthemes.com/knowledge-base/sub-collections/` | Sub Collections– Showcase related or child collections for better product dis... |
| `LINK_124` | `#collection_main` | Collection page (Main) |
| `LINK_125` | `#compact` | Compact Style |
| `LINK_126` | `#image-banner` | Image Banner Style |
| `LINK_127` | `https://www.adornthemes.com/knowledge-base/collection-banner/` | custom collection metafield |
| `LINK_128` | `#filters_dynamic` | Product filters |
| `LINK_129` | `https://apps.shopify.com/search-and-discovery` | Search & Discovery |
| `LINK_130` | `#` | Left Sidebar |
| `LINK_131` | `#` | Right Sidebar |
| `LINK_132` | `#` | Horizontal |
| `LINK_133` | `#` | Left Drawer |
| `LINK_134` | `https://www.youtube.com/watch?v=O1q8m3sik2U&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=12` | Watch Video |
| `LINK_135` | `https://www.adornthemes.com/knowledge-base/upsell-bundled-products/` | Upsell bundle products: Promote complementary or bundled items |
| `LINK_136` | `#product_tabs` | Description tabs: Organize product details into tabs (e.g., Description, Revi... |
| `LINK_137` | `#product_related` | Related Products: Show products from the same collection or category |
| `LINK_138` | `#product_recommanded` | Recommended Products: Display personalized product suggestions |
| `LINK_139` | `#product_recently_viewd` | Recently Viewed: Help customers revisit previously viewed items |
| `LINK_140` | `https://www.adornthemes.com/knowledge-base/add-product-colors-using-category-metafields/` | Show color swatches |
| `LINK_141` | `https://www.adornthemes.com/knowledge-base/how-to-display-color-variant-media-gallery/` | Show variant image gallery |
| `LINK_142` | `https://www.adornthemes.com/knowledge-base/how-to-add-different-size-chart-for-each-product/` | Show size chart |
| `LINK_143` | `https://www.adornthemes.com/knowledge-base/how-to-add-product-countdown-shopify/` | Show countdown |
| `LINK_144` | `#product_preorder` | Product Preorder |
| `LINK_145` | `#product_variant` | Product Swatches |
| `LINK_146` | `https://www.youtube.com/watch?v=x16WRIvNEpo&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=14` | Watch Video |
| `LINK_147` | `https://help.shopify.com/manual/products/variants` | Shopify Variants |
| `LINK_148` | `https://www.adornthemes.com/knowledge-base/how-to-add-different-size-chart-for-each-product/` | how to add size chart for products? |
| `LINK_149` | `https://www.adornthemes.com/knowledge-base/how-to-display-product-specification-tab-on-product-page/` | product-specific |
| `LINK_150` | `https://help.shopify.com/en/manual/online-store/themes/theme-structure/pages#add-new-page` | Learn how to create a pages? |
| `LINK_151` | `https://www.youtube.com/watch?v=WLw8cNBR5Aw&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=5&t=38s` | Watch Video |
| `LINK_152` | `https://www.shopify.com/admin/pages/new` | Click Online Store→ Pages→ ClickAdd page: |
| `LINK_153` | `https://shopify.dev/tutorials/customize-theme-add-fields-to-your-contact-form` | Adding fields to the Liquid Contact Form |
| `LINK_154` | `https://www.youtube.com/watch?v=cMQsmWXSj-0&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=5` | Watch Video |
| `LINK_155` | `https://www.shopify.com/admin/pages/new` | Click Online Store→ Pages→ ClickAdd page: |
| `LINK_156` | `https://www.youtube.com/watch?v=GOTY5Zdtel0&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=6` | Watch Video |
| `LINK_157` | `https://www.shopify.com/admin/pages/new` | Click Online Store→ Pages→ ClickAdd page: |
| `LINK_158` | `https://www.youtube.com/watch?v=oUCjGF02rqQ&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=7` | Watch Video |
| `LINK_159` | `https://www.shopify.com/admin/pages/new` | Click Online Store→ Pages→ ClickAdd page: |
| `LINK_160` | `https://www.youtube.com/watch?v=aR1Rl6stpMI&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=9` | Watch Video |
| `LINK_161` | `https://www.shopify.com/admin/pages/new` | Click Online Store→ Pages→ ClickAdd page: |
| `LINK_162` | `https://www.youtube.com/watch?v=t3Ufscfgvog&list=PLMxCmXo1JExPJbRCHM1y8sjX74prwO2n-&index=8` | Watch Video |
| `LINK_163` | `https://help.shopify.com/en/manual/online-store/blogs/writing-blogs` | How to create a blog and write an article ? |
| `LINK_164` | `#exit_popup` | Exit Popup |
| `LINK_165` | `#newsletter_popup` | Newsletter Popup |
| `LINK_166` | `#product_notification` | Product Notification Popup |
| `LINK_167` | `#quickview_popup` | Quick view Popup |
| `LINK_168` | `#mobile_toolbar` | Mobile Toolbar |
| `LINK_169` | `https://jquery.com/` | jQuery Library |
| `LINK_170` | `https://kenwheeler.github.io/slick/` | Slick Carousel |
| `LINK_171` | `https://masonry.desandro.com/` | Masonry |
| `LINK_172` | `https://Pixabay.com/` | Pixabay |
| `LINK_173` | `https://www.freepik.com/` | freepik |
| `LINK_174` | `https://www.123rf.com/` | 123RF |
| `LINK_175` | `https://www.adornthemes.com/support/` | www.adornthemes.com/support |
| `LINK_176` | `https://www.adornthemes.com/knowledge-base/whats-included-with-my-theme-support/` | item support |
| `LINK_177` | `https://www.adornthemes.com/knowledge-base/` | theme knowledgebase |
