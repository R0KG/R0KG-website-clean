---
title: Projects - Roman Merkulov
display: Projects
description: Projects and open-source work across AI, Data Engineering, and the Web
wrapperClass: 'text-center'
art: dots
projects:
  AI:
    - name: 'trans_ansamble'
      link: 'https://github.com/R0KG/trans_ansamble'
      desc: 'Personal research code for transformer architectures in PyTorch'
      icon: 'i-carbon-cognitive'
    - name: 'vis_net'
      link: 'https://github.com/R0KG/vis_net'
      desc: 'Vision Transformer and related architectures implemented simply'
      icon: 'i-carbon-image-search'
    - name: 'LLM_vis'
      link: 'https://github.com/R0KG/LLM_vis'
      desc: 'Exploration and analysis of NLP language models'
      icon: 'i-carbon-text-link'

  Data Engineering:
    - name: 'DuckDB'
      link: 'https://github.com/R0KG/duckdb'
      desc: 'In-process OLAP database for fast analytics on local files'
      icon: 'i-carbon-database'
    - name: 'Polars'
      link: 'https://github.com/R0KG/polars'
      desc: 'Blazingly fast DataFrame library in Rust with Python bindings'
      icon: 'i-carbon-chart-scatter'
    - name: 'dsv'
      link: 'https://github.com/R0KG/dsv'
      desc: 'Fast CSV toolkit written in Rust for indexing, slicing, and analyzing CSVs'
      icon: 'i-carbon-data-vis-1'

  Websites & Online Tools:
    - name: 'Shiori'
      link: 'https://github.com/R0KG/shiori'
      desc: 'Self-hosted bookmark manager'
      icon: 'i-carbon-bookmark'
    - name: 'Umami Analytics'
      link: 'https://github.com/R0KG/umami'
      desc: 'Simple, fast, privacy-focused web analytics'
      icon: 'i-carbon-chart-bar'
    - name: 'Uptime Kuma'
      link: 'https://github.com/R0KG/uptime-kuma'
      desc: 'Self-hosted monitoring and status page'
      icon: 'i-carbon-timer'
    - name: 'Excalidraw'
      link: 'https://github.com/R0KG/excalidraw'
      desc: 'Virtual whiteboard for sketching hand-drawn diagrams'
      icon: 'i-carbon-pen'
---

<!-- @layout-full-width -->
<ListProjects :projects="frontmatter.projects" />
