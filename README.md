# Hi, I'm Raj Diwate 👋

Software Development Engineer building **AI agents** and **full-stack products**, plus **DeFi smart contracts**. Associate Systems Engineer at **Syvora**, based in Indore, Madhya Pradesh, India.

[Portfolio](https://portfolio-three-rho-tycixpqa7j.vercel.app) · [LinkedIn](https://www.linkedin.com/in/rajdiwate) · [LeetCode](https://leetcode.com/u/rajdiwate786) · [rajdiwate03@gmail.com](mailto:rajdiwate03@gmail.com)

## What I'm working on

- **Backend APIs**, including an authenticated MCP server that gives AI agents read-only access to code repositories and on-chain data.
- **Indexers** for on-chain data.
- **Developer bots**: an autonomous bot that turns chat requests into pull requests, with a state machine driving headless Claude Code workers that plan, code and test each task within cost and time caps; and a community Q&A agent (Claude Agent SDK) where a second model reviews every answer before it is sent.
- **Solidity contracts** for a DeFi protocol: 20+ contracts across vaults, oracles and hubs, tested with Foundry and Hardhat and monitored with Tenderly.

Before Syvora, I owned the complete application at **The Meask**: React apps end to end, Node.js microservices, and a move from EC2 to AWS Lambda and CloudFront that cut operational costs and deployment failures by 90%+.

## Featured projects

| Project | What it is | Stack |
|---|---|---|
| [QuickApply](https://github.com/Rajdiwate/Quick-Apply) | A Chrome extension for job hunting. It fills the application form on screen from a profile written once, with every value shown for review, and drafts recruiter emails from a LinkedIn post using a fixed template, then sends them through Gmail with the resume attached. Claude fills only the blanks; the resume never leaves the browser. | TypeScript, Chrome MV3, Claude API, Gmail API, esbuild, Vitest |
| [Chatify](https://github.com/Rajdiwate/Chatify) | Real-time 1-to-1 and group chat on microservices. Messages go through Kafka into PostgreSQL in batches, and failed inserts are retried, so none are lost. | React, Node.js, Socket.io, Redis, Kafka, PostgreSQL, Prisma |
| [CodeDeployr](https://github.com/Rajdiwate/CodeDeployr) | A deployment platform for React and static sites. Builds are queued through Kafka and each one runs in a sandboxed Docker container. | TypeScript, Next.js, Kafka, Docker |
| [ShopNest](https://github.com/Rajdiwate/ShopNest) · [Live](https://client-zeta-ten-91.vercel.app) | An online store with a cart, checkout through Razorpay or cash on delivery, and an admin area. The server prices every order and checks each payment's signature, so the browser can't change what it pays. | React, TypeScript, Redux Toolkit, Node.js, Express, MongoDB, Razorpay |

## Tech

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,python,solidity,nodejs,express,react,nextjs,tailwind,postgres,redis,kafka,docker,kubernetes,aws,githubactions&perline=8" alt="TypeScript, JavaScript, Python, Solidity, Node.js, Express, React, Next.js, Tailwind CSS, PostgreSQL, Redis, Kafka, Docker, Kubernetes, AWS, GitHub Actions" />
</p>

**AI and agents:** Claude Code, Claude Agent SDK, MCP servers, agent orchestration, LLM benchmarking and evals.

**Also:** 250+ LeetCode problems solved, with a 78-day streak.
