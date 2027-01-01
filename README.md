<img src="./assets/floor-plan.svg" width="100%" alt="A floor plan where every room is one of Durgesh Kumar's projects: 1 Library, Aithro. 2 Drafting room, Homedraft. 3 Observatory, BlindSpot. 4 Phone booth, SpeakYield. 5 Courtyard, Megalith. 6 Materials lab, Cradle. 7 Writing room, a Hindi novel. 8 Gift desk, Lifafa.">

# Hi, I'm Durgesh

I study civil engineering at IIT Kharagpur, and I build software. I started coding in May 2024. Since then I've co-founded a startup, joined another as its founding engineer intern, and built a phone line that tells farmers crop prices in Hindi.

The drawing above is my work as a house. Yellow dots mark the rooms I'm in now.

| | Room | Project | What happens there |
|:-:|:--|:--|:--|
| 1 | Library | [**Aithro**](https://aithro.in/products) | My startup. Students book study seats on Padhloo, and library owners run their spaces on Studoo. |
| 2 | Drafting room | **Homedraft** | AI home design: plot details in, measured floor plans and a walkable 3D home out. |
| 3 | Observatory | [**BlindSpot**](https://github.com/ShubAce/BlindSpot) | Finds crop fires in Punjab and Haryana that satellite alerts miss. |
| 4 | Phone booth | [**SpeakYield**](https://github.com/1mansri/speakyield-v2) · [live](https://speakyield-v2.vercel.app) | Farmers in Bihar call and hear live mandi prices and buyer offers. No app, no typing, no reading. |
| 5 | Courtyard | [**Megalith**](https://megalith.co.in) | The website of IIT Kharagpur's civil engineering fest. |
| 6 | Materials lab | [**Cradle**](https://github.com/1mansri/CarbonKhata) | Calculates the carbon in a building's materials from Indian data, and shows its working. |
| 7 | Writing room | *Aman Sri: Beyond the Love* | A novel I wrote in Hindi. |
| 8 | Gift desk | [**Lifafa**](https://github.com/1mansri/lifafa) · [live](https://lifafa-sable.vercel.app) | A wedding gift register you speak to: "Sharma ji, Kanpur wale, gyarah sau ek." |

## Problems I liked solving

- **Two students, one seat.** On Aithro, a Redis lock holds a seat for five minutes, and the booking checks the seat again before it saves.
- **A voice agent that can't make up a price.** SpeakYield only says prices that came from a tool, and a transcript check flags any number without a source. It saves nothing until the farmer says yes.
- **An AI that gets its numbers checked.** BlindSpot's Gemini agent has 11 tools, and every figure it writes is compared with what they returned. 873 of 874 matched.
- **Plots that aren't rectangles.** Homedraft's plan engine takes plots with four unequal sides and makes the dimensions add up. The plot line in the drawing above is one.
- **One message, every player at once.** I moved a live quiz from Django Channels to Centrifugo. Each broadcast is now one publish instead of one write per player, on a system meant for 1,000+ of them.

## Work you won't see on my profile

Much of my code is in private or team repositories:

- **Homedraft**, founding engineer intern, since October 2026. Plan engine, APIs, and delivery by email and WhatsApp. TypeScript, Next.js, Fastify, PostgreSQL, AWS.
- **Neosophical Labs**, full-stack intern, summer 2026. A multiplayer quiz with live leaderboards. Django, React, Redis, Celery, Centrifugo.
- **Megalith**, web team since 2024. I built registration and payments for 2025, led four developers on the 2026 site, and now guide the 2027 team.
- **BlindSpot**, in a team of three. I worked on the satellite data pipeline, the live map and the Gemini agent.
- **A clinic management app**, 2025. Subscription billing with Razorpay, user roles and Docker.

## Awards

- 2nd place, FORGE '26 Gen AI Hackathon, among teams from 89 colleges, for BlindSpot
- Deep Tech award, IIT Kharagpur Platinum Jubilee Innovation Challenge 2026, for Aithro
- Grand finale of Empresario 2026 and a SELF RISE grant, for see2see
- Top 500 of 5,000+ teams, India Runs on Voice 2026, for Lifafa

## Tools I reach for

**Web:** TypeScript, Next.js, React, Tailwind CSS, Node.js, Fastify, Django, FastAPI<br>
**Data:** PostgreSQL, PostGIS, MongoDB, Redis, Drizzle, Prisma<br>
**AI:** Gemini, Sarvam, function calling, RAG, voice agents<br>
**Running it:** AWS, Docker, GitHub Actions, Inngest, Sentry, PostHog

## Say hello

[LinkedIn](https://linkedin.com/in/durgesh-kumar-31b88a246) · [Email](mailto:kumardurgesh.web@gmail.com) · [Aithro](https://aithro.in)

I also make songs and lyric videos for a YouTube channel, Let's Listen, which has passed 550K views. And if you're wondering about my username, look at the title in room 7.
