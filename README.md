<h1 align="center">Hey, I'm Vikas 👋</h1>

<p align="center">
  I build AI that has to work on a Monday morning, not just in the demo.
</p>

<p align="center">
  <a href="https://vkarjigi-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/vikasrkarjigi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="mailto:vikasravikarjigi26@gmail.com"><img src="https://img.shields.io/badge/Say_hi-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

### The short version

I've spent a little over three years writing software that other people depend on. It started at Boeing, where I built backend services and a search tool that engineers used every day. Since then I've built AI agents at two startups, trained models on a GPU cluster at Illinois Tech, and most recently wrapped up a contract at OpenAI working with robot sensor data. Today I'm an AI Engineer at PerkFlow.

One thing I've learned along the way: an AI system is only as good as the way you test it. So before I trust what a model says, I build the eval set and the guardrails around it.

Also, OpsLens, the project I built for the **Anthropic Claude Builders Hackathon 2026**, took **first place**. I'm still pretty happy about that one.

### How I got here

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'fontSize': '15px',
  'cScale0': '#6366F1', 'cScaleLabel0': '#FFFFFF',
  'cScale1': '#0EA5E9', 'cScaleLabel1': '#FFFFFF',
  'cScale2': '#10B981', 'cScaleLabel2': '#FFFFFF',
  'cScale3': '#F59E0B', 'cScaleLabel3': '#1F2937',
  'cScale4': '#F43F5E', 'cScaleLabel4': '#FFFFFF'
}}}%%
timeline
    section 🎓 Bengaluru
        2018 to 2022 : B.E. in Electronics and Communication at RV College of Engineering
    section ✈️ Boeing
        2022 to 2024 : Software Engineer building backend services and search for engineers
    section 🏙️ Chicago
        2024 : Moved to Chicago for a Master's in Data Science at Illinois Tech
        2025 : Machine Learning Engineer at Illinois Tech
             : AI Engineer at Souloxy
    section 🏆 Big year
        2026 : Joined PerkFlow as an AI Engineer
             : First place at the Anthropic Claude Builders Hackathon
             : Graduated with a 4.0 GPA
             : Data Specialist contract at OpenAI, Aug to Nov
    section 🚀 Now
        Today : AI Engineer at PerkFlow
```

### Hiring? Pick the role you're filling 👇

<details>
<summary><b>🤖 AI Engineer</b></summary>
<br/>

- At **PerkFlow** I led three engineers to ship a Slack agent that answers questions from live company data. We tested it on 403 real questions, and 97% of its answers were grounded in the company's own data.
- At **Souloxy** I built a clinical assistant over 8,000 medical guidelines. Clinicians used to spend about 8 minutes finding an answer. With the assistant it took 3.2.
- A second agent in that assistant checks every answer against its sources before anyone sees it. That cut hallucinations by 72%.
- I self hosted Gemma 4 with vLLM on Modal GPUs behind an OpenAI compatible API, so the team could run agent jobs on our own model. Internal AI usage went up 38%.

</details>

<details>
<summary><b>📊 Data Scientist</b></summary>
<br/>

- I ran the A/B test for a new recommendation ranking model at PerkFlow. The guardrail metrics, sample size and significance bar were all set before launch. Feature adoption went up 18%, and top 10 acceptance went up 21%.
- At Illinois Tech I built forecasting models that use Mistral and Llama embeddings as features. Across 25 walk forward windows they beat LSTM baselines by 35%.
- I ran 300 Optuna trials tracked in MLflow, which made experiments 61% faster.

</details>

<details>
<summary><b>🛠️ Forward Deployed Engineer</b></summary>
<br/>

Most of my work starts with someone else's messy data and a real problem: clinical guidelines at Souloxy, robot sensor data at OpenAI, maintenance documents at Boeing.

- At **OpenAI** I wrote Python validation tooling on S3 for robot sensor data across 20+ collection sessions a week. Session retakes dropped by 15%.
- I also built a TypeScript review app where an LLM flags protocol slips and odd sensor readings before a human signs off. Manual QA time dropped by 25%.
- At **Boeing** I built a semantic search tool over 20K+ engineering documents. For 200+ engineers, finding a maintenance procedure went from 15 minutes to under one.

</details>

<details>
<summary><b>🤝 Solutions Engineer</b></summary>
<br/>

- At PerkFlow I built an insights service on FastAPI with Azure OpenAI and Perplexity Sonar. It returns structured JSON with a source for every claim, and 75% of its 350 production recommendations were grounded in their citations.
- At Boeing I packaged model evaluation and deployment into one shared framework. Five teams across three programs picked it up, and it saves about $60K a year.
- I've mentored engineers and graduate students, and I like explaining how a system works to people who will have to live with it.

</details>

<details>
<summary><b>💻 Software Engineer</b></summary>
<br/>

- At Boeing I owned 20+ FastAPI endpoints that served 6 internal apps, about 15K requests a day at 200 ms p95 and 99.9% uptime.
- I moved a legacy batch reporting job off two on prem servers into containerized Python on AWS. It runs 85% faster and saves $40K a year.
- I set up GitLab CI/CD that took releases from 2 days to 30 minutes, with 85% test coverage.
- At Illinois Tech I scaled training to four V100 GPUs with PyTorch DDP and cut training time by 62%.

</details>

### Things I've built

**OpsLens MCP** 🏆 · *First place, Anthropic Claude Builders Hackathon 2026*<br/>
Five agents work together to find out why a piece of industrial equipment failed. They can only touch the outside world through a safety gateway written in plain Python, so the model can never talk its way past a safety rule.<br/>
[Live demo](https://opslens-mcp.vercel.app) · [Code](https://github.com/vikasrkarjigi/opslens-mcp)

**Agentic Code Review Pipeline**<br/>
A pull request reviewer built with LangGraph and MCP. It runs static analysis, searches past issues, and caught 68% of bugs across 200 real PRs. Each review takes under 45 seconds and costs about four cents.

**Side projects you can poke around in**

| Repo | What it is |
| --- | --- |
| [hindsight](https://github.com/vikasrkarjigi/hindsight) | Your team's engineering history (commits, PRs, postmortems) as an MCP tool your AI agent can call in the middle of a task |
| [sunset](https://github.com/vikasrkarjigi/sunset) | An agent that rewrites legacy scripts and then proves the rewrite matches the original, byte for byte |
| [latenseer-uq-research](https://github.com/vikasrkarjigi/latenseer-uq-research) | Research on how well a latency prediction model's confidence holds up when its assumptions go wrong |

### Trophy shelf 🏆

| | |
| --- | --- |
| 🥇 | **First Place, Best Overall** at the Anthropic Claude Builders Hackathon 2026 (Illinois Tech) |
| 🥈 | **Second Place** at HackWithChicago 3.0, hosted at Microsoft Chicago, out of 15 teams in 8 hours. The theme was thoughtful agents for better healthcare |
| 🎓 | **Academic Excellence Award** from the Department of Applied Mathematics and Computer Science, Illinois Tech |
| 🧑‍🏫 | **Outstanding Teaching Assistant Award**, five times in a row, Illinois Tech |
| 🔑 | Inducted into **Upsilon Pi Epsilon**, the international honor society for computing |

### My toolbox

```python
vikas = {
    "languages":    ["Python", "TypeScript", "SQL", "Java"],
    "agents":       ["LangGraph", "LangChain", "MCP", "tool calling", "RAG", "evals", "guardrails"],
    "models":       ["OpenAI", "Claude", "Azure OpenAI", "Gemini", "vLLM", "Hugging Face", "PyTorch"],
    "backend":      ["FastAPI", "Node.js", "Next.js", "React", "PostgreSQL", "Pinecone"],
    "infra":        ["AWS", "Docker", "Kubernetes", "Modal", "GitHub Actions", "MLflow", "Airflow"],
    "education":    ["M.A.S. Data Science, Illinois Tech (4.0)", "B.E. Electronics and Communication, RVCE"],
    "off_the_clock": ["chess", "guitar"],
}
```

### Let's talk

I'm looking for roles as an **AI Engineer, Data Scientist, Forward Deployed Engineer, Solutions Engineer, or Software Engineer**. If you're hiring for one of those, or you're working on something hard with AI and want another pair of hands, send me an [email](mailto:vikasravikarjigi26@gmail.com). That's the fastest way to reach me, and I'm happy to relocate.
