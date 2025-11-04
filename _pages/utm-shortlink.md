---
layout: archive
title: "UTM短链接生成器"
permalink: /utm-shortlink/
author_profile: true
---

<style>
.shortlink-tool {
  max-width: 800px;
  margin: 0 auto;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  font-weight: bold;
  margin-bottom: 5px;
  color: #333;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.form-group textarea {
  min-height: 80px;
  resize: vertical;
}

.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  margin-right: 10px;
  margin-bottom: 10px;
}

.btn-primary {
  background-color: #0066cc;
  color: white;
}

.btn-primary:hover {
  background-color: #0052a3;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #5a6268;
}

.btn-success {
  background-color: #28a745;
  color: white;
}

.result-box {
  margin-top: 20px;
  padding: 15px;
  background-color: #f8f9fa;
  border: 1px solid #dee2e6;
  border-radius: 4px;
  display: none;
}

.result-box.show {
  display: block;
}

.result-url {
  font-family: monospace;
  font-size: 16px;
  word-break: break-all;
  margin: 10px 0;
  padding: 10px;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.shortlink-list {
  margin-top: 30px;
}

.shortlink-item {
  padding: 15px;
  margin-bottom: 10px;
  background-color: #f8f9fa;
  border: 1px solid #dee2e6;
  border-radius: 4px;
}

.shortlink-item-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.shortlink-code {
  font-family: monospace;
  font-size: 16px;
  font-weight: bold;
  color: #0066cc;
}

.shortlink-target {
  font-size: 14px;
  color: #666;
  word-break: break-all;
}

.alert {
  padding: 12px 20px;
  margin-bottom: 20px;
  border: 1px solid transparent;
  border-radius: 4px;
}

.alert-info {
  color: #004085;
  background-color: #cce5ff;
  border-color: #b8daff;
}

.alert-success {
  color: #155724;
  background-color: #d4edda;
  border-color: #c3e6cb;
}

.btn-sm {
  padding: 5px 10px;
  font-size: 12px;
}

.btn-danger {
  background-color: #dc3545;
  color: white;
}

.btn-danger:hover {
  background-color: #c82333;
}
</style>

<div class="shortlink-tool">
  <div class="alert alert-info">
    <strong>说明：</strong>此工具可以将带UTM参数的长链接转换为你自己域名的短链接。重定向时会自动保留所有UTM参数。
  </div>

  <div class="form-group">
    <label for="longUrl">原始长链接（包含UTM参数）</label>
    <textarea id="longUrl" placeholder="例如：https://example.com/page?utm_source=twitter&utm_medium=social&utm_campaign=spring_sale"></textarea>
  </div>

  <div class="form-group">
    <label for="shortCode">短链接代码（可选，留空自动生成）</label>
    <input type="text" id="shortCode" placeholder="例如：spring-sale（仅支持字母、数字、连字符）">
    <small style="color: #666;">只能包含小写字母、数字和连字符，不要包含空格或特殊字符</small>
  </div>

  <div class="form-group">
    <label for="description">描述（可选）</label>
    <input type="text" id="description" placeholder="例如：春季促销活动链接">
  </div>

  <button class="btn btn-primary" onclick="generateShortLink()">生成短链接</button>
  <button class="btn btn-secondary" onclick="clearForm()">清空</button>

  <div id="resultBox" class="result-box">
    <h3>生成成功！</h3>
    <div class="result-url" id="resultUrl"></div>
    <button class="btn btn-success" onclick="copyToClipboard()">复制短链接</button>
    <div id="fileInstructions" style="margin-top: 15px; padding: 15px; background-color: #fff3cd; border: 1px solid #ffc107; border-radius: 4px;">
      <strong>下一步：</strong>
      <p id="fileInstruction"></p>
    </div>
  </div>

  <div class="shortlink-list">
    <h2>已生成的短链接</h2>
    <div id="linksList"></div>
  </div>
</div>

<script>
// 从localStorage获取已保存的短链接
function getShortLinks() {
  const links = localStorage.getItem('utmShortLinks');
  return links ? JSON.parse(links) : [];
}

// 保存短链接到localStorage
function saveShortLinks(links) {
  localStorage.setItem('utmShortLinks', JSON.stringify(links));
}

// 生成随机短代码
function generateRandomCode() {
  const chars = 'abcdefghijklmnopqrstuvwxyz0123456789';
  let code = '';
  for (let i = 0; i < 6; i++) {
    code += chars.charAt(Math.floor(Math.random() * chars.length));
  }
  return code;
}

// 验证URL
function isValidUrl(string) {
  try {
    new URL(string);
    return true;
  } catch (_) {
    return false;
  }
}

// 验证短代码
function isValidShortCode(code) {
  return /^[a-z0-9-]+$/.test(code);
}

// 生成短链接
function generateShortLink() {
  const longUrl = document.getElementById('longUrl').value.trim();
  let shortCode = document.getElementById('shortCode').value.trim().toLowerCase();
  const description = document.getElementById('description').value.trim();

  // 验证长链接
  if (!longUrl) {
    alert('请输入原始长链接');
    return;
  }

  if (!isValidUrl(longUrl)) {
    alert('请输入有效的URL');
    return;
  }

  // 生成或验证短代码
  if (!shortCode) {
    shortCode = generateRandomCode();
  } else if (!isValidShortCode(shortCode)) {
    alert('短链接代码只能包含小写字母、数字和连字符');
    return;
  }

  // 检查短代码是否已存在
  const existingLinks = getShortLinks();
  if (existingLinks.some(link => link.code === shortCode)) {
    alert('此短代码已被使用，请选择其他代码');
    return;
  }

  // 保存短链接
  const newLink = {
    code: shortCode,
    target: longUrl,
    description: description,
    created: new Date().toISOString()
  };

  existingLinks.push(newLink);
  saveShortLinks(existingLinks);

  // 显示结果
  const shortUrl = `${window.location.origin}/s/${shortCode}`;
  document.getElementById('resultUrl').textContent = shortUrl;
  document.getElementById('fileInstruction').innerHTML = `
    请创建文件：<code>s/${shortCode}.html</code><br>
    可以使用下面的模板，或者点击"下载重定向页面"按钮自动生成文件。
  `;
  document.getElementById('resultBox').classList.add('show');

  // 刷新列表
  displayShortLinks();

  // 自动生成重定向文件内容并提供下载
  generateRedirectFile(shortCode, longUrl);
}

// 生成重定向文件
function generateRedirectFile(shortCode, targetUrl) {
  const content = `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>重定向中...</title>
  <script>
    (function() {
      // 目标URL
      var targetUrl = "${targetUrl}";

      // 获取当前页面的查询参数
      var currentParams = new URLSearchParams(window.location.search);

      // 解析目标URL
      var url = new URL(targetUrl);
      var targetParams = new URLSearchParams(url.search);

      // 合并参数（当前页面的参数优先，这样可以覆盖或添加新的UTM参数）
      currentParams.forEach(function(value, key) {
        targetParams.set(key, value);
      });

      // 构建最终URL
      url.search = targetParams.toString();
      var finalUrl = url.toString();

      // 立即重定向
      window.location.replace(finalUrl);
    })();
  </script>
</head>
<body>
  <p>正在重定向...</p>
  <noscript>
    <p>请启用JavaScript或<a href="${targetUrl}">点击这里</a>手动跳转</p>
  </noscript>
</body>
</html>`;

  // 创建下载链接
  const blob = new Blob([content], { type: 'text/html' });
  const url = window.URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `${shortCode}.html`;
  a.textContent = '下载重定向页面';
  a.className = 'btn btn-success';
  a.style.marginLeft = '10px';

  const resultBox = document.getElementById('resultBox');
  const existingDownload = resultBox.querySelector('.download-link');
  if (existingDownload) {
    existingDownload.remove();
  }

  a.className += ' download-link';
  resultBox.querySelector('.btn-success').insertAdjacentElement('afterend', a);
}

// 复制到剪贴板
function copyToClipboard() {
  const resultUrl = document.getElementById('resultUrl').textContent;
  navigator.clipboard.writeText(resultUrl).then(() => {
    alert('短链接已复制到剪贴板！');
  }).catch(() => {
    // 降级方案
    const textArea = document.createElement('textarea');
    textArea.value = resultUrl;
    document.body.appendChild(textArea);
    textArea.select();
    document.execCommand('copy');
    document.body.removeChild(textArea);
    alert('短链接已复制到剪贴板！');
  });
}

// 清空表单
function clearForm() {
  document.getElementById('longUrl').value = '';
  document.getElementById('shortCode').value = '';
  document.getElementById('description').value = '';
  document.getElementById('resultBox').classList.remove('show');
}

// 显示短链接列表
function displayShortLinks() {
  const links = getShortLinks();
  const listContainer = document.getElementById('linksList');

  if (links.length === 0) {
    listContainer.innerHTML = '<p style="color: #666;">暂无短链接</p>';
    return;
  }

  listContainer.innerHTML = links.map((link, index) => `
    <div class="shortlink-item">
      <div class="shortlink-item-header">
        <span class="shortlink-code">/s/${link.code}</span>
        <div>
          <button class="btn btn-sm btn-success" onclick="copyShortLink('${link.code}')">复制</button>
          <button class="btn btn-sm btn-secondary" onclick="downloadRedirectFile('${link.code}', '${encodeURIComponent(link.target)}')">下载文件</button>
          <button class="btn btn-sm btn-danger" onclick="deleteShortLink(${index})">删除</button>
        </div>
      </div>
      ${link.description ? `<div style="margin-bottom: 5px;"><strong>${link.description}</strong></div>` : ''}
      <div class="shortlink-target">目标: ${link.target}</div>
      <div style="font-size: 12px; color: #999; margin-top: 5px;">创建时间: ${new Date(link.created).toLocaleString('zh-CN')}</div>
    </div>
  `).join('');
}

// 复制短链接
function copyShortLink(code) {
  const shortUrl = `${window.location.origin}/s/${code}`;
  navigator.clipboard.writeText(shortUrl).then(() => {
    alert('短链接已复制！');
  }).catch(() => {
    const textArea = document.createElement('textarea');
    textArea.value = shortUrl;
    document.body.appendChild(textArea);
    textArea.select();
    document.execCommand('copy');
    document.body.removeChild(textArea);
    alert('短链接已复制！');
  });
}

// 下载重定向文件
function downloadRedirectFile(shortCode, encodedTargetUrl) {
  const targetUrl = decodeURIComponent(encodedTargetUrl);
  const content = `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>重定向中...</title>
  <script>
    (function() {
      // 目标URL
      var targetUrl = "${targetUrl}";

      // 获取当前页面的查询参数
      var currentParams = new URLSearchParams(window.location.search);

      // 解析目标URL
      var url = new URL(targetUrl);
      var targetParams = new URLSearchParams(url.search);

      // 合并参数（当前页面的参数优先，这样可以覆盖或添加新的UTM参数）
      currentParams.forEach(function(value, key) {
        targetParams.set(key, value);
      });

      // 构建最终URL
      url.search = targetParams.toString();
      var finalUrl = url.toString();

      // 立即重定向
      window.location.replace(finalUrl);
    })();
  </script>
</head>
<body>
  <p>正在重定向...</p>
  <noscript>
    <p>请启用JavaScript或<a href="${targetUrl}">点击这里</a>手动跳转</p>
  </noscript>
</body>
</html>`;

  const blob = new Blob([content], { type: 'text/html' });
  const url = window.URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = `${shortCode}.html`;
  a.click();
  window.URL.revokeObjectURL(url);
}

// 删除短链接
function deleteShortLink(index) {
  if (confirm('确定要删除这个短链接吗？')) {
    const links = getShortLinks();
    links.splice(index, 1);
    saveShortLinks(links);
    displayShortLinks();
  }
}

// 页面加载时显示列表
document.addEventListener('DOMContentLoaded', function() {
  displayShortLinks();
});
</script>
