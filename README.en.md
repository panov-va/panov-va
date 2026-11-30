<div align="right">

[Русский](README.md) · **English**

</div>

# Vladimir Panov

**Team lead, architect and mentor · WebRTC, Node.js/TypeScript, Go, DevOps**

Writing software professionally since 2017; a network engineer before that. For the last seven years I have been building [livedigital](https://livedigital.space) (VLprojects),
a WebRTC video conferencing platform. I started on the first version of the product and now lead the core team and own the architecture:
media servers, signaling, call recording, SDKs, infrastructure and observability.

I measure first and build second: I don't start a change until it is clear what it will give and how to verify it.

[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?logo=telegram&logoColor=white)](https://t.me/panov_va)
[![Email](https://img.shields.io/badge/Email-D14836?logo=maildotru&logoColor=white)](mailto:panov.va@mail.ru)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vladimir-panov-a24851307/)

## 🎓 Mentor and teacher

I started teaching before I started programming, and I still do both:

- **Teaching degree.** A university degree in education and classroom experience before moving into software.
- **WorldSkills expert.** Certified expert: examined candidates in networking and programming.
- **Mentoring in the team.** Mentoring engineers since 2021: 1-on-1s, individual growth plans, a competency matrix and grades.
- **Talks.** Speaker at internal and external tech meetups.
- **Workshops and training.** I run workshops and training sessions for developers, QA and support: new tools, diagnostics, incident reviews.
- **Hiring.** I run engineering hiring for my team myself, so I know the interview from both sides of the table.

## 🤝 How I can help

Available in the evenings. As a mentor I am most useful in three situations, each of which I have been through myself:

**🔀 Moving into software from an adjacent job**
You are a network engineer, sysadmin, support specialist or teacher and want to write code for a living. I came into development from networking and teaching, so I know which parts of your background become an advantage and what you will have to learn.
- "I don't know where to start or what to learn first"
- "I'm studying on my own but can't tell if I'm ready for interviews"

**📈 From developer to team lead**
You are a strong engineer who has just been given a team, or is about to be. I grew from developer to team lead and project manager inside one product, and I do the hiring myself.
- "My first team: how do I run 1-on-1s, delegate, and stop doing everything myself"
- "I need to design a service and defend the decision in front of the team and the business"
- "How do I interview, and how do I decide whom to hire"

**📡 WebRTC and real-time systems**
You are building video calls, streaming or another service where latency and connection quality matter. Mentors in this area are rare, and I have spent seven years building such a platform: media servers, signaling, recording, diagnostics.
- "Calls drop for some users and we can't tell why"
- "We need to grow from dozens of participants to hundreds and thousands"
- "How do we measure call quality, and which metrics matter"

Besides mentoring:

| | |
|---|---|
| 🔍 **Reviews** | code, architecture, infrastructure and CI/CD, with concrete recommendations |
| 📚 **Teaching** | courses and classes on Node.js/TypeScript, Go, Kubernetes, monitoring, WebRTC |
| 🛠 **One-off work** | consulting and small projects: WebRTC, backend, observability, automation |

## 💼 Experience

**VLprojects · livedigital** — 2019 — present
Full-stack developer → team lead and architect of a WebRTC video conferencing platform

I joined as a developer and wrote the first version of the product. Today I own the platform architecture, the team and the technical strategy.

- **Signaling without WebSocket.** Worked out why participants were being dropped from calls on corporate networks, designed a move to HTTP and WebRTC data channels, and rolled it out to 100% of users in small iterations over a year. Measured result: the share of users with reconnects in a call fell 3–4 times.
- **Scale.** Used load tests to find the bottlenecks in the Web SDK and the frontend and removed them. The conference limit more than tripled, to 1000+ participants, and joining a large room went from 40+ seconds to 3.5.
- **Traffic savings.** Researched how frame aspect ratio affects traffic and the load on participants' devices. Based on the results, switched video to 4:3 and measured the effect: about 25% less traffic and encoding load.
- **Canary releases.** Built canary environments for the web app from scratch, with multi-canary support: several experiments run in parallel, each on its own share of the audience.
- **Observability.** Introduced SLIs/SLOs for the key scenarios: joining a room, chat, recording. Using these metrics the team found and fixed problems with join time and chat loading. Built a call diagnostics tool in Grafana and trained support and QA to use it.
- **AI-native operations.** Designed and rolled out a system for infrastructure monitoring and incident analysis built on LLM agents. It handles both infrastructure failures and customer reports.
- **Infrastructure.** Kubernetes and GitOps, deployment across several data centers, media servers that keep working on restricted networks.
- **Integrations.** Architecture of the SIP gateway and the on-premise delivery, a documentation portal for developers.
- **Team and management.** I lead a team of engineers and combine the roles of team lead and project manager. I take a whole epic and deliver it end to end: research, design doc, breakdown, release, measuring the result. I run hiring, 1-on-1s, growth plans and grades myself, and set up the release process and a single format for incident reviews.

**Rostelecom** — network engineer → developer

- **Networks.** Started as a network engineer: configuring and maintaining switches, including Cisco. That is where my understanding of how traffic actually flows comes from, and it still helps with WebRTC.
- **Automation.** Moved into development in 2017 and automated what I used to do by hand: switch management and reporting.
- **Tools for operations.** Wrote software for technical support and field crews — for people who work with the network every day.

## 🧭 How I work

- **A number first, then a decision.** Before starting, I state which metric should change and how to check it. If there is no answer, the task is not ready to start.
- **I take it to a measured result.** A task is done not after the release but when the effect shows up in the metrics.
- **I explain things so they can be repeated.** Design docs, incident reviews, training for neighbouring teams: a solution should outlive its author.

## 🧰 Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?logo=webrtc&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?logo=clickhouse&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Temporal](https://img.shields.io/badge/Temporal-000000?logo=temporal&logoColor=white)

## 🚀 Projects

- [healthpage](https://github.com/panov-va/healthpage) — a status page service: components, incidents, scheduled maintenance, subscriptions by email, Telegram and webhook · Go, React, Next.js, PostgreSQL, RabbitMQ
- [esp-ambilight](https://github.com/panov-va/esp-ambilight) — ambient TV backlight on ESP32: eight TCS34725 colour sensors behind an I2C multiplexer · C++

## 📊 GitHub

Seven years in the company's private repositories: 5700+ commits, 1700+ pull requests and 1600+ reviews.

<img src="/github-metrics.svg" alt="GitHub metrics" width="100%">
