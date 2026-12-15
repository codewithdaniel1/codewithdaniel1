# Hi, I'm Daniel!

[![Check out my personal website](https://img.shields.io/badge/Check%20out%20my%20personal%20website-173B63?style=flat)](https://codewithdaniel1.github.io/)

![Artificial Intelligence](https://img.shields.io/badge/Artificial%20Intelligence-643A91?style=flat) ![Quantitative Analytics](https://img.shields.io/badge/Quantitative%20Analytics-1D4E89?style=flat) ![Cybersecurity](https://img.shields.io/badge/Cybersecurity-17665C?style=flat)

[Projects](#projects) · [NYU Research](#nyu-research-lab-contributions) · [CTF Writeups](#ctf-writeups) · [Open Source](#open-source-contributions) · [Tech Stack](#tech-stack)

## Projects

<a name="bilt-pulse"></a>

### [Bilt Pulse](https://github.com/codewithdaniel1/bilt-pulse)

Bilt Pulse is an AI-powered neighborhood commerce platform designed to help small businesses attract customers during slow hours. Developed during eeg/hack at Bilt’s New York City headquarters, the application analyzes sales patterns and recommends time-limited promotions to drive foot traffic. It integrates with Bilt’s Member MCP for authentication and rewards information, while enabling customers to discover nearby offers through an interactive 3D map, reserve items, and check out using Bilt Checkout.

[Try the live demo](https://bilt-pulse.netlify.app/?view=customer)

<a name="noweda"></a>

### [NowEDA](https://github.com/codewithdaniel1/NowEDA)

NowEDA, an open-source Python library that makes exploratory data analysis faster and more accessible for users who may not specialize in data science. Built around DataFrames, it helps users load datasets, generate summaries and insights, evaluate data quality, and detect patterns such as missing values, outliers, encoded fields, and potentially sensitive information with minimal setup.

[View on PyPI](https://pypi.org/project/noweda/)

### [AML Modeling](https://github.com/codewithdaniel1/Explainable-AML-Transaction-Monitoring)
This research project applies explainable machine learning to anti-money laundering (AML) transaction monitoring to improve suspicious transaction detection while keeping model decisions interpretable. Using financial transaction data, the project compares Logistic Regression, XGBoost with SHAP, and Explainable Boosting Machines (EBM) to evaluate predictive performance and explainability. It explores historical transaction patterns, customer behavior, and feature engineering using time-based validation, precision-recall metrics, and feature importance analysis to investigate how explainable AI can support more effective anti-money laundering transaction monitoring.

<a name="cyber-actor-atlas"></a>

### [Cyber Actor Atlas](https://github.com/codewithdaniel1/CyberActorAtlas)

Cyber Actor Atlas as an open-source map and downloadable dataset for exploring the publicly reported origins of cyber actors. It brings together cybercrime groups, financial fraud actors, crypto-crime actors, darknet market operators, hacktivist collectives, state-linked groups, access brokers, and selected defensive organizations to provide a clearer geographic view of the cyber threat landscape.

[Explore the live atlas](https://cyberactoratlas.pages.dev/)

<a name="taxi-minute"></a>

### [Taxi-Minute](https://github.com/codewithdaniel1/taxi-minute)

Taxi-Minute is an end-to-end MLOps project for NYC yellow-taxi trip-time prediction. It checks public TLC trip records, trains and evaluates a LightGBM model against a route-median baseline and the deployed model, then publishes approved updates through GitHub Actions. A browser map lets users enter addresses or drop pins and receive an estimated trip duration.

[Try Taxi-Minute](https://codewithdaniel1.github.io/taxi-minute/)
### [CyberSLM](https://github.com/codewithdaniel1/CyberSLM)
CyberSLM is a lightweight local small language model environment designed specifically for cybersecurity tasks. The project focuses on running cybersecurity-focused models locally for activities such as security analysis, CTF problem solving, vulnerability research, log analysis, and technical assistance while keeping data and model interactions on the user's own machine.

### [CyberWorkbench](https://github.com/codewithdaniel1/CyberWorkbench)
CyberWorkbench is an open-source cybersecurity toolkit and workspace that brings commonly used security utilities into a single interface. The project is designed to simplify workflows involving encoding and decoding, cryptography, data transformation, file analysis, network utilities, and other tasks frequently used by cybersecurity researchers, analysts, and CTF participants.

### [Graph-Based Lateral Movement Detection](https://github.com/codewithdaniel1/lateral-movement-detection)
I created this research project to evaluate whether graph-based anomaly detection can improve the identification of post-compromise lateral movement in enterprise authentication logs. Using 180,000 synthetic authentication events across 30 days, I compared a rule-based baseline with a graph-based model using edge novelty, path rarity, and host degree deviation, achieving higher precision and recall with a lower false-positive rate while detecting attack behavior aligned with MITRE ATT&CK T1078 and T1021.

### [Explainable Cyber Threat Defense Workbench](https://github.com/codewithdaniel1/Explainable-Cyber-Threat-Defense-Workbench)
An open-world network-flow triage benchmark on UNSW-NB15. It withholds one attack category from training at a time and compares known-risk scoring, normal-only novelty ranking, and a 75/25 two-lane queue at equal review budgets. The analysis measures held-out-category recall, known-category recall, precision, and benign review volume, with an interpretable XGBoost example.

## NYU Research Lab Contributions

- [**NYU OSIRIS Lab**](https://osiris.cyber.nyu.edu) — Contributed to private research lab repositories supporting cybersecurity research, CTF infrastructure, AI evaluation workflows, Official NYU tooling, and internal lab tooling.
- **NYUSEC Team** - Competitor on the NYU Security CTF Team on [CTF Time](https://ctftime.org/team/439).

## CTF Writeups

I share challenge walkthroughs, original files, and recovered artifacts in my [CTF-Writeups repository](https://github.com/codewithdaniel1/CTF-Writeups). The writeups are readable on GitHub, with links to the rendered pages and the interactive CipherWiki archive on my website.

- [Nov4CTF](https://github.com/codewithdaniel1/CTF-Writeups/tree/main/writeups/2026/nov4ctf) — Beyond the Surface, DraftBox AI, and Nonce Leakage.
- [BSidesNYC CTF](https://github.com/codewithdaniel1/CTF-Writeups/tree/main/writeups/2026/bsidesnyc-ctf) — Classified, Bots, and Compromised Source.
- [JerseyCTF VI](https://github.com/codewithdaniel1/CTF-Writeups/tree/main/writeups/2026/jerseyCTF-vi) — Recovered Signal File, qaStaH nuq, Fix Your Ship, and Relay Artifact TX-7.

## Open Source Contributions

I contribute to open-source projects across Python, data analytics, cybersecurity, developer tooling, and technical documentation.

### ![Conda](https://img.shields.io/badge/Conda-44A833?style=flat&logo=anaconda&logoColor=white) conda/conda

Updated Conda documentation across package specifications, environment management, shell activation, authenticated channels, channel concepts, and command-line usage.

- **Merged PRs** · [`#16465`](https://github.com/conda/conda/pull/16465) · [`#16476`](https://github.com/conda/conda/pull/16476) · [`#16478`](https://github.com/conda/conda/pull/16478) · [`#16483`](https://github.com/conda/conda/pull/16483) · [`#16484`](https://github.com/conda/conda/pull/16484) · [`#16485`](https://github.com/conda/conda/pull/16485) · [`#16499`](https://github.com/conda/conda/pull/16499) · [`#16599`](https://github.com/conda/conda/pull/16599) · [`#16628`](https://github.com/conda/conda/pull/16628)

### ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) docker/docs

Clarified Docker documentation related to container restart behavior, NVIDIA GPU access, and OCI and Docker exporter output formats.

- **Merged PRs** · [`#25689`](https://github.com/docker/docs/pull/25689)
- **Open PRs** · [`#25690`](https://github.com/docker/docs/pull/25690) · [`#25698`](https://github.com/docker/docs/pull/25698)

### ![OpenCTI](https://img.shields.io/badge/OpenCTI-111111?style=flat&logo=opencti&logoColor=white) OpenCTI-Platform/opencti

Improved OpenCTI documentation and Python client examples across data ingestion, STIX object handling, storage performance, and observable creation workflows.

- **Merged PRs** · [`#17460`](https://github.com/OpenCTI-Platform/opencti/pull/17460) · [`#17483`](https://github.com/OpenCTI-Platform/opencti/pull/17483)
- **Open PRs** · [`#17482`](https://github.com/OpenCTI-Platform/opencti/pull/17482) · [`#17484`](https://github.com/OpenCTI-Platform/opencti/pull/17484)

### ![PyPI](https://img.shields.io/badge/PyPI-3775A9?style=flat&logo=pypi&logoColor=white) pypi/warehouse

Improved PyPI documentation covering organization accounts, API token authentication, Twine credential handling, keyring integration, and Trusted Publishing.

- **Merged PRs** · [`#20346`](https://github.com/pypi/warehouse/pull/20346) · [`#20352`](https://github.com/pypi/warehouse/pull/20352)

### ![OWASP](https://img.shields.io/badge/OWASP-000000?style=flat&logo=owasp&logoColor=white) OWASP/CheatSheetSeries

Improved language consistency and US English usage across multiple OWASP security cheat sheets.

- **Merged PRs** · [`#2316`](https://github.com/OWASP/CheatSheetSeries/pull/2316) · [`#2333`](https://github.com/OWASP/CheatSheetSeries/pull/2333) · [`#2334`](https://github.com/OWASP/CheatSheetSeries/pull/2334) · [`#2335`](https://github.com/OWASP/CheatSheetSeries/pull/2335) · [`#2338`](https://github.com/OWASP/CheatSheetSeries/pull/2338)

### ![Elastic](https://img.shields.io/badge/Elastic-005571?style=flat&logo=elastic&logoColor=white) elastic/kibana

Improved Security Solution API documentation by clarifying the risks of deleting exception lists that remain linked to detection rules.

- **Merged PRs** · [`#282198`](https://github.com/elastic/kibana/pull/282198)

### ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) jupyterlab/jupyterlab

Improved extension development documentation for theme-aware CSS and fixed file browser context-menu paste behavior so files can be pasted directly into the selected folder.

- **Merged PRs** · [`#19282`](https://github.com/jupyterlab/jupyterlab/pull/19282)
- **Open PRs** · [`#19230`](https://github.com/jupyterlab/jupyterlab/pull/19230)

### ![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white) apache/airflow

Expanded logging architecture documentation with clearer coverage of default loggers and related task and advanced logging resources.

- **Merged PRs** · [`#70842`](https://github.com/apache/airflow/pull/70842)

## Tech Stack

### Languages & app development

![Python](https://img.shields.io/badge/python-1D4E89?style=flat&logo=python&logoColor=white) ![SQL](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/sql.svg) ![R](https://img.shields.io/badge/r-1D4E89.svg?style=flat&logo=r&logoColor=white) ![SAS](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/sas.svg) ![JavaScript](https://img.shields.io/badge/javascript-1D4E89.svg?style=flat&logo=javascript&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-1D4E89?style=flat&logo=node.js&logoColor=white) ![NPM](https://img.shields.io/badge/NPM-1D4E89.svg?style=flat&logo=npm&logoColor=white) ![Flask](https://img.shields.io/badge/flask-1D4E89.svg?style=flat&logo=flask&logoColor=white) ![Selenium](https://img.shields.io/badge/-selenium-1D4E89?style=flat&logo=selenium&logoColor=white)

### Machine learning & statistics

![Pandas](https://img.shields.io/badge/pandas-643A91.svg?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-643A91.svg?style=flat&logo=numpy&logoColor=white) ![Scipy](https://img.shields.io/badge/SciPy-643A91.svg?style=flat&logo=scipy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-643A91.svg?style=flat&logo=scikit-learn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-643A91.svg?style=flat&logo=PyTorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-643A91.svg?style=flat&logo=TensorFlow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-643A91.svg?style=flat&logo=Keras&logoColor=white) ![NLP](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/nlp.svg) ![model validation](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/model-validation.svg)

### Data platforms & databases

![Snowflake](https://img.shields.io/badge/Snowflake-17665C?style=flat&logo=snowflake&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-17665C?style=flat&logo=databricks&logoColor=white) ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-17665C?style=flat&logo=apachespark&logoColor=white) ![PySpark](https://img.shields.io/badge/PySpark-17665C?style=flat&logo=apachespark&logoColor=white) ![Apache Hive](https://img.shields.io/badge/Apache%20Hive-17665C?style=flat&logo=apachehive&logoColor=white) ![Apache Hadoop](https://img.shields.io/badge/Apache%20Hadoop-17665C?style=flat&logo=apachehadoop&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-17665C.svg?style=flat&logo=mysql&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-17665C.svg?style=flat&logo=postgresql&logoColor=white) ![Teradata](https://img.shields.io/badge/Teradata-17665C?style=flat&logo=teradata&logoColor=white) ![SQLite](https://img.shields.io/badge/sqlite-17665C.svg?style=flat&logo=sqlite&logoColor=white) ![Oracle](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/oracle.svg)

### Cloud, DevOps & collaboration

![AWS](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/aws.svg) ![Linux](https://img.shields.io/badge/Linux-374151?style=flat&logo=linux&logoColor=white) ![Docker](https://img.shields.io/badge/docker-374151.svg?style=flat&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/git-374151.svg?style=flat&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/github-374151.svg?style=flat&logo=github&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-374151.svg?style=flat&logo=githubactions&logoColor=white) ![Bitbucket](https://img.shields.io/badge/bitbucket-374151.svg?style=flat&logo=bitbucket&logoColor=white) ![Jira](https://img.shields.io/badge/jira-374151.svg?style=flat&logo=jira&logoColor=white) ![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-374151?style=flat&logo=apacheairflow&logoColor=white) ![JupyterLab](https://img.shields.io/badge/JupyterLab-374151?style=flat&logo=jupyter&logoColor=white) ![Conda](https://img.shields.io/badge/Conda-374151?style=flat&logo=anaconda&logoColor=white) ![Anaconda](https://img.shields.io/badge/Anaconda-374151.svg?style=flat&logo=anaconda&logoColor=white)

### Analytics & data engineering

![exploratory data analysis](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/exploratory-data-analysis.svg) ![data quality](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/data-quality.svg) ![data pipelines](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/data-pipelines.svg) ![workflow automation](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/workflow-automation.svg) ![graph analytics](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/graph-analytics.svg)

### Visualization & reporting

![Tableau](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/tableau.svg) ![Power BI](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/power-bi.svg) ![Matplotlib](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/matplotlib.svg) ![Plotly](https://img.shields.io/badge/Plotly-953768.svg?style=flat&logo=plotly&logoColor=white) ![Canva](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/canva.svg) ![reporting & dashboards](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/reporting-dashboards.svg)

### Cybersecurity

![OpenCTI](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/opencti.svg) ![Kibana](https://img.shields.io/badge/Kibana-A02E38?style=flat&logo=kibana&logoColor=white) ![Splunk](https://img.shields.io/badge/splunk-A02E38.svg?style=flat&logo=splunk&logoColor=white) ![TOR](https://img.shields.io/badge/tor-A02E38.svg?style=flat&logo=tor-project&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-A02E38?style=flat&logo=Cloudflare&logoColor=white) ![Threat intelligence](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/threat-intelligence.svg) ![security telemetry](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/security-telemetry.svg) ![authentication analysis](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/authentication-analysis.svg) ![lateral movement analysis](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/lateral-movement-analysis.svg) ![honeypot research](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/honeypot-research.svg) ![wireless analysis](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/wireless-analysis.svg) ![wardriving](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/wardriving.svg) ![digital forensics](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/digital-forensics.svg) ![CTF problem solving](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/ctf-problem-solving.svg) ![AI security](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/ai-security.svg)

### Financial crime, risk & compliance

![AML / AFC analytics](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/aml-afc-analytics.svg) ![transaction monitoring](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/transaction-monitoring.svg) ![fraud analytics](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/fraud-analytics.svg) ![credit card fraud](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/credit-card-fraud.svg) ![fraud investigations](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/fraud-investigations.svg) ![sanctions analytics](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/sanctions-analytics.svg) ![suspicious activity reporting](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/suspicious-activity-reporting.svg) ![operational risk](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/operational-risk.svg) ![fintech risk analytics](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/fintech-risk-analytics.svg) ![compliance technology](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/compliance-technology.svg) ![trust & safety intelligence](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/trust-safety-intelligence.svg) ![product oversight](https://raw.githubusercontent.com/codewithdaniel1/codewithdaniel1/ef75427d609802fcb2ddc10d4083412d1c850863/assets/tech-stack/product-oversight.svg)

## GitHub Stats

![GitHub top languages chart](https://github-readme-stats.shion.dev/api/top-langs/?username=codewithdaniel1&theme=transparent&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

## Socials

[![Personal Website](https://img.shields.io/badge/Personal%20Website-234F7E?style=flat)](https://codewithdaniel1.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/d-p-) 
[![NYU OSIRIS Lab](https://img.shields.io/badge/NYU%20OSIRIS%20Lab-57068C?style=flat&logoColor=white)](https://osiris.cyber.nyu.edu/members/)
