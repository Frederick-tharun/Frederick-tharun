<p align="center">
  <img src="assets/signal-lab-room-loop.gif" alt="Pixel-art research room at night, with a programmer at two glowing monitors, a city window, books, and a tiny teal robot." width="100%" />
</p>

# Hi, I’m Frederick 👋

I study Data Science at FAU Erlangen–Nürnberg and build tools that help people find, rank, and verify information. My favorite part is testing a new idea against a simple baseline and making the result easy to check.

<p align="center">
  <a href="https://frederick-tharun.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-24557D?style=for-the-badge" /></a>
  <a href="https://www.linkedin.com/in/frederick-tharun-theodore/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" /></a>
  <a href="https://github.com/Frederick-tharun?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-28364B?style=for-the-badge&amp;logo=github&amp;logoColor=white" /></a>
</p>

## Featured work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Frederick-tharun/PaperPilot">🔎 PaperPilot</a></h3>
      <p>Ask questions about research papers and get answers that point to the source page.</p>
      <p><strong>Result:</strong> Reranking improved first-result recall from <strong>47% to 68%</strong> on 19 questions.</p>
      <p><code>RAG</code> <code>FastAPI</code> <code>Azure</code></p>
      <p><a href="https://github.com/Frederick-tharun/PaperPilot/actions/workflows/ci.yml">Offline CI tests</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Frederick-tharun/purchase-order-exception-review">Purchase Order Exception Review</a></h3>
      <p>Three-way matching of purchase orders, goods receipts and invoice lines; flag discrepancies for a human reviewer.</p>
      <p><strong>Result:</strong> <strong>12/12 synthetic invoice lines</strong> matched the independent answer key for status and exception flags. Not a production accuracy estimate.</p>
      <p><code>Python</code> <code>SQLite</code> <code>Workflow automation</code></p>
      <p><a href="https://github.com/Frederick-tharun/purchase-order-exception-review/actions/workflows/tests.yml">Automated tests</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Frederick-tharun/multilingual-product-search">🛒 Multilingual Product Search</a></h3>
      <p>Rank products for English, Spanish, and Japanese queries using the Amazon Shopping Queries dataset.</p>
      <p><strong>Result:</strong> Caching product features made warm-path p95 ranking <strong>2.8× faster</strong> with unchanged scores.</p>
      <p><code>PyTorch</code> <code>LightGBM</code> <code>ONNX Runtime</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Frederick-tharun/medops-copilot">🩻 MedOps Copilot</a></h3>
      <p>Search 235 public FDA device records and prepare source-linked review notes. A person approves the note before it’s saved.</p>
      <p><strong>Result:</strong> Semantic search ranked the right record first on <strong>7 of 8</strong> paraphrased queries, versus 1 of 8 for keyword search.</p>
      <p><code>LangGraph</code> <code>Model2Vec</code> <code>Flask</code></p>
    </td>
  </tr>
</table>

### PaperPilot in action

<p align="center"><a href="https://github.com/Frederick-tharun/PaperPilot/blob/main/eval/answers_detail.jsonl"><img src="https://github.com/Frederick-tharun/Frederick-tharun/raw/211365e051dda80713bd58f03783e2abacebf17e/assets/paperpilot-replay.svg" alt="PaperPilot benchmark replay: a question, a cited answer, and page 30 of the source paper" width="880" /></a></p>

This replay shows a saved evaluation answer, not a live request. [View the benchmark](https://github.com/Frederick-tharun/PaperPilot/blob/main/eval/results_retrieval.md).

## Research &amp; recognition

- **[Vision Transformer experiments](https://github.com/Frederick-tharun/AOFT-PRL):** Compared parameter-efficient fine-tuning methods across 72 controlled experiments.
- **[Master’s thesis repository](https://github.com/Frederick-tharun/Thesis):** I used parameter-aware Echo State Networks to forecast nonlinear neuronal dynamics, tuned them with Bayesian optimization, and tested generalization on held-out trajectories and across reservoir seeds.
- **int_review():** I helped build a Claude and ElevenLabs voice interview coach in a four-person team. We placed first in the audience vote at Claude Community Build Night Nuremberg.

### Thesis: forecasting simulated neuronal activity

<p align="center"><a href="https://github.com/Frederick-tharun/Thesis/blob/main/Chapter1_Final_Thesis_Figures/prediction/periodic_bursting_prediction.png"><img src="https://github.com/Frederick-tharun/Thesis/blob/main/Chapter1_Final_Thesis_Figures/prediction/periodic_bursting_prediction.png?raw=true" alt="Held-out periodic-bursting traces: the reference simulation and the Echo State Network forecast" width="740" /></a></p>

The chart overlays the reference simulation and the neural network’s forecast on a segment it wasn’t trained on. In this example, the model closely follows the repeating bursts. [Open the full-size figure](https://github.com/Frederick-tharun/Thesis/blob/main/Chapter1_Final_Thesis_Figures/prediction/periodic_bursting_prediction.png).

## 🛠️ Toolbox

<h3 align="center">Applied AI &amp; search</h3>
<p align="center">
  <img alt="Claude API" src="https://img.shields.io/badge/Claude_API-844B36?style=for-the-badge&amp;logo=claude&amp;logoColor=white" />
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-3546A7?style=for-the-badge" />
  <img alt="RAG" src="https://img.shields.io/badge/RAG-145D63?style=for-the-badge" />
  <img alt="FAISS" src="https://img.shields.io/badge/FAISS-6244A4?style=for-the-badge" />
  <img alt="NLP" src="https://img.shields.io/badge/NLP-4178A3?style=for-the-badge" />
  <img alt="spaCy" src="https://img.shields.io/badge/spaCy-127D99?style=for-the-badge&amp;logo=spacy&amp;logoColor=white" />
  <img alt="Transformers" src="https://img.shields.io/badge/Transformers-F9CF27?style=for-the-badge&amp;logo=huggingface&amp;logoColor=black" />
  <img alt="LLMs" src="https://img.shields.io/badge/LLMs-54339B?style=for-the-badge" />
  <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-423187?style=for-the-badge&amp;logo=openai&amp;logoColor=white" />
  <img alt="Anthropic" src="https://img.shields.io/badge/Anthropic-282828?style=for-the-badge&amp;logo=anthropic&amp;logoColor=white" />
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-215456?style=for-the-badge&amp;logo=langchain&amp;logoColor=white" />
  <img alt="LlamaIndex" src="https://img.shields.io/badge/LlamaIndex-24252B?style=for-the-badge" />
</p>

<h3 align="center">Machine learning &amp; data</h3>
<p align="center">
  <img alt="Machine Learning" src="https://img.shields.io/badge/Machine_Learning-334F9D?style=for-the-badge" />
  <img alt="Neural Networks" src="https://img.shields.io/badge/Neural_Networks-674598?style=for-the-badge" />
  <img alt="Python" src="https://img.shields.io/badge/Python-306998?style=for-the-badge&amp;logo=python&amp;logoColor=white" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-285681?style=for-the-badge" />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-AD3C28?style=for-the-badge&amp;logo=pytorch&amp;logoColor=white" />
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-9B4D05?style=for-the-badge&amp;logo=tensorflow&amp;logoColor=white" />
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-B85E08?style=for-the-badge&amp;logo=scikitlearn&amp;logoColor=white" />
  <img alt="Keras" src="https://img.shields.io/badge/Keras-B80810?style=for-the-badge&amp;logo=keras&amp;logoColor=white" />
</p>

<h3 align="center">Business intelligence &amp; dashboards</h3>
<p align="center">
  <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-6E520B?style=for-the-badge" />
  <img alt="DAX" src="https://img.shields.io/badge/DAX-795422?style=for-the-badge" />
  <img alt="Power Query" src="https://img.shields.io/badge/Power_Query-176B55?style=for-the-badge" />
  <img alt="Tableau" src="https://img.shields.io/badge/Tableau-24577A?style=for-the-badge" />
  <img alt="Excel" src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" />
  <img alt="Qlik Sense" src="https://img.shields.io/badge/Qlik_Sense-496531?style=for-the-badge" />
</p>

<h3 align="center">Thesis methods</h3>
<p align="center">
  <img alt="Echo State Networks" src="https://img.shields.io/badge/Echo_State_Networks-394886?style=for-the-badge" />
  <img alt="Reservoir Computing" src="https://img.shields.io/badge/Reservoir_Computing-6A4199?style=for-the-badge" />
  <img alt="Time-Series Forecasting" src="https://img.shields.io/badge/Time--Series_Forecasting-175A83?style=for-the-badge" />
  <img alt="Bayesian Optimization" src="https://img.shields.io/badge/Bayesian_Optimization-145D63?style=for-the-badge" />
  <img alt="Nonlinear Dynamics" src="https://img.shields.io/badge/Nonlinear_Dynamics-80456D?style=for-the-badge" />
  <img alt="Slurm HPC" src="https://img.shields.io/badge/Slurm_HPC-35516E?style=for-the-badge" />
</p>

<h3 align="center">Build &amp; deploy</h3>
<p align="center">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-00706B?style=for-the-badge&amp;logo=fastapi&amp;logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-165A97?style=for-the-badge&amp;logo=docker&amp;logoColor=white" />
  <img alt="Azure" src="https://img.shields.io/badge/Azure-12629B?style=for-the-badge" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-334F9D?style=for-the-badge&amp;logo=githubactions&amp;logoColor=white" />
</p>

<h3 align="center">Automation</h3>
<p align="center">
  <img alt="Power Automate" src="https://img.shields.io/badge/Power_Automate-2E46AB?style=for-the-badge" />
  <img alt="Copilot Studio" src="https://img.shields.io/badge/Copilot_Studio-5A3AA5?style=for-the-badge" />
  <img alt="Google Apps Script" src="https://img.shields.io/badge/Google_Apps_Script-217045?style=for-the-badge&amp;logo=googleappsscript&amp;logoColor=white" />
</p>

<h3 align="center">Learning now</h3>
<p align="center">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-AD325D?style=for-the-badge&amp;logo=n8n&amp;logoColor=white" />
</p>

Want to see the work beyond the repos? [Browse my portfolio](https://frederick-tharun.github.io/).
