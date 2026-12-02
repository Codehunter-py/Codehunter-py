<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a1a,100:EE0000&height=170&section=header&text=Ibrahim%20Musayev&fontColor=ffffff&fontSize=46&fontAlignY=36&desc=Linux%20Platform%20and%20AI-Agent%20Security&descAlignY=58&descSize=18" alt="Ibrahim Musayev: Linux Platform & AI-Agent Security" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1400&color=EE0000&center=true&vCenter=true&width=640&lines=Hardening+Linux+%26+Kubernetes+platforms;Running+AI+agents+in+sandboxes%2C+not+on+hosts;Least+privilege.+Human+review.+No+secrets+in+context.;Automating+TLS+certificates+and+secrets+with+Ansible" alt="Hardening Linux & Kubernetes platforms · Running AI agents in sandboxes · Least privilege, human review, no secrets in context · Automating TLS certificates and secrets" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ibrahim-musayev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://rhtapps.redhat.com/verify?certId=220-167-324"><img src="https://img.shields.io/badge/RHCE-EE0000?style=for-the-badge&logo=redhat&logoColor=white" alt="RHCE" /></a>
  <img src="https://img.shields.io/badge/RHCSA-EE0000?style=for-the-badge&logo=redhat&logoColor=white" alt="RHCSA" />
  <img src="https://img.shields.io/badge/CKA-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="CKA" />
</p>

---

```yaml
# $ cat ~/whoami.yaml
name:     Ibrahim Musayev
role:     Linux DevOps Engineer @ Utimaco
based:    Germany
focus:    [linux-hardening, tls-automation, ai-agent-security]
certs:    [RHCE, RHCSA, CKA]
```

### 🛡️ How I run AI agents

AI agents do real work on my projects, so I treat them like any other untrusted workload:

| Principle | In practice |
|---|---|
| **Sandbox first** | Tools and test runs happen in an isolated VM, never on the host |
| **Least privilege** | Every write, install or side-effect command needs explicit approval |
| **Human review** | Branch first; nothing merges without a reviewed pull request |
| **No secrets in context** | Agents may check that a secret exists, never read its value; secret scan before every push |
| **Test the guardrails** | Prompt-injection and scope checks with an attack test set and a 29-check harness |

### 🧰 Stack

<p>
  <img src="https://skillicons.dev/icons?i=linux,redhat,kubernetes,docker,ansible,terraform,git,gitlab,githubactions,jenkins&perline=10" alt="Linux, Red Hat, Kubernetes, Docker, Ansible, Terraform, Git, GitLab, GitHub Actions, Jenkins" />
  <br />
  <img src="https://skillicons.dev/icons?i=prometheus,grafana,nginx,postgres,python,bash,aws,azure,vim&perline=10" alt="Prometheus, Grafana, NGINX, PostgreSQL, Python, Bash, AWS, Azure, Vim" />
</p>

<p>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/SELinux-1a1a1a?style=flat-square&logo=linux&logoColor=white" alt="SELinux" />
  <img src="https://img.shields.io/badge/HAProxy-1a1a1a?style=flat-square" alt="HAProxy" />
  <img src="https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Loki" />
  <img src="https://img.shields.io/badge/FreeIPA-1a1a1a?style=flat-square" alt="FreeIPA" />
</p>

### 📊 Dashboard

<p align="center">
  <img src="./profile/stats.svg" alt="GitHub stats" height="165" />
  <img src="./profile/top-langs.svg" alt="Top languages" height="165" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Codehunter-py&theme=transparent&hide_border=true&ring=EE0000&fire=EE0000&currStreakLabel=EE0000" alt="Contribution streak" />
</p>

### 🤖 Agent tooling I work with

<p align="center">
  <a href="https://github.com/rtk-ai/rtk"><img src="./profile/pin-rtk.svg" alt="rtk-ai/rtk" /></a>
  <a href="https://github.com/NousResearch/hermes-agent"><img src="./profile/pin-hermes-agent.svg" alt="NousResearch/hermes-agent" /></a>
  <a href="https://github.com/WorldFlowAI/everything-claude-code"><img src="./profile/pin-everything-claude-code.svg" alt="WorldFlowAI/everything-claude-code" /></a>
  <a href="https://github.com/Graphify-Labs/graphify"><img src="./profile/pin-graphify.svg" alt="Graphify-Labs/graphify" /></a>
  <a href="https://github.com/coollabsio/coolify"><img src="./profile/pin-coolify.svg" alt="coollabsio/coolify" /></a>
  <a href="https://github.com/n8n-io/n8n-hosting"><img src="./profile/pin-n8n-hosting.svg" alt="n8n-io/n8n-hosting" /></a>
</p>

### 📦 My repos

- [ansible-role-ipa_cert_expiry_exporter](https://github.com/Codehunter-py/ansible-role-ipa_cert_expiry_exporter): exports FreeIPA certificate expiry times as Prometheus metrics
- [Shell-scripting](https://github.com/Codehunter-py/Shell-scripting): production Bash scripts, including ACME renewal checks for HAProxy
- [ansible-with-examples](https://github.com/Codehunter-py/ansible-with-examples): Ansible roles and RHCE labs, including SELinux and Vault
- [ansible-role-prometheus-upload-releases](https://github.com/Codehunter-py/ansible-role-prometheus-upload-releases): mirrors Prometheus releases into Nexus
- [kubernetes-with-examples](https://github.com/Codehunter-py/kubernetes-with-examples): Kubernetes examples from real projects

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/snake-dark.svg" />
    <img src="./profile/snake.svg" alt="Contribution graph eaten by a snake" />
  </picture>
</p>

<p align="center">
  <sub>Cards are built daily by a pinned-SHA GitHub Action in this repo: no third-party stats server, least-privilege token.</sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:EE0000,100:1a1a1a&height=100&section=footer" width="100%" alt="" />
