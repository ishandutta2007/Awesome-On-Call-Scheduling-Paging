# Awesome-On-Call-Scheduling-Paging

# Top On-Call Scheduling & Paging Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Rotations, Escalation Policies & Self-Hosted Paging Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **On-Call Scheduling & Paging**. These tools manage who is responsible for responding to incidents at any given time—rotations, overrides, escalation chains, and multi-channel notifications—so alerts reach the right person without manual coordination.

**Examples** include Datadog On-Call, PagerDuty, Opsgenie, Incident.io, Rootly, Squadcast, Better Stack, Splunk On-Call (VictorOps), Grafana OnCall, Spike.sh, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, though the landscape shifted significantly in 2026. **Grafana OnCall** was the leading open-source option (Apache 2.0, 3,826 stars), but its **OSS repository was archived and made read-only on March 24, 2026**—self-hosted OSS is now only for existing deployments or migration testing . **PagerLite** is a lightweight, MIT-licensed Laravel package for simple on-call scheduling and escalation . **LinkedIn's Oncall** is a calendar tool for scheduling shifts, but it is a scheduling component rather than a full paging platform, and it is not actively maintained . The gap versus SaaS is **notification breadth and integration depth**—Datadog On-Call includes SMS and voice paging in the seat price , PagerDuty has 700+ integrations , while open-source tools typically rely on email or webhooks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog On-Call](https://www.datadoghq.com/)**  
  **Per-seat paging** at **$20/seat/month billed annually** ($24 month-to-month, $29 on-demand) . **Seat price includes SMS and voice paging**—no per-message charge . **Who needs a seat**: anyone on a schedule, in an escalation policy, or with notification preferences set to receive pages—even "just in case" preferences hold a seat . **Schedules**: layered schedules with overrides . **Escalation**: up to 10 steps, up to 10 targets per step . **Billing**: peak seats assigned at one time during the month; swapping a seat between two people in the same month counts as two seats . **Best for**: teams already on Datadog wanting paging that links directly to the monitor and dashboard that fired.

- **[PagerDuty](https://www.pagerduty.com/)**  
  The enterprise standard for paging and incident management with **700+ listed integrations** . **Pricing**: **Professional at $21/user/month billed annually** ($25 monthly) . **Free plan**: up to 5 users, 1 schedule, 1 escalation policy . **Escalation**: up to 20 rules, repeated up to nine times . **Schedules**: shift-based schedules built from rotations with handoffs . **Notifications**: push, email, SMS, and phone on every plan—Free includes 100 SMS/phone notifications per month . **Best for**: teams with alerts from many sources needing deep event orchestration and integration breadth.

- **[Opsgenie (Atlassian)](https://www.atlassian.com/software/opsgenie)**  
  Alert and incident management integrated with Atlassian's ecosystem. **Critical context**: Opsgenie is **shutting down**—this is the primary reason teams are migrating in 2026 . **Best for**: teams already on Atlassian needing a migration path; do not adopt for new deployments.

- **[Incident.io](https://incident.io/)**  
  Slack-native incident management with on-call scheduling. **Pricing**: **$20/user/month** starting . **Integrations**: 100+ . **Best for**: teams wanting incident response embedded in Slack with on-call included.

- **[Rootly](https://rootly.com/)**  
  Incident management platform with on-call scheduling and Slack-native workflows. **Pricing**: custom . **Integrations**: 80+ . **Best for**: teams wanting incident response and on-call in one platform.

- **[Squadcast](https://www.squadcast.com/)**  
  SRE-focused incident response with on-call scheduling and alerting.

- **[Better Stack](https://betterstack.com/)**  
  Observability platform with on-call and incident management. **Pricing**: **$29/month (team)** starting . **Integrations**: 100+ . **Best for**: teams wanting monitoring and on-call in one platform.

- **[Splunk On-Call (VictorOps)](https://www.splunk.com/)**  
  On-call and incident management integrated with Splunk. **Pricing context**: Splunk On-Call is noted as starting at a lower price point than PagerDuty and Datadog . **Best for**: Splunk-centric organizations wanting on-call within the Splunk ecosystem.

- **[Grafana Cloud OnCall](https://grafana.com/)**  
  Managed version of Grafana OnCall with **free tier for up to 100 users** . **Integrations**: 50+ (Grafana-native) . **Best for**: teams already on Grafana wanting managed on-call without self-hosting.

- **[Spike.sh](https://spike.sh/)**  
  On-call and incident management with a focus on simplicity.

## Open-Source GitHub Projects

- **[PagerLite (pagerlite-laravel)](https://github.com/Pagerlite/pagerlite-laravel)**  
  **MIT-licensed, self-hosted on-call and paging system for Laravel**—"in the spirit of Horizon and Telescope" . **Installation**: `composer require pagerlite/pagerlite-laravel`, then `php artisan pagerlite:install` . **Features**: **drag-and-drop day-based on-call calendar** (drag a member onto a day, stretch shifts across days); **escalation chain** with configurable timeout (default 300 seconds)—if the on-call member doesn't acknowledge, the next member is paged . **Incident ingestion**: single `POST` endpoint any monitoring tool can hit . **Acknowledge & resolve** from dashboard with full per-incident timeline . **Member insights**: on-call history, days on call per month, incidents paged for . **Embeddable calendar**: read-only view via secret link, ready to iframe into a wiki or status page . **Live updates**: dashboard and incident views poll in background . **Email notifications** through your app's existing mail configuration . **Requirements**: PHP 8.4+, Laravel 12, and a real queue driver (database/redis)—escalation relies on delayed jobs, which the `sync` driver does not honor . **Limitations**: email-only notifications—no SMS or voice paging . **Maturity**: 25 downloads, 11 GitHub stars, last push 3 months ago—usable but warrants review before adopting in new projects . **Best for**: Laravel applications wanting embedded on-call scheduling and escalation without a separate SaaS vendor.

- **[Grafana OnCall (OSS — Archived)](https://github.com/grafana/oncall)**  
  **Apache 2.0, 3,826 GitHub stars** . **Critical status**: The **OSS repository was archived and made read-only on March 24, 2026**—self-hosted OSS is now only for existing deployments or migration testing . **Features**: rotation schedules, overrides, handoff notifications, escalation chains, routing regex, Slack/Telegram/phone/SMS notifications . **API-managed schedules**: create schedules and rolling shifts via REST API . **Best for**: **existing deployments only**—new adopters should use Grafana Cloud OnCall (managed, free tier up to 100 users) .

- **[LinkedIn Oncall](https://github.com/linkedin/oncall)**  
  **BSD 2-Clause, 1,219 GitHub stars** . **Purpose**: a **calendar tool** for scheduling and managing on-call shifts—can be used as source of dynamic ownership info for paging systems . **Critical limitation**: It is a **scheduling component**, not a full paging platform—it does not send notifications or handle escalation on its own . **Maintenance**: **0 commits and 0 issue activity in the last 90 days**—OpenSSF scorecard rates it 0/10 for "Maintained" . **Best for**: historical reference only—not actively maintained and not a standalone paging solution.

### Additional Strong Open-Source Options

- **None identified beyond PagerLite, Grafana OnCall (archived), and LinkedIn Oncall for on-call scheduling and paging.** The search results do not surface other open-source projects with comparable rotation scheduling, escalation chains, and multi-channel notification capabilities.

**Frameworks for building custom systems**: For **Laravel applications wanting embedded on-call scheduling**, **PagerLite** provides a drag-and-drop calendar, escalation chain, and incident timeline—with email-only notifications . For **existing Grafana OnCall deployments**, the OSS repository is archived but still functional for migration testing . **No open-source project matches Datadog On-Call's SMS and voice paging included in the seat price**  or **PagerDuty's 700+ integrations** . Open-source gives you the scheduling and escalation logic; commercial platforms give you the notification infrastructure and integration breadth.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Grafana OnCall OSS is archived**: The repository was made **read-only on March 24, 2026**—self-hosted OSS is only for existing deployments or migration testing . New adopters should use **Grafana Cloud OnCall** (managed, free tier up to 100 users) .
- **LinkedIn Oncall is not a paging platform**: It is a **calendar tool** for scheduling shifts—it does not send notifications or handle escalation . It is also **not actively maintained** (0 commits/issues in 90 days) .
- **Opsgenie is shutting down**: This is the primary reason teams are migrating in 2026 . Do not adopt for new deployments.
- **Datadog On-Call seat counting is strict**: Anyone on a schedule, in an escalation policy, or with notification preferences set to receive pages holds a seat—even "just in case" preferences . Swapping a seat between two people in the same month counts as **two seats** .
- **PagerLite is email-only**: It does not provide SMS or voice paging—escalation relies on email notifications through your app's mail configuration . It is also early-stage (11 stars, 25 downloads) .

---

**Made for SREs, platform engineers, and operations leaders evaluating on-call scheduling and paging infrastructure.**  
Let's be honest about the gap between open-source scheduling tools and commercial paging platforms.
