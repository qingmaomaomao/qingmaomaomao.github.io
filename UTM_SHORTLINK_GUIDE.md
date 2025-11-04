# UTM短链接转换工具使用指南

## 功能简介

这是一个基于Jekyll的UTM短链接生成和管理工具，可以将带有UTM参数的长链接转换为你自己域名的短链接，并在重定向时自动保留所有UTM参数。

## 主要特性

- ✅ 将长链接转换为短链接
- ✅ 自动保留和合并UTM参数
- ✅ 自定义短链接代码
- ✅ 本地存储管理已生成的短链接
- ✅ 一键下载重定向页面文件
- ✅ 支持添加描述标签
- ✅ 完全基于静态网站，无需服务器

## 访问工具

部署后访问：`https://qingmaomaomao.github.io/utm-shortlink/`

## 使用步骤

### 1. 生成短链接

1. 访问短链接生成器页面
2. 输入原始长链接（包含UTM参数）
   - 例如：`https://example.com/page?utm_source=twitter&utm_medium=social&utm_campaign=spring_sale`
3. （可选）输入自定义短代码
   - 例如：`spring-sale`
   - 留空将自动生成6位随机代码
   - 只能包含小写字母、数字和连字符
4. （可选）输入描述信息
5. 点击"生成短链接"按钮

### 2. 下载重定向文件

生成成功后，点击"下载重定向页面"按钮，会自动下载一个HTML文件（例如：`spring-sale.html`）

### 3. 部署短链接

1. 将下载的HTML文件放入项目的 `s/` 目录
2. 提交到GitHub仓库
3. 等待GitHub Pages部署完成（通常几分钟）

### 4. 使用短链接

短链接格式：`https://qingmaomaomao.github.io/s/{shortcode}`

例如：
- 原始链接：`https://example.com/product?utm_source=email&utm_medium=newsletter&utm_campaign=winter2024`
- 短链接：`https://qingmaomaomao.github.io/s/winter-promo`

### 5. UTM参数保留机制

当访问短链接时，系统会：
1. 读取短链接中的查询参数
2. 合并到目标URL的参数中
3. 如果有同名参数，短链接中的参数优先
4. 自动重定向到最终URL

**示例：**

假设创建了短链接：
- 短链接：`https://qingmaomaomao.github.io/s/promo`
- 目标URL：`https://shop.com/sale?utm_source=default&utm_campaign=spring`

访问不同的URL：

1. 访问：`https://qingmaomaomao.github.io/s/promo`
   - 重定向到：`https://shop.com/sale?utm_source=default&utm_campaign=spring`

2. 访问：`https://qingmaomaomao.github.io/s/promo?utm_source=twitter`
   - 重定向到：`https://shop.com/sale?utm_source=twitter&utm_campaign=spring`
   - 注意：`utm_source` 被覆盖为 `twitter`

3. 访问：`https://qingmaomaomao.github.io/s/promo?utm_medium=social&ref=homepage`
   - 重定向到：`https://shop.com/sale?utm_source=default&utm_campaign=spring&utm_medium=social&ref=homepage`
   - 注意：新增了 `utm_medium` 和 `ref` 参数

## 管理已生成的短链接

工具页面下方会显示所有已生成的短链接列表，每个短链接支持：

- **复制**：一键复制短链接到剪贴板
- **下载文件**：重新下载重定向HTML文件
- **删除**：从列表中删除（注意：已部署的文件需手动删除）

注意：短链接数据存储在浏览器的localStorage中，清除浏览器数据会丢失记录。

## 文件结构

```
qingmaomaomao.github.io/
├── _pages/
│   └── utm-shortlink.md        # 短链接生成器页面
├── s/                          # 短链接目录
│   ├── README.md              # 目录说明
│   ├── example.html           # 示例重定向页面
│   ├── spring-sale.html       # 你的短链接文件
│   └── {shortcode}.html       # 更多短链接文件
└── UTM_SHORTLINK_GUIDE.md     # 本使用指南
```

## 技术实现

### 重定向原理

每个短链接对应一个HTML文件，包含JavaScript代码：

1. 读取目标URL
2. 获取当前访问的查询参数
3. 解析并合并参数
4. 使用 `window.location.replace()` 进行重定向

### 参数合并逻辑

```javascript
// 获取当前页面的查询参数
var currentParams = new URLSearchParams(window.location.search);

// 解析目标URL
var url = new URL(targetUrl);
var targetParams = new URLSearchParams(url.search);

// 合并参数（当前页面的参数优先）
currentParams.forEach(function(value, key) {
  targetParams.set(key, value);
});

// 构建最终URL
url.search = targetParams.toString();
```

## 常见问题

### Q: 短链接数据会丢失吗？

A: 短链接记录存储在浏览器localStorage中，清除浏览器数据会丢失。但实际的重定向文件在GitHub仓库中，不会丢失。

### Q: 可以修改已生成的短链接吗？

A: 如果需要修改目标URL，需要：
1. 重新生成短链接（使用相同的短代码）
2. 下载新的重定向文件
3. 替换仓库中的旧文件

### Q: 短链接不工作怎么办？

A: 检查以下几点：
1. HTML文件是否正确上传到 `s/` 目录
2. GitHub Pages是否部署成功
3. 文件名是否与短代码匹配
4. 浏览器控制台是否有错误信息

### Q: 可以批量生成短链接吗？

A: 当前工具不支持批量生成，需要逐个创建。如需批量操作，可以手动编写脚本。

### Q: 短链接支持中文吗？

A: 短代码仅支持小写字母、数字和连字符，不支持中文。但目标URL和描述可以包含中文。

### Q: 如何删除已部署的短链接？

A: 在工具页面删除记录后，还需要：
1. 从仓库的 `s/` 目录删除对应的HTML文件
2. 提交并推送更改

## 最佳实践

1. **命名规范**：使用有意义的短代码，如 `spring-2024`、`product-launch` 等
2. **添加描述**：为每个短链接添加描述，便于日后管理
3. **备份记录**：定期导出localStorage数据或保存短链接列表截图
4. **测试验证**：创建后先测试短链接是否正常工作
5. **追踪分析**：在目标URL中使用完整的UTM参数，便于Google Analytics追踪

## 扩展功能建议

如需更高级的功能，可以考虑：

1. **统计功能**：使用Google Analytics事件追踪点击量
2. **二维码生成**：为短链接自动生成二维码
3. **批量管理**：开发批量创建和编辑工具
4. **数据导出**：导出短链接数据为CSV或JSON
5. **失效管理**：添加短链接过期时间设置

## 许可证

本工具是开源的，可以自由使用和修改。

## 技术支持

如有问题或建议，请在GitHub仓库中提Issue。
