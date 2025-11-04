# 短链接目录

此目录用于存放UTM短链接的重定向页面。

## 使用方法

1. 访问 [UTM短链接生成器](/utm-shortlink/) 创建短链接
2. 下载生成的HTML文件
3. 将文件放置在此目录下（文件名格式：`{shortcode}.html`）
4. 提交到GitHub，短链接即可生效

## 目录结构

```
s/
├── README.md          # 本说明文件
├── example.html       # 示例重定向页面（可删除）
└── {shortcode}.html   # 你的短链接重定向页面
```

## 短链接格式

- 短链接：`https://qingmaomaomao.github.io/s/{shortcode}`
- 重定向：自动跳转到目标URL并保留所有UTM参数

## 示例

如果创建了 `s/spring-sale.html`，则：
- 短链接：`https://qingmaomaomao.github.io/s/spring-sale`
- 访问 `https://qingmaomaomao.github.io/s/spring-sale?utm_source=twitter`
- 将重定向到目标URL，同时保留 `utm_source=twitter` 参数

## 注意事项

- 文件名只能包含小写字母、数字和连字符
- 确保目标URL是有效的完整URL
- UTM参数会自动合并和保留
- 如果短链接中添加了新的UTM参数，会覆盖原URL中的同名参数
