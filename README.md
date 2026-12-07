# Hi, I'm **Jimmy Peng**

**Robotics Software & Machine Learning Engineer**

[Website](https://pengwz.info) · [GitHub](https://github.com/Miraclove) · [LinkedIn](https://www.linkedin.com/in/weizhi-peng-uk/) · Email: jimpeng98@gmail.com · Ontario, Canada

---

## 🤖 Current Work at Human Computer Lab

In Toronto, I train and fine-tune perception–action models for robots and design the onboard software architecture for sensing, behavior, and motion control.

* **Robot learning and data** — I build and clean versioned multimodal datasets, including sensor synchronization and calibration. My model work spans vision-language-action (VLA), diffusion, and world models.
* **Simulation and on-robot evaluation** — I use MuJoCo and Isaac Lab for robot simulation and reinforcement learning experiments. I compare offline metrics with robot behavior on physical hardware and assess inference latency, memory use, and throughput.
* **Robot software architecture and communication** — I define module boundaries and interface contracts and design message transport to bound latency and isolate faults. I build versioned deployments, health checks, and structured logging into the release workflow.
* **Motor control and motion** — I work on closed-loop motor control, including loop timing and jitter, forward models, and gravity modeling and compensation. I optimize animation curves for robot motion.

---

## 🚀 What I Do

* **LLM engineering & inference**: train, fine‑tune, quantize, and ship language models to production (PyTorch · DeepSpeed · vLLM).
* **Full‑stack product engineering**: React/Next.js front‑ends; **Django/DRF** & **FastAPI** back‑ends on Docker; Postgres/Redis; CI/CD.
* **AI application platforms**: REST/gRPC model services, VS Code extensions, and integrations that turn models into products.
* **Data & ML Ops**: reproducible pipelines, evaluation harnesses, and monitoring to make models useful, fast, and reliable.
* **Applied ML in finance**: transformer‑based time‑series forecasting and HFT‑oriented model integration.

## ✨ Highlights

* Led development of an internal **20B-parameter code-completion and chat model** at Shengqu Games and shipped a **VS Code extension**. [Work history](https://www.pengwz.info/)
* Cut distributed LLM training wall-clock time by roughly **60% on four A100 GPUs** using DeepSpeed ZeRO and Accelerate, with automated training and evaluation. [Work history](https://www.pengwz.info/)
* Productionized LLM APIs with **FastAPI on Docker**; deployed low‑latency serving with **vLLM**.
* Built **transformer/GPT/BERT** models for **high‑frequency trading**, integrated into real‑time systems and dashboards.

## 🧰 Tech Toolbox

**Full-stack, Python, Java, JavaScript/TypeScript, PyTorch, DeepSpeed, Accelerate, vLLM, FastAPI, Django/DRF, React/Next.js, Docker, Linux, SQL/PostgreSQL, Redis, CUDA (basics), pandas, Git, AWS/GCP, VS Code API**

### 🧱 Full‑Stack Quick Hits

* Frontend: React/Next.js, Tailwind; dashboards for model telemetry and admin.
* Backend: Django/DRF and FastAPI on Docker; auth/RBAC, rate limiting; CI/CD.
* Data: PostgreSQL, Redis; background jobs with Celery/RQ.
* **Java**: desktop apps & backend services; networking (sockets/NIO), concurrency; built a **Skype‑style IM(AIDA)** client in Java (login, friend list, messaging, file transfer).

---

## 🔧 Featured Projects

* **[DevAssistant](https://github.com/Miraclove/DevAssistant)** — API-aware code completion and developer assistance

  * Code completion and fine-tuned chat, with a **VS Code extension** for inline suggestions and API-aware Q&A.
  * Low‑latency serving (vLLM), REST backend (FastAPI/Docker), custom evaluation for accuracy/speed.
  * **React/Next.js dashboard** for prompt management, logs, and evaluation reports.

* **[Robot Emotion Recognition](https://www.pengwz.info/posts/robot-emotion-recognition/)** — A browser demo that uses ONNX inference on camera input to animate a virtual lamp in response to facial expressions.

* **miraclove.github.io** — Personal site & tech notes

  * Writing on LLM engineering, efficient training, and applied ML.

* **WUDictionary (C++)** — Lightweight Chinese↔English dictionary

* **AIDA(Skype‑style IM using Java)** — Desktop instant‑messaging client written in **Java**, similar to Skype; supports login, friend lists, real‑time messaging, and file transfer.

> Want a deep dive or demo video? Ping me — I’m happy to share architecture diagrams and benchmarks.

---

## 💼 Experience (selected)

* **Machine Learning Engineer Intern — Shengqu Games**

  * Trained and served an internal developer model for code completion and chat, and delivered a **VS Code extension** for real-time assistance.
  * Optimized distributed training (**DeepSpeed/Accelerate**, 4×A100), shipped **FastAPI** microservices on Docker, and built a **custom evaluator**.
  * Built internal **Django/DRF** admin services (jobs, metrics, auth) and a **React** dashboard for telemetry & A/B evals.

* **Quant ML Intern — BOC International (Fintech)**

  * Designed transformer‑based models for **market forecasting**; improved predictive accuracy and integrated into **HFT** systems.
  * Built **React** dashboards, Python/SQL data pipelines, and backtesting frameworks for model validation.
  * Exposed strategies and analytics via **Django/DRF** APIs for downstream tools.

---

## 📚 ML Systems Topics

* Long‑context inference; structured tool‑use and multi‑step planners.
* Cost control: quantized serving, distillation, cache hits; autoscaling.
* Data flywheel: feedback loops from production traces → eval datasets → fine‑tuning.
* UX patterns: streaming responses, inline edits, fallbacks, human‑in‑the‑loop review.

## 🏛️ Education

* **MSc, Artificial Intelligence — King’s College London**
* **BSc, Computer Science (First Class Honours) — University of Birmingham**

---

## 🤝 Open to

**Robot learning · robotics software · AI product engineering · LLM platform/inference · ML infra · quant ML/analytics · developer tooling**

If your team ships models that real users touch, I’d love to chat.

---

## 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Miraclove\&show_icons=true\&include_all_commits=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Miraclove\&layout=compact)

![Streak](https://github-readme-streak-stats.herokuapp.com/?user=Miraclove)

---

### How I Work

* **Measure first**: define task‑level metrics & benchmarks before training.
* **Ship small, iterate**: staged rollouts with tracing/monitoring; automate everything that repeats.
* **Make it fast**: profile → optimize kernels/IO → caching/quantization → scale‑out only when needed.

> *“Useful, reliable, fast — in that order.”*
