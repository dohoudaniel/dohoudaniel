<div align="center">

# Daniel Favour Dohou

### Backend Software Engineer

**I design for what goes wrong.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

Based in Lagos (UTC+1), working remotely. Open to remote roles.

[![Portfolio](https://img.shields.io/badge/Portfolio-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dohoudanielfavour.me) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/dohoudanielfavour) [![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/DohouDaniel10) [![Blog](https://img.shields.io/badge/Blog-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://dohoudanielfavour.hashnode.dev) [![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dohoudanielfavour@gmail.com)

</div>

---

I build the backend of [Lune](https://lunehire.com), a hiring platform where people prove ability through proctored assessments instead of claiming it on a CV. I care most about the parts that only matter once real traffic arrives: the schema, the async pipelines, and what happens when a provider goes down.

<h2 align="center">Work</h2>

- **[Lune](https://lunehire.com)**: hiring built on verified evidence. Proctored assessments, portable Skill Passports, a gig marketplace with escrow, and hiring pipelines on one Django backend. Launched July 2026, 200+ users.
- **[Smart ATS](https://smart-ats.algorithmia-se.com)**: an AI career tool that reached 300+ job seekers on its own and now runs inside Lune as its CV builder and resume screening. The CV builder cannot invent facts: a deterministic parse overrides the model on anything checkable.
- **[Eventraka](https://eventraka.vercel.app)**: finds, deduplicates and enriches events from many sources instead of waiting for organisers to post them. Django, FastAPI, PostGIS, Meilisearch. Early access.
- **[JechSpace](https://jechspace.app)**: workspace booking with two-way Google Calendar sync. Concurrent bookings are resolved server-side with atomic locks. Third place at a hackathon.
- **[Vidannotate](https://github.com/dohoudaniel/vidannotate)**: a CLI that turns a video into a timestamped written record. Whisper transcribes locally and the transcript is given to the model as ground truth, so it quotes what was said.
- **[Spotter Fuel Route](https://github.com/dohoudaniel/spotter-backend-django)**: a US driving route with cost-optimal fuel stops from one external API call. Stations are geocoded offline at import, so the request path is in-memory NumPy.
- **[Telex Monitor](https://github.com/dohoudaniel/mysql-performance-monitor)**: reports MySQL health into a team's existing chat on a schedule, so there is no separate dashboard to open. FastAPI, MySQL, webhooks.
- **[RemoSphere](https://remosphere.onrender.com/swagger)**: a job board API with JWT auth, ownership-scoped deletes and public Swagger docs. Built during ALX ProDev Backend.

<h2 align="center">Tech stack</h2>

<div align="center">

<table>
  <tr>
    <td align="right"><b>Languages</b></td>
    <td align="center"><a href="https://www.python.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/python-colored.svg" width="40" height="40" alt="Python" title="Python" /></a></td>
    <td align="center"><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/javascript-colored.svg" width="40" height="40" alt="JavaScript" title="JavaScript" /></a></td>
    <td align="center"><a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/typescript-colored.svg" width="40" height="40" alt="TypeScript" title="TypeScript" /></a></td>
    <td align="center"><a href="https://docs.microsoft.com/en-us/cpp/?view=msvc-170" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/c-colored.svg" width="40" height="40" alt="C" title="C" /></a></td>
    <td align="center"><a href="https://developer.mozilla.org/en-US/docs/Glossary/HTML5" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/html5-colored.svg" width="40" height="40" alt="HTML5" title="HTML5" /></a></td>
    <td align="center"><a href="https://www.w3.org/TR/CSS/#css" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/css3-colored.svg" width="40" height="40" alt="CSS3" title="CSS3" /></a></td>
  </tr>
  <tr>
    <td align="right"><b>Backend</b></td>
    <td align="center"><a href="https://www.djangoproject.com/" target="_blank" rel="noreferrer"><img src="https://cdn.simpleicons.org/django/092E20/44B78B" width="40" height="40" alt="Django" title="Django / DRF" /></a></td>
    <td align="center"><a href="https://fastapi.tiangolo.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/fastapi-colored.svg" width="40" height="40" alt="FastAPI" title="FastAPI" /></a></td>
    <td align="center"><a href="https://nodejs.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/nodejs-colored.svg" width="40" height="40" alt="Node.js" title="Node.js" /></a></td>
    <td align="center"><a href="https://expressjs.com/" target="_blank" rel="noreferrer"><img src="https://cdn.simpleicons.org/express/000000/ffffff" width="40" height="40" alt="Express" title="Express" /></a></td>
    <td align="center"><img src="https://cdn.simpleicons.org/celery/37814A" width="40" height="40" alt="Celery" title="Celery / Celery Beat" /></td>
    <td align="center"><img src="https://cdn.simpleicons.org/swagger/85EA2D" width="40" height="40" alt="Swagger" title="Swagger / OpenAPI" /></td>
  </tr>
  <tr>
    <td align="right"><b>Data</b></td>
    <td align="center"><a href="https://www.postgresql.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/postgresql-colored.svg" width="40" height="40" alt="PostgreSQL" title="PostgreSQL · pgvector · PostGIS" /></a></td>
    <td align="center"><a href="https://www.mysql.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/mysql-colored.svg" width="40" height="40" alt="MySQL" title="MySQL" /></a></td>
    <td align="center"><a href="https://redis.io/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" width="40" height="40" alt="Redis" title="Redis" /></a></td>
    <td align="center"><a href="https://www.mongodb.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/mongodb-colored.svg" width="40" height="40" alt="MongoDB" title="MongoDB" /></a></td>
    <td align="center"><a href="https://supabase.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/supabase-colored.svg" width="40" height="40" alt="Supabase" title="Supabase" /></a></td>
    <td align="center"><img src="https://cdn.simpleicons.org/meilisearch/FF5CAA" width="40" height="40" alt="Meilisearch" title="Meilisearch" /></td>
  </tr>
  <tr>
    <td align="right"><b>AI &amp; ML</b></td>
    <td align="center"><img src="https://cdn.simpleicons.org/googlegemini/4285F4" width="40" height="40" alt="Google Gemini" title="Google Gemini · Vertex AI" /></td>
    <td align="center"><img src="https://cdn.jsdelivr.net/npm/simple-icons@latest/icons/openai.svg" width="40" height="40" alt="OpenAI" title="OpenAI" /></td>
    <td align="center"><img src="https://cdn.simpleicons.org/anthropic/D97706" width="40" height="40" alt="Claude AI" title="Anthropic / Claude" /></td>
    <td align="center"><img src="https://cdn.simpleicons.org/langchain/1C3C3C/7FC8A9" width="40" height="40" alt="LangChain" title="LangChain" /></td>
    <td align="center"><img src="https://cdn.simpleicons.org/huggingface/FFD21E" width="40" height="40" alt="Hugging Face" title="Hugging Face" /></td>
  </tr>
  <tr>
    <td align="right"><b>Frontend</b></td>
    <td align="center"><a href="https://reactjs.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/react-colored.svg" width="40" height="40" alt="React" title="React" /></a></td>
    <td align="center"><a href="https://nextjs.org/" target="_blank" rel="noreferrer"><img src="https://cdn.simpleicons.org/nextdotjs/000000/ffffff" width="40" height="40" alt="Next.js" title="Next.js" /></a></td>
    <td align="center"><a href="https://tailwindcss.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/tailwindcss-colored.svg" width="40" height="40" alt="Tailwind CSS" title="Tailwind CSS" /></a></td>
    <td align="center"><a href="https://vitejs.dev/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/vite-colored.svg" width="40" height="40" alt="Vite" title="Vite" /></a></td>
    <td align="center"><a href="https://www.framer.com/motion/" target="_blank" rel="noreferrer"><img src="https://cdn.simpleicons.org/framer/0055FF" width="40" height="40" alt="Framer Motion" title="Framer Motion" /></a></td>
    <td align="center"><img src="https://cdn.simpleicons.org/shadcnui/000000/ffffff" width="40" height="40" alt="shadcn/ui" title="shadcn/ui" /></td>
  </tr>
  <tr>
    <td align="right"><b>Infra &amp; Tools</b></td>
    <td align="center"><a href="https://www.docker.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/docker-colored.svg" width="40" height="40" alt="Docker" title="Docker · Compose" /></a></td>
    <td align="center"><a href="https://aws.amazon.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/aws-colored.svg" width="40" height="40" alt="AWS" title="AWS" /></a></td>
    <td align="center"><img src="https://cdn.simpleicons.org/nginx/009639" width="40" height="40" alt="Nginx" title="Nginx" /></td>
    <td align="center"><img src="https://cdn.simpleicons.org/render/000000/ffffff" width="40" height="40" alt="Render" title="Render" /></td>
    <td align="center"><a href="https://git-scm.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/git-colored.svg" width="40" height="40" alt="Git" title="Git" /></a></td>
    <td align="center"><a href="https://www.linux.org" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/linux-colored.svg" width="40" height="40" alt="Linux" title="Linux" /></a></td>
    <td align="center"><img src="https://cdn.simpleicons.org/pytest/0A9EDC" width="40" height="40" alt="pytest" title="pytest" /></td>
  </tr>
</table>

</div>

<h2 align="center">How I build</h2>

- Four AI providers sit behind circuit breakers, with a separate chain for embeddings, because vectors from different models are not comparable and mixing them quietly corrupts retrieval.
- A subscription downgrade cancels at the payment provider first and aborts if that is not confirmed. The earlier path reported success while the card kept being charged.
- Every AI path has a deterministic fallback. If all providers are down, the request still returns a structured result instead of a 500.

<h2 align="center">Open source and community</h2>

I contributed to the [Fedora Project](https://fedoraproject.org) during the Outreachy May 2026 contribution phase, working on Ramalama's RAG pipeline. I was not selected for the internship; the contributions are in the public issue threads.

I founded [Algorithmia SE](https://www.algorithmia-se.com/), which began as an ALX study group and is now a 1,000+ member open source engineering community. Smart ATS started there.

<div align="center">

[![Outreachy portfolio](https://img.shields.io/badge/Outreachy_portfolio-9333EA?style=flat-square&logo=fedora&logoColor=white)](https://dohoudanielfavour.me/outreachy) [![Algorithmia SE](https://img.shields.io/badge/Algorithmia_SE-F97316?style=flat-square&logo=googlechrome&logoColor=white)](https://www.algorithmia-se.com/) [![GitHub](https://img.shields.io/badge/GitHub-Algorithmia--SE-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Algorithmia-SE)

</div>

<h2 align="center">In numbers</h2>

<div align="center">

![Products live](https://img.shields.io/badge/Products_live-4-3B82F6?style=for-the-badge) ![Users served](https://img.shields.io/badge/Users_served-500%2B-10B981?style=for-the-badge) ![Community members](https://img.shields.io/badge/Community_members-1%2C000%2B-F97316?style=for-the-badge) ![Learners managed](https://img.shields.io/badge/Learners_managed-4%2C000%2B-9333EA?style=for-the-badge) ![CSAT score](https://img.shields.io/badge/CSAT_score-8.76-EAB308?style=for-the-badge) ![Builds shipped](https://img.shields.io/badge/Builds_shipped-25%2B-EF4444?style=for-the-badge)

</div>

<h2 align="center">Writing</h2>

- [ALX SE: Landing Your First Job In Tech](https://studentsofalxse.hashnode.dev/alx-se-landing-your-first-job-in-tech)
- [Building A Startup As A Software Engineer, Insights from Julien Barbier](https://studentsofalxse.hashnode.dev/julien-barbier-building-a-startup-as-an-swe)
- [Building Side Projects: The Secret to Long-Term Success in Tech](https://studentsofalxse.hashnode.dev/julien-barbier-alxse-building-side-projects)
- [A Yearlong Odyssey: #365DaysOfSoftwareEngineering](https://dohoudanielfavour.hashnode.dev/a-yearlong-odyssey-365daysofsoftwareengineering)
- [What Happens When You Type 'www.google.com' and Press Enter?](https://medium.com/@dohoudanielfavour/what-happens-when-you-type-www-google-com-in-your-web-browser-and-press-enter-b4ded1b99b90)

<h2 align="center">Recognition</h2>

- **ALX SE Superman**, ALX Africa, 2022 to present
- **[This Day Live](https://www.thisdaylive.com/2023/11/21/from-a-shy-rookie-to-a-tech-leader-the-story-of-daniel-dohou/)**: "From A Shy Rookie to A Tech Leader: The Story of Daniel Dohou"
- **[Faces of ALX SE](https://www.facesofalxse.com/p/daniel-dohou-the-community-building)**: "Daniel Dohou: The Community Building Maestro"
- **[ALX Nigeria #MyALXStory](https://www.instagram.com/reel/DPEO4l-DDXp/)**: "It's a whole movie!" is how ALX Nigeria described my time with them

<h2 align="center">GitHub activity</h2>

<div align="center">
  <img height="180em" src="https://github-readme-stats-eight-theta.vercel.app/api?username=dohoudaniel&show_icons=true&theme=algolia&include_all_commits=true&count_private=true" alt="GitHub stats"/>
  <img height="180em" src="https://github-readme-stats-eight-theta.vercel.app/api/top-langs/?username=dohoudaniel&layout=compact&langs_count=8&theme=algolia" alt="Most used languages"/>
</div>

<div align="center">
  <img src="https://ghchart.rshah.org/3B82F6/dohoudaniel" width="100%" alt="Daniel Favour Dohou's GitHub contribution graph for the last year"/>
</div>

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=dohoudaniel&label=Profile%20Views&style=for-the-badge&color=3B82F6" alt="Profile views"/>
</div>

<h2 align="center">Connect With Me</h2>

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-3B82F6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dohoudanielfavour.me) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/dohoudanielfavour) [![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/DohouDaniel10) [![Blog](https://img.shields.io/badge/Blog-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://dohoudanielfavour.hashnode.dev) [![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dohoudanielfavour@gmail.com)

</div>

---

<div align="center">
  <sub>A Beautiful Mind 🌼 · Lagos, Nigeria</sub>
</div>
