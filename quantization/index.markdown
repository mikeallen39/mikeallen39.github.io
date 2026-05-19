---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
title: 技术博客
---

# 欢迎来到郑旭哲的技术博客

这里记录我在视频生成、推理加速、模型量化、稀疏注意力与多模态大模型等方向上的学习、思考与实践。以下是当前文章列表：

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date_to_string }}
    </li>
  {% endfor %}
</ul>

---

### 关于我
我是郑旭哲，厦门大学 MAC 实验室 2025 级硕士生。

邮箱：[zhengxuzhe2002@163.com](mailto:zhengxuzhe2002@163.com)

Google Scholar：[https://scholar.google.com.hk/citations?hl=zh-CN&user=PSDSCpwAAAAJ](https://scholar.google.com.hk/citations?hl=zh-CN&user=PSDSCpwAAAAJ)
