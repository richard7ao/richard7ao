# Jane Street - Key Talking Points

## Planda Portal (team of 4)
- Platform guiding property developers through UK planning submissions
- Helped build full pipeline: PDF generation, AI document classification, status tracking
- Integrated existing scraping service into real-time status layer with notifications
- Shared full-stack development across the entire application

## Planda Admin (sole owner)
- Internal dashboard used by operations managers and C-suite for analytics
- Rebuilt from scratch on dedicated EC2 as multi-service web app
- Stack: Next.js web, Node API, hold-detector, migration runner, Docker Compose
- nginx fronting web stack, Caddy auto-provisioning TLS for webhook endpoint
- Key decision: separating build from deploy
- GitHub Actions CI: per-service change detection via path diffing, Docker layer caching, ECR images tagged by commit SHA
- EC2 never compiles; pulls pre-built images and swaps containers
- nginx stays up during release, error_page rule serves maintenance page on 502/503/504

## Second-Order Tooling
- Personal rule: anything done twice taking 30+ seconds becomes a tool/script/shortcut
- Post-deploy concurrent warmup loop hitting every page (eliminates Next.js cold-start)
- Dedicated dev EC2 mirroring prod, fronted by Tailscale Serve
- Sandbox environment mocking Lambdas, SNS, SQS, Postgres
- Linear webhook -> GitHub Actions -> Claude Code container -> PR (agentic bugfix pipeline)
- Deploy: 10 min -> 5 min (parallel builds + change detection) -> 2 min (ECR)
- CI on small change: 10 min -> 30 seconds
- Maintenance window bounded by 2-minute deploy (nginx never drops)

## Hackathons
- 1st place: AI for the Real World Hack (Encord, OpenAI, Google DeepMind, ElevenLabs, Lovable)
  - CoWoS: MVP closed-loop AI agent for semiconductor packaging defect detection
- 2nd place: Imperial College x National MedTech Foundation Hackathon
  - PharmaBridge: full-stack B2B exchange for licensed pharmacy surplus OTC medicine swaps
- Fastest feedback loop for testing which engineering patterns hold up under pressure
