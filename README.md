# Hi, I'm Rohan Kadam 👋

I'm in my final year of a B.Tech in Computer Science and Engineering at MGM University. I build web applications and search tools with Python and TypeScript. I'm looking for backend and full-stack internships or entry-level software engineering roles.

[LinkedIn](https://www.linkedin.com/in/rohan-kadam-343b82383/) · [CampusAI demo (3 min 24 sec)](https://github.com/rohan26-bit/CampusAI/releases/tag/v3.0.1) · [PROXIS live site](https://proxis.in) · [SOET Connect live portal](https://soet-connect.vercel.app/)

## Selected projects

### [CampusAI](https://github.com/rohan26-bit/CampusAI) · Search and Q&A for course materials

I built a local retrieval-augmented generation (RAG) app that lets students ask questions across PDFs, Word documents and slides. Each citation points back to the source page or slide.

- Combined BM25 keyword search with ChromaDB vector search and reranking. I used OCR for scanned pages and CLIP for diagrams.
- Enforced document access rules in FastAPI and tested that students couldn't retrieve another user's private files.
- All 68 automated tests passed. I also [evaluated 30 questions](https://github.com/rohan26-bit/CampusAI/blob/main/EVALUATION_REPORT.md). On the 20 general questions, CampusAI cited the expected source for 17 of 17 answerable questions and declined all three with insufficient evidence.

*Python, FastAPI, Streamlit, ChromaDB, Ollama, Docker*

### [PROXIS Scientific Services](https://proxis.in) · Live web app and admin dashboard

I built and deployed a site where visitors can compare 16 services across five categories, estimate fees and submit enquiries. The owner can review requests, change prices and publish updates from the dashboard.

I designed the app to save each enquiry before sending an email notification. If email delivery fails, the request is still visible in the dashboard. I ran 31 live checks and handed over the dashboard and operating guide.

*Next.js, TypeScript, Cloudflare Workers, D1, Resend* · Source code is private

### [SOET Connect](https://github.com/rohan26-bit/SOET-Connect) · Final-year team project

Our team built an alumni portal for students, alumni and administrators at MGM University. I worked on the React interface, FastAPI validation and PostgreSQL event registration.

A student could open an event before the deadline and submit after it closed. I [moved the final eligibility and deadline checks into the database transaction](https://github.com/rohan26-bit/SOET-Connect/pull/118) so the portal can reject a late registration even if the form is still open.

*Next.js, React, TypeScript, FastAPI, Supabase PostgreSQL* · [Screenshots](https://github.com/rohan26-bit/SOET-Connect#screenshots)

### [BlockBazaar](https://github.com/rohan26-bit/blockbazaar) · Ethereum marketplace prototype

I extended a tutorial marketplace with product search, category filters and price sorting. I also [set up GitHub Actions](https://github.com/rohan26-bit/blockbazaar/pull/2) to test the Solidity contracts on a local Ganache network and build the React app on every pull request.

*React, JavaScript, Solidity, Web3.js, Truffle, Ganache* · [Screenshots](https://github.com/rohan26-bit/blockbazaar#screenshots)

## Skills and interests

- **Languages and frameworks** — Python, TypeScript, JavaScript, SQL, FastAPI, React, Next.js
- **Data and tooling** — PostgreSQL, Supabase, SQLite, Git, GitHub Actions, pytest, Docker
- **Currently studying** — Data structures and algorithms in Python, backend development and application security

## Campus activities

- PR & Innovation Head, College Cybersecurity Club. I helped organise a Capture the Flag competition and a cybersecurity bootcamp.
- Shortlisted at the university level for Smart India Hackathon 2025.
