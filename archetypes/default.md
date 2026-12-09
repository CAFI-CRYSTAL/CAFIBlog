---
date: '{{ .Date }}'
draft: true
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
authors:
  - name: YourName
    link: https://github.com

tags:
  - Some Tag
---
