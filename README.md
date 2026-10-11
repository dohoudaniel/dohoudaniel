# Daniel Favour Dohou

Backend software engineer. Python, Django, PostgreSQL, Celery, Redis, Docker.

**I design for what goes wrong.**

I build the backend of [Lune](https://lunehire.com), a hiring platform where people prove ability through proctored assessments instead of claiming it on a CV. I care most about the parts that only matter once real traffic arrives: the schema, the async pipelines, and what happens when a provider goes down.

Based in Lagos (UTC+1), working remotely. Open to remote roles.

## Work

- **[Lune](https://lunehire.com)**: hiring built on verified evidence. Proctored assessments, portable Skill Passports, a gig marketplace with escrow, and hiring pipelines on one Django backend. Launched July 2026, 200+ users.
- **[Smart ATS](https://smart-ats.algorithmia-se.com)**: an AI career tool that reached 300+ job seekers on its own and now runs inside Lune as its CV builder and resume screening. The CV builder cannot invent facts: a deterministic parse overrides the model on anything checkable.
- **[Eventraka](https://eventraka.vercel.app)**: finds, deduplicates and enriches events from many sources instead of waiting for organisers to post them. Django, FastAPI, PostGIS, Meilisearch. Early access.
- **[JechSpace](https://jechspace.app)**: workspace booking with two-way Google Calendar sync. Concurrent bookings are resolved server-side with atomic locks. Third place at a hackathon.
- **[Vidannotate](https://github.com/dohoudaniel/vidannotate)**: a CLI that turns a video into a timestamped written record. Whisper transcribes locally and the transcript is given to the model as ground truth, so it quotes what was said.
- **[Spotter Fuel Route](https://github.com/dohoudaniel/spotter-backend-django)**: a US driving route with cost-optimal fuel stops from one external API call. Stations are geocoded offline at import, so the request path is in-memory NumPy.
- **[Telex Monitor](https://github.com/dohoudaniel/mysql-performance-monitor)**: reports MySQL health into a team's existing chat on a schedule, so there is no separate dashboard to open. FastAPI, MySQL, webhooks.
- **[RemoSphere](https://remosphere.onrender.com/swagger)**: a job board API with JWT auth, ownership-scoped deletes and public Swagger docs. Built during ALX ProDev Backend.

## How I build

- Four AI providers sit behind circuit breakers, with a separate chain for embeddings, because vectors from different models are not comparable and mixing them quietly corrupts retrieval.
- A subscription downgrade cancels at the payment provider first and aborts if that is not confirmed. The earlier path reported success while the card kept being charged.
- Every AI path has a deterministic fallback. If all providers are down, the request still returns a structured result instead of a 500.

## Open source and community

I contributed to the [Fedora Project](https://fedoraproject.org) during the Outreachy May 2026 contribution phase, working on Ramalama's RAG pipeline. I was not selected for the internship; the contributions are in the public issue threads. [Details](https://dohoudanielfavour.me/outreachy).

I founded [Algorithmia SE](https://www.algorithmia-se.com/), which began as an ALX study group and is now a 1,000+ member open source engineering community. Smart ATS started there.

## In numbers

| 4 | 500+ | 1,000+ | 4,000+ | 8.76 | 25+ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Products live | Users served | Community members | Learners managed | CSAT score | Builds shipped |

## Writing

- [ALX SE: Landing Your First Job In Tech](https://studentsofalxse.hashnode.dev/alx-se-landing-your-first-job-in-tech)
- [Building A Startup As A Software Engineer, Insights from Julien Barbier](https://studentsofalxse.hashnode.dev/julien-barbier-building-a-startup-as-an-swe)
- [Building Side Projects: The Secret to Long-Term Success in Tech](https://studentsofalxse.hashnode.dev/julien-barbier-alxse-building-side-projects)
- [A Yearlong Odyssey: #365DaysOfSoftwareEngineering](https://dohoudanielfavour.hashnode.dev/a-yearlong-odyssey-365daysofsoftwareengineering)
- [What Happens When You Type 'www.google.com' and Press Enter?](https://medium.com/@dohoudanielfavour/what-happens-when-you-type-www-google-com-in-your-web-browser-and-press-enter-b4ded1b99b90)

## Recognition

- **ALX SE Superman**, ALX Africa, 2022 to present
- **[This Day Live](https://www.thisdaylive.com/2023/11/21/from-a-shy-rookie-to-a-tech-leader-the-story-of-daniel-dohou/)**: "From A Shy Rookie to A Tech Leader: The Story of Daniel Dohou"
- **[Faces of ALX SE](https://www.facesofalxse.com/p/daniel-dohou-the-community-building)**: "Daniel Dohou: The Community Building Maestro"
- **[ALX Nigeria #MyALXStory](https://www.instagram.com/reel/DPEO4l-DDXp/)**: "It's a whole movie!" is how ALX Nigeria described my time with them

## GitHub Activity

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

## Connect With Me

[Portfolio](https://dohoudanielfavour.me) · [LinkedIn](https://linkedin.com/in/dohoudanielfavour) · [X](https://x.com/DohouDaniel10) · [Blog](https://dohoudanielfavour.hashnode.dev) · [Email](mailto:dohoudanielfavour@gmail.com)

---

<div align="center">
  <sub>A Beautiful Mind · Lagos, Nigeria</sub>
</div>
