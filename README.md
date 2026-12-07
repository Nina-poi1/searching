# 铁路标准规范问答与检索评测

项目从铁路规范文档提取条款和引用关系，用同题评测比较词法、向量、混合、图传播、路径检索及两轮补查。评测输出包括候选条款、交付条款和逐题评分。

| 目录 | 内容 |
| --- | --- |
| `experiments/retrieval_architectures/` | 条款语料生成、检索方法、自然问法评测、排序评分及全量复跑 |
| `experiments/standards_kg/` | 规范解析、关系抽取、图谱构建及质检 |
| `experiments/hybrid_rag/`、`experiments/full_architecture/` | 混合检索、结构化生成及对话应用使用的基础模块 |
| `apps/retrieval_lab/`、`apps/railway_chat/`、`apps/standards_graph/` | 检索对比、规范问答及图谱阅览界面 |

## 安装与本地检查

在仓库根目录运行。项目原环境为 Windows 与 Python 3.13。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest apps/retrieval_lab/test_model_gateway.py experiments/hybrid_rag/test_baseline.py experiments/retrieval_architectures/test_evaluation.py experiments/retrieval_architectures/test_graph_experiment.py experiments/standards_kg/test_build.py -q
```

运行向量、OCR 或完整应用时，安装 `requirements-models.txt`。使用公司模型时，将 `.env.example` 复制为仓库根目录的 `llm.env`，填入获授权的接口参数。也可从进程环境设置 `LLM_BASE_URL`、`LLM_MODEL`、`LLM_API_KEY`，或用 `RAILWAY_COMPANY_ENV` 指向配置文件。

摘要树测试使用固定版本的 Qwen 分词器。安装模型依赖后，在本地准备分词器并运行该组测试。

```powershell
.\.venv\Scripts\hf.exe download Qwen/Qwen3-VL-8B-Instruct tokenizer.json tokenizer_config.json chat_template.json --revision 0c351dd01ed87e9c1b53cbc748cba10e6187ff3b --local-dir experiments/retrieval_architectures/artifacts/tree_v1/tokenizer
.\.venv\Scripts\python.exe -m pytest experiments/retrieval_architectures/test_tree_index.py -q
```

## 导入数据并运行

将获授权的铁路规范 Word 语料放在根目录的 `铁标数智STD/`。正文语料默认输出至 `experiments/retrieval_architectures/results/full_std_20261127/`，图谱输出至 `experiments/standards_kg/artifacts/v1/`。

```powershell
.\.venv\Scripts\python.exe experiments/retrieval_architectures/full_std_corpus.py
.\.venv\Scripts\python.exe experiments/standards_kg/pipeline.py --workers 4
```

全量评测需要与语料哈希匹配的冻结题集与协议。由项目交接渠道取得 `results/natural_combinations_20261204/` 下的 `questions.json`、`question_manifest.json` 及 `version_supplement/` 中对应文件，放到 `experiments/retrieval_architectures/` 下的相同相对路径。重建题库时，另需按 `expanded_natural_questions.py` 中的输入路径准备题型材料、早期题集、关系记录和人工复核输入。

PathRAG 对照使用固定上游版本。白泽本地复现的向量索引位于 `results/baize_local_20261204/`，需准备经批准的原索引及 `BAAI/bge-small-zh-v1.5` 固定版本模型缓存。最新统一评测按以下顺序运行。

```powershell
git clone https://github.com/BUPT-GAMMA/PathRAG.git experiments/retrieval_architectures/upstream/PathRAG
git -C experiments/retrieval_architectures/upstream/PathRAG checkout 32567bfc93605b8393996d5fa9ccdc0edbb865b2
.\.venv\Scripts\python.exe experiments/retrieval_architectures/expanded_natural_benchmark.py all --workers 12
.\.venv\Scripts\python.exe experiments/retrieval_architectures/expanded_natural_benchmark.py all --versions --workers 5
.\.venv\Scripts\python.exe experiments/retrieval_architectures/rerun_original_on_expanded.py original
.\.venv\Scripts\python.exe experiments/retrieval_architectures/rerun_original_on_expanded.py refined
.\.venv\Scripts\python.exe experiments/retrieval_architectures/rerun_original_on_expanded.py dense
.\.venv\Scripts\python.exe experiments/retrieval_architectures/rerun_original_on_expanded.py evaluate --workers 12
```

汇总由脚本写入 `experiments/retrieval_architectures/results/natural_all_methods_20261204/summary.json`。

## 界面入口

- 检索对比使用 `python apps/retrieval_lab/server.py`，默认访问 [127.0.0.1:8766](http://127.0.0.1:8766/)。需准备 `experiments/hybrid_rag/validation_v1/` 的语料与索引。
- 规范问答使用 `python apps/railway_chat/server.py`，默认访问 [127.0.0.1:8765](http://127.0.0.1:8765/)。需准备本地 Ollama 模型以及 ARAG 的固定上游版本 `a44de6b2216bf6791979c4b6ac4ae106212fa1a6`。将 [上游源码](https://github.com/Ayanami0730/arag) 放入 `experiments/full_architecture/vendor/arag/`。
- 图谱阅览使用 `python apps/standards_graph/server.py`，默认访问 [127.0.0.1:8767](http://127.0.0.1:8767/)。需先完成图谱构建。
