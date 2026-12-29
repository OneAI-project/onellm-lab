# OneLLM Lab

[简体中文](https://oneai-project.github.io/onellm-lab/) · [繁體中文](https://oneai-project.github.io/onellm-lab/zh-hant/) · [English](https://oneai-project.github.io/onellm-lab/en/) · [日本語](https://oneai-project.github.io/onellm-lab/ja/) · [Español](https://oneai-project.github.io/onellm-lab/es/) · [한국어](https://oneai-project.github.io/onellm-lab/ko/)

[实用指南](https://oneai-project.github.io/onellm-lab/guides/)围绕手机离线使用、本地模型下载、设备实测、Ollama 和日常办公展开。页面可直接阅读。文件检查、清单比对和练习在浏览器中运行。

## 先看三个问题

- **两个 35B 有什么区别？** 对照 [OneLLM 的 MiniCPM-V 4.7 安卓包](https://oneai-project.github.io/onellm-lab/models/minicpm-v-4-7-35b-a3b/)和 [Qwen4 的 GGUF 主分片](https://oneai-project.github.io/onellm-lab/guides/qwen4-35b-a3b-gguf/)，核对总下载量、可选组件和适用的运行环境。
- **为什么几乎相同的生成速度，第一句话却要多等一秒？** 从 [42 条 iPhone 17 Pro 日志](https://oneai-project.github.io/onellm-lab/guides/gemma-4-iphone-benchmark/)检查冷启动、任务长度与首个 token。也可以到[实测数据](https://oneai-project.github.io/onellm-lab/benchmarks/)自行筛选和导出。
- **怎么判断 Office 给的表格能不能交付？** 下载[送货单](https://oneai-project.github.io/onellm-lab/office/pdf-to-excel/)，核对退货负数与重复编号。再试[同一订单、同一时间的两种状态](https://oneai-project.github.io/onellm-lab/office/remove-duplicates-excel/)或[会议里的更正和提议](https://oneai-project.github.io/onellm-lab/office/meeting-notes-to-action-items/)。

## Explore the site

The [model catalog](https://oneai-project.github.io/onellm-lab/en/models/) separates phone downloads, Office builds, upstream GGUF files and experimental configurations. Compare up to three entries or [check local Ollama tags](https://oneai-project.github.io/onellm-lab/en/ollama/#installed). The [Office exercises](https://oneai-project.github.io/onellm-lab/en/office/) include editable materials, practice prompts and review steps.

- [iPhone のオフライン動作を確かめる](https://oneai-project.github.io/onellm-lab/ja/guides/how-to-run-local-llm-on-iphone/) · [2027年カレンダー](https://oneai-project.github.io/onellm-lab/ja/office/2027-calendar/)
- [Modelos para Android según la memoria disponible](https://oneai-project.github.io/onellm-lab/es/guides/local-llm-android/) · [Convertir PDF a Excel](https://oneai-project.github.io/onellm-lab/es/office/pdf-to-excel/)
- [Gemma 4 E2B와 E4B 비교](https://oneai-project.github.io/onellm-lab/ko/guides/gemma-4-e2b-vs-e4b/) · [회의록에서 할 일 추출](https://oneai-project.github.io/onellm-lab/ko/office/meeting-notes-to-action-items/)
- [比較兩份 Excel](https://oneai-project.github.io/onellm-lab/zh-hant/office/compare-excel-files/) · [檢查裝置容量](https://oneai-project.github.io/onellm-lab/zh-hant/tools/model-fit/)

## Data and attribution

The [independent device data](https://github.com/john-rocky/apple-silicon-llm-bench/tree/74e9830d6b19b4fd75a964d1b671c6f25b452624) include 1,373 records and 1,279 distinct input log paths. The [MIT license](https://oneai-project.github.io/onellm-lab/assets/vendor/apple-bench-LICENSE.txt) is included. Results depend on the device, file, task and runtime. They do not establish OneLLM in-app speed or compatibility. Read the [methodology and sources](https://oneai-project.github.io/onellm-lab/en/about/) or visit [OneLLM](https://www.1stdo.com/).

## Static release

[site.zip](site.zip) contains the complete static site for GitHub Pages, including HTML, JavaScript, CSS, local assets, data and example files. Verify with `shasum -a 256 -c site.sha256`, extract the archive and serve it over HTTP. The Pages workflow is run manually.
