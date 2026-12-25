# LabOps Guardian

**[Open the live 3D demo](https://zukhriddingit.github.io/LabOps/)** · [Run locally](#run-locally) · [API Endpoints](shared/api_contract.md)

LabOps Guardian is a voice and text assistant for wet labs. Researchers can track samples, find supplies, and check local procedures while their hands are busy. A 3D dashboard shows where samples are and how long they’ve been on the bench.

[![Watch the opening of the LabOps Guardian tour][tour]](https://zukhriddingit.github.io/LabOps/)

## Try the demo

Choose **Run Demo** in the lower-left corner for a guided tour. The story follows sample **C17** through a shift.

1. **Cold storage.** Moving C17 from Freezer B to Bench 2 starts a 20-minute timer on the accelerated demo clock.
2. **At the bench.** Guardian checks a reagent calculation and locates 15 mL tubes. The inventory card shows how confident the system is about the count.
3. **Escalation.** Guardian warns at 18 minutes and drafts a message for human approval at 20 minutes. The tour ends with C17 in backup storage.

The demo uses simulated sensor data. A shelf count inferred by the simulator and a count confirmed by a person have different source labels. The [API contract](shared/api_contract.md) describes how the system records source and confidence.

## Run locally

For the 3D interface alone, install Node.js and npm, then run these commands from the repository root.

```bash
cd web_demo
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). The interface uses mock data when the backend is offline.

### Connect the backend and voice gateway

With Docker Compose installed, open a second terminal at the repository root. Copy the environment template if you don’t already have a local configuration.

```bash
cp -n .env.example .env
```

Add your provider keys to `.env` for the AI and speech features, then start the services.

```bash
docker compose up --build
```

The [FastAPI docs](http://localhost:8000/docs) list the available endpoints. The voice gateway listens on port `8010`. The web app forwards chat requests to `/api/chat` on the backend by default.

## Project guide

| Component | What it does |
| --- | --- |
| [Web demo](web_demo/) | Renders the lab with Next.js and React Three Fiber and displays timers, inventory, and alerts. |
| [LabOps API](labops_api/) | Stores sample events, checks calculations, retrieves local SOPs, and prepares shift handoffs. |
| [Voice gateway](voice_gateway/) | Connects speech recognition and text-to-speech services. |
| [Voice client](voice_client/) | Provides a separate interface for voice conversations. |
| [Rasa bot](rasa_bot/) | Defines conversation flows and custom actions. |
| [Starter](starter/) | Contains the original coworker scaffolding and demo scripts. |

Built for the Rasa Always-On AI Coworker Hackathon at Boston Tech Week 2026, using the [Rasa starter](https://github.com/RasaHQ/rasa-bos-hackathon-2026). Licensed under [MIT](LICENSE).

[tour]: ./assets/labops-tour.gif

<p align="right">Built with teammates Zukhriddin and Tvisha</p>
