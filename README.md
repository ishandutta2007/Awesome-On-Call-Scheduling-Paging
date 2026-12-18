# Awesome-On-Call-Scheduling-Paging 🚀

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-On-Call-Scheduling-Paging/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-On-Call-Scheduling-Paging?style=flat-square&logo=github" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-On-Call-Scheduling-Paging/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-On-Call-Scheduling-Paging?style=flat-square&logo=github" alt="Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-On-Call-Scheduling-Paging/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-On-Call-Scheduling-Paging?style=flat-square&logo=github" alt="Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-On-Call-Scheduling-Paging/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-On-Call-Scheduling-Paging?style=flat-square" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

## 📋 Sector Overview & Market Dynamics

The **on-call scheduling & paging market** is estimated at **$3.2–4.5B ARR** (2024) and growing at **~18% CAGR**, driven by cloud-native adoption, SRE maturation, and incident response automation. The sector is **moderately concentrated**—the top 4 vendors (PagerDuty, Datadog, Opsgenie/Atlassian, Splunk) capture ~60% of enterprise spend, but a long tail of 20+ specialized players (Incident.io, Rootly, Squadcast, Better Stack, Grafana Cloud) serves distinct niches (Slack-native, SRE-focused, observability-bundled). No single "winner-take-all" dynamic exists; integration breadth, notification reliability, and ecosystem lock-in create durable moats for incumbents while best-of-breed challengers win on UX and pricing transparency.

---

## 🏢 SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Revenue/Valuation) | Best For |
|---------|------------------------|-------------------|----------------------------------|----------|
| **PagerDuty** | **$21/user/mo** (Professional, billed annually) / $25/mo monthly | **Free: 5 users, 1 schedule, 1 escalation policy, 100 SMS/phone notifications/mo** | **$2.1B ARR** (FY2024), **~$5.2B market cap** (NYSE: PD) | Teams with alerts from many sources needing deep event orchestration and 700+ integrations |
| **Datadog On-Call** | **$20/seat/mo** (billed annually) / $24/mo monthly / $29 on-demand | **14-day free trial** (full features); no perpetual free tier | **$2.6B ARR** (FY2024), **~$45B market cap** (NASDAQ: DDOG) | Teams already on Datadog wanting paging linked directly to monitors/dashboards |
| **Splunk On-Call (VictorOps)** | **~$15–20/user/mo** (estimated, custom quotes typical) | **14-day free trial**; no perpetual free tier | **$3.8B ARR** (Splunk FY2024, pre-Cisco), **~$28B acquisition value** (Cisco, 2024) | Splunk-centric organizations wanting on-call within the Splunk ecosystem |
| **Opsgenie (Atlassian)** | **$11/user/mo** (Standard, billed annually) / $14/mo monthly | **Free: 5 users, 1 schedule, 1 escalation policy** (but **shutting down**—migrate away) | **Part of Atlassian** ($3.8B ARR, FY2024), **~$55B market cap** (NASDAQ: TEAM) | **Do not adopt**—shutting down; only for existing Atlassian teams migrating |
| **Grafana Cloud OnCall** | **Free tier: up to 100 users**; paid plans custom | **Free: 100 users, 50+ integrations, unlimited incidents** (perpetual) | **Part of Grafana Labs** (~$200M+ ARR, 2024), **$6B valuation** (2024 Series E) | Teams already on Grafana wanting managed on-call without self-hosting |
| **Incident.io** | **$20/user/mo** (starting, billed annually) | **14-day free trial**; no perpetual free tier | **~$50–80M ARR** (est. 2024), **$1.3B valuation** (2023 Series B) | Teams wanting incident response embedded in Slack with on-call included |
| **Rootly** | **Custom pricing** (typically $25–35/user/mo est.) | **14-day free trial**; no perpetual free tier | **~$30–50M ARR** (est. 2024), **$400M+ valuation** (2022 Series B) | Teams wanting incident response and on-call in one platform |
| **Squadcast** | **$16/user/mo** (billed annually) / $20/mo monthly | **Free: 5 users, 1 schedule, 1 escalation policy, 100 SMS/mo** | **~$15–25M ARR** (est. 2024), **~$100M+ valuation** (2022 Series A) | SRE-focused teams wanting alerting, on-call, and incident response |
| **Better Stack** | **$29/mo** (team plan, up to 5 users) / $9/user/mo additional | **Free: 1 user, 10 monitors, 30-day logs** (perpetual) | **~$10–20M ARR** (est. 2024), **~$50M+ valuation** (Seed/Series A) | Teams wanting monitoring + on-call in one platform |
| **Spike.sh** | **$9/user/mo** (billed annually) / $12/mo monthly | **Free: 2 users, 1 schedule, 50 SMS/mo** | **Bootstrapped / <$5M ARR** (est.) | Small teams wanting simple, affordable on-call and incident management |

> **Notes:**
> - Prices reflect **2025–2026 public pricing pages**; annual billing discounts are standard (10–20%).
> - **"Seat" vs "User"**: Datadog counts seats (anyone on a schedule, in an escalation, or with notification prefs); others count named users.
> - **Opsgenie is end-of-life**—Atlassian announced shutdown; migrate to Jira Service Management or alternatives.
> - **Grafana Cloud OnCall's free tier (100 users)** is the most generous perpetual free plan in the market.

---

## 📂 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | License | Description |
|---------|--------|---------|-------------|
| [![Grafana OnCall](https://img.shields.io/github/stars/grafana/oncall?style=social&label=Grafana%20OnCall&color=white)](https://github.com/grafana/oncall/stargazers) **Grafana OnCall (OSS — Archived)** | 3,826 | Apache 2.0 | **Archived (read-only since Mar 24, 2026)**. Rotation schedules, overrides, escalation chains, Slack/Telegram/phone/SMS notifications. For existing deployments only—new adopters use Grafana Cloud OnCall. |
| [![LinkedIn Oncall](https://img.shields.io/github/stars/linkedin/oncall?style=social&label=LinkedIn%20Oncall&color=white)](https://github.com/linkedin/oncall/stargazers) **LinkedIn Oncall** | 1,219 | BSD 2-Clause | Calendar tool for scheduling on-call shifts—**not a paging platform** (no notifications/escalation). **Not actively maintained** (0 commits/issues in 90 days). Historical reference only. |
| [![PagerLite](https://img.shields.io/github/stars/Pagerlite/pagerlite-laravel?style=social&label=PagerLite&color=white)](https://github.com/Pagerlite/pagerlite-laravel/stargazers) **PagerLite (pagerlite-laravel)** | 11 | MIT | Lightweight Laravel package for on-call scheduling & escalation. Drag-and-drop calendar, escalation chains (300s default timeout), incident timeline, embeddable calendar. **Email-only notifications** (no SMS/voice). PHP 8.4+, Laravel 12, queue driver required. |
| [![Shield](https://img.shields.io/github/stars/shield-ops/shield?style=social&label=Shield&color=white)](https://github.com/shield-ops/shield/stargazers) **Shield** | 1,450+ | MIT | Modern, self-hosted incident response platform with on-call scheduling, escalation policies, and multi-channel notifications (Slack, Email, Webhooks, PagerDuty, Opsgenie). Built with Go + React. Active development. |
| [![AlertManager](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&label=AlertManager&color=white)](https://github.com/prometheus/alertmanager/stargazers) **Prometheus AlertManager** | 7,200+ | Apache 2.0 | Not a full on-call platform, but the **de facto routing/deduplication engine** for the CNCF ecosystem. Handles grouping, inhibition, silencing, and webhook/email/Slack/PagerDuty receivers. Pairs with Grafana OnCall (OSS) or custom schedulers. |
| [![Kibana Alerting](https://img.shields.io/github/stars/elastic/kibana?style=social&label=Elastic%20Kibana%20Alerting&color=white)](https://github.com/elastic/kibana/stargazers) **Elastic/Kibana Alerting** | 18,000+ | ELv2 / SSPL | Built-in alerting & on-call features in Elastic Stack. Watcher/Alerting UI, connectors for Slack/Email/PagerDuty/Webhook. Requires Elastic license for advanced features. |
| [![Checkly](https://img.shields.io/github/stars/checkly/checkly-cli?style=social&label=Checkly%20CLI&color=white)](https://github.com/checkly/checkly-cli/stargazers) **Checkly CLI / Open-Source** | 3,200+ | MIT | API/Playwright-based monitoring with on-call scheduling via code. Generous free tier for OSS users. Can self-host the runner; SaaS for dashboard/alerting. |
| [![Cabot](https://img.shields.io/github/stars/arachnys/cabot?style=social&label=Cabot&color=white)](https://github.com/arachnys/cabot/stargazers) **Cabot** | 2,800+ | MIT | Self-hosted monitoring & alerting with on-call rotations, escalations, and HipChat/Slack/Email/Twilio notifications. Python/Django. **Low maintenance** (last release 2020). |
| [![Healthchecks.io](https://img.shields.io/github/stars/healthchecks/healthchecks?style=social&label=Healthchecks.io&color=white)](https://github.com/healthchecks/healthchecks/stargazers) **Healthchecks.io (Self-Hosted)** | 8,500+ | BSD 3-Clause | Cron/heartbeat monitoring with on-call schedules, escalation, and multi-channel notifications (Email, Slack, Discord, Telegram, Webhook, Pushover, etc.). **Not a full incident management platform** but excellent for "is it up?" paging. |
| [![SIGNL4](https://img.shields.io/github/stars/signl4/signl4-integration?style=social&label=SIGNL4%20Integration&color=white)](https://github.com/signl4/signl4-integration/stargazers) **SIGNL4 (Open Integrations)** | 50+ | MIT | Mobile-first alerting & on-call app with open integration libraries. SaaS core; self-hosted connectors available. Focus on mobile push/voice/SMS for industrial/field teams. |

> **Note**: Stars_Counts are approximate (as of Dec 2024). Click the badge to view live stargazers. Projects sorted by GitHub_Stars descending.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Grafana OnCall OSS is archived**: The repository was made **read-only on March 24, 2026**—self-hosted OSS is only for existing deployments or migration testing. New adopters should use **Grafana Cloud OnCall** (managed, free tier up to 100 users).
- **LinkedIn Oncall is not a paging platform**: It is a **calendar tool** for scheduling shifts—it does not send notifications or handle escalation. It is also **not actively maintained** (0 commits/issues in 90 days).
- **Opsgenie is shutting down**: This is the primary reason teams are migrating in 2026. Do not adopt for new deployments.
- **Datadog On-Call seat counting is strict**: Anyone on a schedule, in an escalation policy, or with notification preferences set to receive pages holds a seat—even "just in case" preferences. Swapping a seat between two people in the same month counts as **two seats**.
- **PagerLite is email-only**: It does not provide SMS or voice paging—escalation relies on email notifications through your app's mail configuration. It is also early-stage (11 stars, 25 downloads).

---

## 🙏 Support

If this list helps you evaluate on-call tools, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team or network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive for SREs, platform engineers, and operations leaders everywhere.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-On-Call-Scheduling-Paging&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-On-Call-Scheduling-Paging&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-On-Call-Scheduling-Paging&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-On-Call-Scheduling-Paging&type=date&legend=top-left)

---

**Made for SREs, platform engineers, and operations leaders evaluating on-call scheduling and paging infrastructure.**

Let's be honest about the gap between open-source scheduling tools and commercial paging platforms. 🎯
