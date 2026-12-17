# AI & ML self-study plan

Dec 18, 2026 · @Prosenjit Mondal

## How this plan works

This plan follows the Scaler AI & ML Program with Agentic AI curriculum, paced for 12 hours a week, and takes about 19 months including all four electives. At 15 hours a week it fits in roughly 15 months; at 10 hours, plan on 22.

Because you already know some Python, the plan skips the brochure’s 2-month no-code AI Foundations and 1-month Python module and replaces them with a 3-week refresher. DSA runs as a parallel track from month 3, so interview prep grows alongside the ML work instead of being crammed at the end.

| Slot | Hours | What you do |
| --- | --- | --- |
| 2 weekday evenings | 4 | Lectures, reading, notes for the current module |
| 1 weekday evening | 1.5 | Exercises and small coding drills |
| Weekend block | 4 | The current phase’s project |
| DSA (from month 3) | 3 | 6–8 problems a week, three 1-hour sessions |
| Total | 12.5 |  |

Each phase ends with a project pushed to GitHub with a README covering the problem, data, approach, results and what you would do next. That portfolio stands in for the program’s certificate when you apply for jobs.

## Core roadmap

The core runs months 1–15 in five phases, matching the brochure’s core modules in the same order. Resources below are free or low-cost and named from memory, so check that each is still available before you start a phase.

| Months | Phase | Topics | Main resources | Phase project |
| --- | --- | --- | --- | --- |
| Weeks 1–3 | Python refresher | Functions, OOP, comprehensions, files, virtual environments, Git | Python docs tutorial; Automate the Boring Stuff (selected chapters) | Small CLI tool on GitHub |
| 1–2 | Data Foundations | NumPy, pandas, SQL (joins, window functions), Matplotlib/Seaborn, descriptive stats | Kaggle Learn (Pandas, SQL, Data Viz); Mode or SQLBolt for SQL | Food delivery EDA |
| 3 | Maths for ML | Linear algebra, calculus and gradients, probability, distributions, hypothesis testing | 3Blue1Brown (Essence of Linear Algebra, Calculus); Mathematics for Machine Learning (Deisenroth et al.); Khan Academy statistics | Gradient descent and linear regression from scratch in NumPy |
| 4–9 | ML Coding: Applied AI-ML | See the breakdown below | Andrew Ng’s Machine Learning Specialization; Hands-On Machine Learning (Géron); scikit-learn docs; PyTorch tutorials | Five case studies, listed in Portfolio projects |
| 10–15 | ML & GenAI Engineering | See the breakdown below | Made With ML (MLOps); Hugging Face LLM and Agents courses; DeepLearning.AI short courses; AI Engineering (Chip Huyen) | NL-to-SQL engine and an agentic test-script generator |

### Months 4–9: ML Coding breakdown

1. Supervised learning (months 4–5): linear and logistic regression, trees, random forests, gradient boosting (XGBoost, LightGBM), cross-validation, metrics, feature engineering.
2. Unsupervised learning, time series and recommenders (month 6 and half of 7): k-means, DBSCAN, PCA, association rules, ARIMA and Prophet, collaborative filtering.
3. Neural networks (second half of 7 and month 8): backpropagation, PyTorch training loops, regularisation, optimisers.
4. Computer vision and NLP (month 9): CNNs, transfer learning, object detection with YOLO, tokenisation, embeddings, intro to transformers.

### Months 10–15: ML & GenAI Engineering breakdown

1. MLOps (months 10–11): experiment tracking with MLflow, serving with FastAPI, Docker, CI with GitHub Actions, data versioning with DVC, drift monitoring.
2. AI engineering and RAG (month 12): LLM APIs, prompting, embeddings, vector databases, chunking and retrieval, evaluating RAG answers.
3. Agentic design patterns and multi-agent orchestration (month 13): tool use, planning, ReAct, memory, frameworks such as LangGraph, plus the n8n workflow automation the brochure mentions.
4. Cognitive architectures and multimodal (month 14): vision-language models, speech, agents that combine text, image and audio.
5. Fine-tuning, LLMOps and security (month 15): LoRA and QLoRA, evaluation, cost and latency tracking, prompt injection and the OWASP Top 10 for LLM applications.

## Electives

DSA runs in parallel from month 3; the other three electives follow the core in months 16–19.

| When | Elective | Topics | Main resources |
| --- | --- | --- | --- |
| Months 3–5, 3 hrs/week | DSA 1: core techniques | Complexity, arrays, strings, hashing, two pointers, sliding window, binary search | NeetCode 150 roadmap; LeetCode Easy–Medium |
| Months 6–8, 3 hrs/week | DSA 2: data structures | Stacks, queues, linked lists, trees, BSTs, tries | NeetCode videos; LeetCode tagged lists |
| Months 9–11, 3 hrs/week | DSA 3: backtracking and advanced trees | Recursion, backtracking, segment trees, union-find | Striver’s A2Z sheet (matching sections) |
| Months 12–15, 3 hrs/week | DSA 4: DP, heaps, graphs | 1D/2D DP, heaps, BFS/DFS, shortest paths, topological sort | NeetCode 150 remaining; timed contests |
| Months 16–17 | Advanced ML and Deep Learning | Transformers from scratch, attention variants, diffusion basics, advanced boosting, model interpretability (SHAP) | Andrej Karpathy’s Neural Networks: Zero to Hero; Dive into Deep Learning (d2l.ai); Stanford CS231n and CS224n lectures |
| Month 18 | Big Data | Spark architecture, PySpark DataFrames, Spark SQL, partitioning, Spark MLlib | Spark official docs; Databricks free edition; Learning Spark (O’Reilly) |
| Month 19 | Reinforcement Learning | MDPs, Q-learning, DQN, policy gradients, PPO, RLHF overview | Hugging Face Deep RL course; Sutton and Barto (free PDF); Gymnasium environments |

Use an AI assistant to explain a solution after you have attempted a DSA problem, not before. The brochure’s “crack it with AI edge” works only once you can solve it yourself in an interview.

## Learning materials

Each phase has one main course to follow, one book or reference to go deeper, and one place to practise. All are free unless marked. Links are given from memory, so if one has moved, search the resource’s name.

| Phase | Watch or follow | Read | Practise |
| --- | --- | --- | --- |
| Python refresher | [Python official tutorial](https://docs.python.org/3/tutorial/) | [Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) | [Kaggle Learn: Python](https://www.kaggle.com/learn) |
| Data Foundations | [Kaggle Learn: Pandas, SQL, Data Visualization](https://www.kaggle.com/learn) | [Python for Data Analysis, 3rd ed. (Wes McKinney, free online)](https://wesmckinney.com/book/) | [SQLBolt](https://sqlbolt.com/); LeetCode SQL 50 |
| Maths for ML | [3Blue1Brown: Essence of Linear Algebra and Calculus](https://www.3blue1brown.com/) | [Mathematics for Machine Learning (free PDF)](https://mml-book.github.io/) | [Khan Academy: Statistics and Probability](https://www.khanacademy.org/math/statistics-probability) |
| Supervised and unsupervised ML | [Machine Learning Specialization, Andrew Ng (free to audit)](https://www.coursera.org/specializations/machine-learning-introduction); [StatQuest videos](https://www.youtube.com/@statquest) | [An Introduction to Statistical Learning with Python (free PDF)](https://www.statlearning.com/); Hands-On Machine Learning, 3rd ed. (Géron, paid) with its [free notebooks](https://github.com/ageron/handson-ml3) | [scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html); Kaggle Playground competitions |
| Time series and recommenders | [Forecasting: Principles and Practice (free online)](https://otexts.com/fpp3/) | [Prophet docs](https://facebook.github.io/prophet/) | Kaggle time-series and recommender datasets |
| Neural networks, CV and NLP | [Practical Deep Learning for Coders (fast.ai)](https://course.fast.ai/); [PyTorch tutorials](https://pytorch.org/tutorials/) | [Dive into Deep Learning (free)](https://d2l.ai/) | [Ultralytics YOLO docs](https://docs.ultralytics.com/); [Hugging Face NLP/LLM course](https://huggingface.co/learn) |
| MLOps | [Made With ML](https://madewithml.com/); [Full Stack Deep Learning](https://fullstackdeeplearning.com/) | Designing Machine Learning Systems (Chip Huyen, paid) | [MLflow docs](https://mlflow.org/docs/latest/index.html); FastAPI and Docker official tutorials |
| RAG, agents and multimodal | [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/); [Hugging Face Agents course](https://huggingface.co/learn) | AI Engineering (Chip Huyen, paid); Anthropic and OpenAI prompt-engineering guides | [LangGraph docs](https://langchain-ai.github.io/langgraph/); [n8n docs](https://docs.n8n.io/) |
| Fine-tuning, LLMOps and security | [Hugging Face PEFT docs](https://huggingface.co/docs/peft) | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/) | Fine-tune a small open model on Google Colab or Kaggle notebooks |
| DSA | [NeetCode roadmap and videos](https://neetcode.io/roadmap) | Striver’s A2Z DSA sheet (takeuforward.org) | LeetCode; weekly contests |
| Advanced ML and Deep Learning | [Karpathy: Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) | [Stanford CS231n](https://cs231n.stanford.edu/) and [CS224n](https://web.stanford.edu/class/cs224n/) notes | Rebuild GPT from scratch following Karpathy’s nanoGPT |
| Big Data | [Apache Spark docs](https://spark.apache.org/docs/latest/) | Learning Spark, 2nd ed. (O’Reilly, free PDF from Databricks) | Databricks free edition notebooks |
| Reinforcement Learning | [Hugging Face Deep RL course](https://huggingface.co/learn); David Silver’s RL lectures (YouTube) | [Sutton and Barto, Reinforcement Learning (free PDF)](http://incompleteideas.net/book/the-book-2nd.html) | [Gymnasium environments](https://gymnasium.farama.org/) |

If you buy only two books, make them Hands-On Machine Learning and AI Engineering: together they cover most of months 4–15.

## Portfolio projects

These ten projects mirror the brochure’s industry projects and case studies, using public datasets in place of company data. Search Kaggle for the dataset types named.

| Month | Project | Skills shown | Public data to use |
| --- | --- | --- | --- |
| 2 | Food delivery data exploration | pandas, SQL, visual storytelling | Zomato restaurants dataset on Kaggle |
| 5 | Delivery time prediction | Regression, gradient boosting, feature engineering | Food delivery time datasets on Kaggle |
| 5 | Fraud detection for digital payments | Imbalanced classification, anomaly detection, precision-recall | Credit card fraud or PaySim synthetic transactions |
| 6 | Retail market basket analysis | Association rules (Apriori), customer segmentation | Instacart orders or Online Retail II |
| 7 | Sports analytics: forecasting and recommendations | Time series, collaborative filtering | IPL ball-by-ball datasets |
| 9 | Real-time object detection for safety | CNNs, YOLO fine-tuning, inference speed | Open weapon or PPE detection sets on Roboflow Universe |
| 9 | Music recognition | Audio features, spectrograms, embeddings | GTZAN or Free Music Archive |
| 11 | Deploy one earlier model end to end | FastAPI, Docker, MLflow, CI, monitoring | Reuse the fraud or delivery-time model |
| 12–13 | Natural-language-to-SQL engine | RAG over a schema, query validation, safe execution | Spider or BIRD text-to-SQL benchmarks |
| 13–15 | Agentic test-script generator | Tool-using agents, code generation, evaluation | Your own repo’s test plans and code |

Pick three of these as showcase projects and polish them most: a deployed demo, a short write-up and clear evaluation numbers. Recruiters rarely read all ten.

## Replacing the program’s support

Self-study loses the program’s mentors, live doubt-solving, mock interviews and placement help, so build a substitute for each.

| Program feature | Self-study substitute |
| --- | --- |
| 1:1 mentorship | Ask one working ML engineer for a 30-minute call each quarter; LinkedIn and local meetups are good places to find them |
| Teaching assistants | Kaggle discussions, the Hugging Face Discord, r/learnmachinelearning, and an AI assistant for explanations |
| Peer group | A study partner or small group working through the same phase; weekly 30-minute check-in |
| AI mock interviews | Peer mock interviews on Pramp-style platforms from month 12; practise explaining each project aloud |
| Contests and certifications | LeetCode weekly contests; Kaggle competitions; optional cloud ML certificates (AWS, Google Cloud) |
| Placement assistance | Apply from month 14 with your three showcase projects; tailor your resume to AI Engineer and ML Engineer roles |

### Progress tracker

- [ ] Weeks 1–3: Python refresher and CLI tool on GitHub
- [ ] Months 1–2: Data Foundations and food delivery EDA
- [ ] Month 3: Maths for ML and gradient descent from scratch
- [ ] Months 4–5: Supervised learning, delivery-time and fraud projects
- [ ] Months 6–7: Unsupervised, time series, recommenders, retail and sports projects
- [ ] Months 7–9: Neural networks, CV and NLP, detection and music projects
- [ ] Months 10–11: MLOps and one model deployed end to end
- [ ] Months 12–13: RAG, agents and the NL-to-SQL engine
- [ ] Months 14–15: Multimodal, fine-tuning, LLMOps and the agentic test-script generator
- [ ] Months 3–15: DSA track (NeetCode 150 complete)
- [ ] Months 16–17: Advanced ML and Deep Learning
- [ ] Month 18: Big Data with Spark
- [ ] Month 19: Reinforcement Learning
