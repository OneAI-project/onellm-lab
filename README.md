# OneLLM Lab

[中文首页](https://oneai-project.github.io/onellm-lab/) · [English](https://oneai-project.github.io/onellm-lab/en/)

查本地 AI 模型的实际下载量，核对不同设备的测试条件，用样例文件试做 OneLLM Office 的常见任务。

- [模型库](https://oneai-project.github.io/onellm-lab/models/) 支持按平台和任务筛选，最多同时对照三款模型。
- [开源测速](https://oneai-project.github.io/onellm-lab/benchmarks/) 收录 1,373 条设备记录及原始日志链接。可按设备、引擎、任务、冷启动状态和模型筛选、导出。
- [MiniCPM-V 4.7](https://oneai-project.github.io/onellm-lab/benchmarks/minicpm-v-4-7/) 比较 1B 和 35B-A3B 在两档视觉压缩下的 18 项公开成绩。
- [Qwen3.5](https://oneai-project.github.io/onellm-lab/benchmarks/qwen3-5/) 对照思考与直答分数，查看 LiteRT-LM 手机记录和测试条件。
- [OneLLM Office](https://oneai-project.github.io/onellm-lab/office/) 提供 PDF 表格提取、Excel 对账、周报与演示稿等十个文件练习。

## Data and attribution

Device runs are from [john-rocky/apple-silicon-llm-bench](https://github.com/john-rocky/apple-silicon-llm-bench/tree/74e9830d6b19b4fd75a964d1b671c6f25b452624) under the [MIT license](https://oneai-project.github.io/onellm-lab/assets/vendor/apple-bench-LICENSE.txt). These independent tests and vendor-reported scores have their own hardware and build conditions. They do not establish in-app speed or compatibility. See [sources and licenses](https://oneai-project.github.io/onellm-lab/en/about/) and [OneLLM](https://www.1stdo.com/).

## Static release

[site.zip](site.zip) contains the HTML, CSS, JavaScript, sample files and local assets for GitHub Pages. Verify the archive with `shasum -a 256 -c site.sha256`, then unzip it and serve the extracted directory with a static HTTP server. Only site files are published. Deployment is manual.
