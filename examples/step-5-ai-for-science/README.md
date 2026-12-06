# Step 5 科研论文实验条件与负结果抽取

从 PET 塑料回收酶论文的 Methods、Results 和表格脚注中抽取反应条件、实验结果与可定位的证据。案例使用正式版 `step-5`，提供单篇抽取和三档推理强度对照。

- [中文完整教程](zh-CN/README.md) · [English tutorial](en/README.md)
- [Jupyter Notebook](06_Step5_科研论文实验条件与负结果抽取.ipynb) · [Python CLI](extraction_demo.py)
- [论文与许可](data/sources.json) · [人工参考标注](data/ground_truth.json)

## 从终端运行

从仓库根目录进入案例目录，使用 Python 3.10 或以上版本。虚拟环境和隐藏输入方式见教程。

```bash
cd examples/step-5-ai-for-science
python -m pip install -r setup/requirements.in
python extraction_demo.py offline-check
```

离线命令校验本地材料、参考标注、分段 ID 和证据引文。实际请求从 `STEPFUN_API_KEY` 读取凭证，默认使用中国站 `https://api.stepfun.com/v1`。国际站可将 `STEPFUN_BASE_URL` 设为 `https://api.stepfun.ai/v1`。在设置变量的同一终端运行下列命令。

```bash
python extraction_demo.py extract
python extraction_demo.py evaluate --efforts low medium high
```

第二条命令默认发送六次请求，两篇论文各跑一轮三档对照。单篇结果写入 `outputs/single.json`，对照记录写入 `outputs/records.jsonl`，汇总为 `outputs/summary.json` 和 `outputs/summary.png`。Notebook 默认可直接从头执行离线检查，打开相应运行开关后才发起真实请求。

## 样本论文

- Brandon C. Knott 等（2020）。*Characterization and engineering of a two-enzyme system for plastics depolymerization*。 [PMC7568301](https://pmc.ncbi.nlm.nih.gov/articles/PMC7568301/) · [DOI 10.1073/pnas.2006753117](https://doi.org/10.1073/pnas.2006753117) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Jun Zhang 等（2023）。*Computational design of highly efficient thermostable MHET hydrolases and dual enzyme system for PET recycling*。 [PMC10636135](https://pmc.ncbi.nlm.nih.gov/articles/PMC10636135/) · [DOI 10.1038/s42003-023-05523-5](https://doi.org/10.1038/s42003-023-05523-5) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

片段为精选改写，保留原论文定位，省略了通讯信息。样本随本目录提供。
