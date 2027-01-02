<div align="center">

<img src="./assets/banner.svg" alt="Reuben C Mathew - AI Engineer, FinTech and MLOps" width="100%"/>

<a href="https://github.com/rc-mathew"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=8B9CFF&center=true&vCenter=true&width=700&lines=Credit+risk+%26+fraud+ML;Production+MLOps%3A+FastAPI+%C2%B7+Docker+%C2%B7+Kubernetes;LLMs+%2B+RAG+%2B+agentic+systems;Turning+notebooks+into+deployed+systems" alt="Typing animation"/></a>

<br/>

<img src="https://img.shields.io/badge/AI%2FML%20Engineer-0b1026?style=for-the-badge&logo=tensorflow&logoColor=8b9cff"/>
<img src="https://img.shields.io/badge/MSc%20FinTech-0b1026?style=for-the-badge&logo=bitcoin&logoColor=7df9ff"/>
<img src="https://img.shields.io/badge/Bengaluru%2C%20India-0b1026?style=for-the-badge&logo=googlemaps&logoColor=d27bff"/>

<br/>

<a href="https://rc-mathew.github.io"><img src="https://img.shields.io/badge/Portfolio-rc--mathew.github.io-8b9cff?style=flat-square&logo=githubpages&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/reuben-c-mathew-b8199b1b8"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=rc-mathew&style=flat-square&color=8b9cff&label=Profile+views"/>

</div>

---

## About

ML engineer for credit and fraud risk, Bengaluru. MSc Financial Technology (University of Huddersfield). Completed an 8-month AI/ML engineering internship at **Rubixe** (Apr–Dec 2026). Open to junior AI engineer and forward deployed engineer roles.

**Latest:** [Banking Risk Agent](https://github.com/rc-mathew/banking-risk-agent) ([live demo](https://banking-risk-agent.streamlit.app)): a multi-agent credit and fraud review system that uses my four earlier models as MCP tools, with human review, PII masking and prompt-injection defence. Before that, [UPI Transaction Categoriser](https://github.com/rc-mathew/upi-transaction-categoriser-qlora): Qwen2.5 1.5B fine-tuned with QLoRA to turn raw Indian bank narrations into structured fields, running on a laptop CPU at no API cost ([model on Hugging Face](https://huggingface.co/rc-mathew/upi-transaction-categoriser-qwen2.5-1.5b)), [Deep Learning Fraud Detection](https://github.com/rc-mathew/deep-learning-fraud-detection) ([live demo](https://rc-mathew-fraud-detection.streamlit.app)) and [Agentic Lending Policy RAG](https://github.com/rc-mathew/agentic-lending-policy-rag) ([live demo](https://lending-policy-assistant.streamlit.app)).

## Tech stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,fastapi,docker,kubernetes,aws,git,github,githubactions,pytorch,tensorflow,sklearn,pandas,numpy,postgres&perline=7" alt="Tech stack icons"/>

<br/><br/>

<img src="https://img.shields.io/badge/XGBoost-189fdd?style=flat-square"/>
<img src="https://img.shields.io/badge/MLflow-0194e2?style=flat-square&logo=mlflow&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20SageMaker-ff9900?style=flat-square&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20EKS-ff9900?style=flat-square&logo=amazoneks&logoColor=white"/>
<img src="https://img.shields.io/badge/LLMs%20%2B%20RAG-8b5cf6?style=flat-square"/>
<img src="https://img.shields.io/badge/LangGraph-1c3c3c?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/MCP-6e56cf?style=flat-square"/>
<img src="https://img.shields.io/badge/Gemini-8e75b2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-ff4b4b?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-f37626?style=flat-square&logo=jupyter&logoColor=white"/>

</div>

## Featured work

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/rc-mathew/banking-risk-agent">Banking Risk Agent (multi-agent)</a> · <a href="https://banking-risk-agent.streamlit.app">live demo</a></h3>
      A LangGraph coordinator routes loan applications, transactions, statements and documents to Fraud and Credit sub-agents, which call four models from my earlier projects as MCP tool servers: the XGBoost credit model, the transformer + GNN fraud model with a fraud graph, the QLoRA categoriser and the lending-policy RAG. Gemini plans and explains; hard rules in code decide (FOIR limits, approvals only for a Low credit band). Payslips and statements are read with local Tesseract OCR and masked with Presidio before any prompt (0 of 7 leak cases). Prompt injection screen and a policy critic (8 of 8 attacks blocked), human review with reason codes for every decline or block, 15/15 recommendations, 54/54 document fields, fallback model on Gemini failure, evals in GitHub Actions.<br/><br/>
      <img src="https://img.shields.io/badge/LangGraph-1c3c3c?style=flat-square&logo=langchain&logoColor=white"/>
      <img src="https://img.shields.io/badge/MCP%20tools-6e56cf?style=flat-square"/>
      <img src="https://img.shields.io/badge/Presidio%20%2B%20Tesseract-2ea44f?style=flat-square"/>
      <img src="https://img.shields.io/badge/Human--in--the--loop-8b5cf6?style=flat-square"/>
      <img src="https://img.shields.io/badge/Evals%20in%20CI-2088ff?style=flat-square&logo=githubactions&logoColor=white"/>
      <img src="https://img.shields.io/badge/Streamlit-ff4b4b?style=flat-square&logo=streamlit&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/rc-mathew/upi-transaction-categoriser-qlora">UPI Transaction Categoriser (QLoRA)</a> · <a href="https://huggingface.co/rc-mathew/upi-transaction-categoriser-qwen2.5-1.5b">model</a></h3>
      Turns raw Indian bank and UPI narrations into category, merchant, channel and P2M/P2P, with 20 categories built for cash-flow underwriting. Qwen2.5 1.5B fine-tuned with QLoRA (Unsloth, Kaggle T4) on 24K synthetic narrations, scored on a 217-row hand-labelled test set against TF-IDF and Gemini few-shot. Macro-F1 0.92 vs Gemini's 0.95, ahead of Gemini on real Federal Bank layouts (29 vs 25 of 35), served as a 4-bit GGUF with Ollama on an 8 GB laptop CPU at 3.7 s per transaction, ₹0 and no data leaving the machine.<br/><br/>
      <img src="https://img.shields.io/badge/QLoRA-ff6f00?style=flat-square"/>
      <img src="https://img.shields.io/badge/Unsloth%20%2B%20TRL-orange?style=flat-square"/>
      <img src="https://img.shields.io/badge/GGUF%20%2B%20Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
      <img src="https://img.shields.io/badge/Hugging%20Face-ffd21e?style=flat-square&logo=huggingface&logoColor=black"/>
      <img src="https://img.shields.io/badge/Fine--tuning%20%2B%20Evals-8b5cf6?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/rc-mathew/deep-learning-fraud-detection">Deep Learning Fraud Detection</a> · <a href="https://rc-mathew-fraud-detection.streamlit.app">live demo</a></h3>
      Card fraud on IEEE-CIS (590K transactions) with a time split: a transaction transformer written from scratch with masked-field pretraining, GraphSAGE on a past-only device and email graph, and an autoencoder, benchmarked against XGBoost. A stacked ensemble catches 47.6% of fraud at a 1% false-positive rate; deep models add little over XGBoost, and part of that gain comes from the dataset's labelling. Cost-based threshold, calibration, fairness checks, Captum reason codes, ONNX serving at 0.5 ms per transaction, 35 tests in CI.<br/><br/>
      <img src="https://img.shields.io/badge/PyTorch-ee4c2c?style=flat-square&logo=pytorch&logoColor=white"/>
      <img src="https://img.shields.io/badge/PyG%20GraphSAGE-3c2179?style=flat-square"/>
      <img src="https://img.shields.io/badge/ONNX-005ced?style=flat-square&logo=onnx&logoColor=white"/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
      <img src="https://img.shields.io/badge/Streamlit-ff4b4b?style=flat-square&logo=streamlit&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/rc-mathew/agentic-lending-policy-rag">Agentic Lending Policy RAG</a> · <a href="https://lending-policy-assistant.streamlit.app">live demo</a></h3>
      Answers lending questions from 11 RBI Directions and 7 bank policies (829 pages) with a page-level citation on every claim. Plain RAG vs a hand-written ReAct agent vs a LangGraph agent, over hybrid BM25 + dense search and a cross-encoder re-ranker, with EMI/LTV calculator tools. 60-question gold set checked by hand: 82% (plain RAG) to 91% (LangGraph); fixes judged on separate holdout questions. Guardrails, 119 offline tests in CI, runs on free tiers.<br/><br/>
      <img src="https://img.shields.io/badge/LangGraph-1c3c3c?style=flat-square&logo=langchain&logoColor=white"/>
      <img src="https://img.shields.io/badge/Qdrant-dc244c?style=flat-square"/>
      <img src="https://img.shields.io/badge/Gemini-8e75b2?style=flat-square&logo=googlegemini&logoColor=white"/>
      <img src="https://img.shields.io/badge/Streamlit-ff4b4b?style=flat-square&logo=streamlit&logoColor=white"/>
      <img src="https://img.shields.io/badge/RAG%20%2B%20Evals-8b5cf6?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/rc-mathew/Bank_GoodCredit_Credit_Risk">Bank GoodCredit credit risk model</a></h3>
      Multi-table features, XGBoost beating the benchmark Gini (0.385 vs 0.379), FastAPI on AWS SageMaker Serverless, PSI drift checks. Now with a Mini Risk Agent: the model as an MCP tool, a LangGraph agent that explains each score from the model's own feature contributions, and human approval.<br/><br/>
      <img src="https://img.shields.io/badge/XGBoost-189fdd?style=flat-square"/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
      <img src="https://img.shields.io/badge/AWS%20SageMaker-ff9900?style=flat-square&logo=amazonaws&logoColor=white"/>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/rc-mathew/Customer_Transaction_Prediction_MLOps">Customer Transaction Prediction</a></h3>
      200K records, 0.886 ROC-AUC, calibration, SHAP, Kubernetes on AWS EKS, demo video.<br/><br/>
      <img src="https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white"/>
      <img src="https://img.shields.io/badge/Kubernetes-326ce5?style=flat-square&logo=kubernetes&logoColor=white"/>
      <img src="https://img.shields.io/badge/AWS%20EKS-ff9900?style=flat-square&logo=amazoneks&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/rc-mathew/Home_Loan_Default_ML">Home Loan Default ML</a></h3>
      Default prediction and customer risk segmentation using XGBoost and Logistic Regression.<br/><br/>
      <img src="https://img.shields.io/badge/Scikit--learn-f7931e?style=flat-square&logo=scikitlearn&logoColor=white"/>
      <img src="https://img.shields.io/badge/Credit%20Risk-0b1026?style=flat-square"/>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://rc-mathew.github.io">Portfolio website</a></h3>
      Personal site with particle effects and a dark/light toggle.<br/><br/>
      <img src="https://img.shields.io/badge/GitHub%20Pages-222?style=flat-square&logo=githubpages&logoColor=white"/>
    </td>
  </tr>
</table>

## GitHub in 3D

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-rainbow.svg">
  <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-gitblock.svg">
  <img alt="3D contribution graph" src="./profile-3d-contrib/profile-night-rainbow.svg" width="100%">
</picture>

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=rc-mathew&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="160" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=rc-mathew&layout=compact&theme=tokyonight&hide_border=true" height="160" alt="Top languages"/>

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=gradient&customColorList=12,20,24&section=footer" width="100%" alt=""/>

</div>
