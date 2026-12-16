# Hi, I'm Armando Murillo 👋

**Support & Automation Engineer** · Colorado (Mountain Time) · Open to remote US and Denver-area roles

I've spent over ten years in technical support: helping customers, digging through logs and APIs to find root causes, and writing automation so the same problem doesn't come back. Most recently I built a SaaS product's support function from scratch, before launch and through general availability. Before that I worked Level 3 support and UiPath/Python automation for a high-volume financial SaaS platform.

The projects here are tools I wish I'd had on those jobs.

## 🔧 Projects

### [docshot](https://github.com/armandomurillodev-debug/docshot)
**Point it at a web app, get a help center back.** A Playwright crawler screenshots every page, plus the tabs, accordions and dialogs inside it, and Claude turns the screenshots into step-by-step help articles. Each article is also saved as structured JSON, so it can be loaded into Zendesk or Intercom.
`Python` `Playwright` `Claude API` `Pydantic` `asyncio` `GitHub Actions`

### [m365-mailer](https://github.com/armandomurillodev-debug/m365-mailer)
**Personalized bulk email through Microsoft Graph, with no SMTP and no mailbox passwords.** Sends from a CSV and a Jinja2 template using an Entra ID app registration. Handles throttling and retries, resumes after interruptions, and the docs show how to scope the send permission to a single mailbox.
`Python` `Microsoft Graph` `MSAL` `Entra ID` `Exchange Online` `pytest`

### [podwhy](https://github.com/armandomurillodev-debug/podwhy)
**Ask a Kubernetes cluster why a pod is failing, and get the answer in plain language with the evidence and a fix.** One read-only pass over the pod, its events, logs, node, volumes and config catches image pull errors, OOMKills, crash loops, missing ConfigMaps and Secrets, failing probes and scheduling problems. CI deploys ten deliberately broken workloads to a kind cluster and fails if podwhy names the wrong cause.
`Python` `Kubernetes` `kind` `pytest` `GitHub Actions`

## 🧰 What I work with

- **Languages:** Python, Bash, SQL, JavaScript/TypeScript, PowerShell
- **Automation:** UiPath (Studio, Orchestrator, REFramework), Playwright, Power Automate, Okta Workflows
- **Cloud & infra:** AWS, Docker, Kubernetes (production support), Linux, GitHub Actions, GitLab CI
- **Observability:** Datadog, Splunk, CloudWatch, Kibana, Grafana
- **Support stack:** Intercom (Fin AI agent), Jira, Confluence, Salesforce, ServiceNow, Stripe, Okta/SSO

## 📫 Get in touch

- LinkedIn: [armando-murillo-34114a379](https://www.linkedin.com/in/armando-murillo-34114a379)
- Email: [armando.murillo.dev@gmail.com](mailto:armando.murillo.dev@gmail.com)
