<div align="center">

# 🖥️ Free-VPS-Guide

**Free VPS / cloud server resources: permanently free tiers, trial-credit relay, and pitfalls to avoid**

![version](https://img.shields.io/badge/Free--VPS--Guide-2026.12-green.svg?style=flat)
![verified](https://img.shields.io/badge/verified-2026--12--19-blue.svg?style=flat)
![license](https://img.shields.io/badge/license-MIT-lightgrey.svg?style=flat)

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | **English**

<br>

![cover](cover.jpg)

</div>

---

## 📔 Notes

This repository collects free VPS and cloud server offers you can legitimately claim. **Only real VPS instances are listed — dedicated public IPv4, root access, running 24/7** — with permanent free tiers, trial-credit relay options, and "looks free but is a trap" platforms labelled separately. While enjoying free credits, please follow each platform's terms: **do not farm the same provider with multiple accounts, and do not resell or share accounts or nodes** — abuse leads to bans and back-charges.

> **Last full verification: December 19, 2026**. Credits, regions and signup policies may change at each provider's discretion; check the official site before registering. Issues and PRs with new platforms or outdated entries are welcome — please include the official link and your verification date.

### ⚠️ Before you start

* **Card verification**: most major providers require a card for a $0–1 pre-authorization (released in 3–5 days). If verification fails, do not retry repeatedly — check your bank statement first.
* **Budget alerts**: set alerts before creating machines; alerts only notify, they do not shut anything down. Delete machines and release IPs yourself before a trial ends.
* **Account security**: enable MFA and guard your SSH private keys and API keys — leaked keys used for mining are the classic way credits vanish overnight.

### 🧭 Quick navigation

[🎯 Pick by use case](#-pick-by-use-case) · [🌟 Permanently free](#-tier-1-permanently-free) · [💳 Trial-credit relay](#-tier-2-trial-credit-relay-dedicated-ipv4) · [💰 Paid comparison](#-paid-plans-after-the-free-credits-run-out) · [❌ Pitfalls](#-looks-free-actually-a-trap) · [📌 General notes](#-general-notes) · [❓ FAQ](#-faq)

---

## Bottom line first

**By the end of 2026, only two providers still offer a truly "permanently free + dedicated public IPv4 + root" VPS: Oracle Cloud and Google Cloud e2-micro.**
Everything else is either time-limited trial credit, or a shared-IP / IPv6-only / sleep-when-idle container platform.

## 🎯 Pick by use case

| Use case | Recommended | Why |
| --- | --- | --- |
| Personal blog / small site | Oracle Always Free, Linode/Vultr $5 tier | Fixed IP, custom domain, enough traffic |
| Learning Linux / practice | Oracle, Azure trial, Alibaba/Tencent student machines | Roomy specs, easy to delete and reinstall |
| Dev testing / temporary CI | AWS, DigitalOcean, Vultr hourly tiers | Create and delete anytime, hourly billing wastes nothing |
| Self-hosted services (storage, RSS, monitoring, bots) | Oracle, OVHcloud Singapore | Large memory and traffic, no sleeping, 24/7 |
| Game servers / voice servers | OVHcloud, Linode (pick a region near your players) | Memory and bandwidth matter more than price |
| Cheapest possible | Kamatera $4/month | See the paid comparison table below |
| Students | Alibaba Cloud 云工开物, Tencent Cloud Campus, GitHub Student Pack | Claim student benefits first, then consider paying |

Region rule: **the closer to your users (or yourself), the better**. Asian users should prefer Tokyo/Singapore/Seoul; users in Europe and the Americas can use local major-provider regions, which are usually cheaper with more capacity.

## 🌟 Tier 1: Permanently free

| Platform | Free allowance | Regions | Dedicated IPv4 | Notes |
| --- | --- | --- | --- | --- |
| [Oracle Cloud Always Free](https://www.oracle.com/cloud/free/) | ARM 2 OCPU / 12GB (cut from 4C24G in 2026-06) + 2 AMD micro instances, 200GB disk, 10TB/month egress | Home region locked at signup; Tokyo/Osaka/Seoul/Singapore chronically out of ARM capacity | ✅ Free (unique among major providers) | Strict signup risk control; idle low-load instances may be reclaimed |
| [Google Cloud e2-micro](https://cloud.google.com/free) | 1 core / 1GB, permanent | US West / US Central / US East only | ⚠️ About $3.65/month extra | Free egress 1GB/month, excluding mainland China; mainland-China billing regions are not on the self-serve list |

## 💳 Tier 2: Trial-credit relay (dedicated IPv4)

Sorted by "credit duration × Asian regions" — you can rotate through them one after another:

| Platform | Credit | Duration | Asian regions | Key pitfalls |
| --- | --- | --- | --- | --- |
| [AWS new account](https://aws.amazon.com/free/) | $100 + another $100 for completing tasks | 6 months | Tokyo/Singapore | ⚠️ The default signup entry locks your region by address country (a China address locks to Sydney); use the traditional signup entry. Choose the Free Plan and **do not upgrade to Paid early** (one-way door; overages really charge your card after upgrading) |
| [Alibaba Cloud International](https://www.alibabacloud.com/free) | $90 | 3 months | Tokyo/Singapore | Card required, no PayPal; friendliest signup for mainland-China users |
| [Google Cloud trial](https://cloud.google.com/free) | $300 | 90 days | Tokyo/Singapore | Mainland-China billing country is not listed; a mismatch between card-issuing country and billing region errors out; the 90 days start when the billing account is created |
| [DigitalOcean](https://www.digitalocean.com/) | Standard new-user $5 | 90 days | Singapore | The $200/60-day offer has been downgraded: the migration campaign page still says $200 (until 2026-12-31, credit card required, aimed at migration customers), but ordinary new users mostly get $5, with community complaints of "expected $200, received $5"; the GitHub Student Pack credit ended on 2026-07-31 |
| [Akamai / Linode](https://www.linode.com/lp/free-credit-100-5000/) | $100 | 60 days | Tokyo/Osaka/Singapore | Card required but not charged; IPs cannot be changed, only destroy and rebuild |
| [Vultr](https://www.vultr.com/) | Promo credit about $100–300 | 30 days | Tokyo/Osaka/Seoul/Singapore | Short validity; there is also a one-year Free Tier (512MB, Seattle/Frankfurt/Miami only, lottery-based) |
| [Azure free account](https://azure.microsoft.com/free/) | $200 | 30 days | Japan East, etc. | Plus 12 months of free VMs (B2ats v2 etc., 750 hours/month), but a public IPv4 really costs about $3.65/month; only the first 100GB/month of egress is free |
| IBM Cloud | $200 | 30 days | Osaka, etc. | No VM in the permanently free products; machines run on trial credit; the 30 days start at registration, so do not claim early |
| Kamatera | $100 | 30 days | Tokyo/Singapore | Physical card required |
| OVHcloud | €200 | 1 month | Singapore | Strict KYC, high rejection rate for mainland-China users |
| Hetzner | €50 | Expires within the month | No Asian regions | Hardest signup from mainland China |

### Relay example

Each trial credit is "once per new user", so staggering start dates lets you relay them, for example:

```
Azure (1 month) → AWS (6 months) → Alibaba Cloud International (3 months) → Linode (2 months) → DigitalOcean (2 months)
```

In theory this can stay free for over a year, provided every signup and card verification passes. Note: do not farm the same provider with multiple accounts — most platforms will ban you and back-charge.

## 💰 Paid plans (after the free credits run out)

Total monthly cost in Tokyo/Singapore for the 1GB memory tier with up to 500GB monthly traffic (checked 2026-12-19, before tax):

| Provider / plan | Monthly price | Specs | Traffic | Notes |
| --- | --- | --- | --- | --- |
| Kamatera Basic | **$4** | 1 core/1GB/20GB | 1TB in Asian regions | Cheapest; shared core, monthly billing is non-refundable |
| Akamai/Linode Nanode | $5 | 1 core/1GB/25GB | 1TB, overage $0.005/GB | Hourly billing capped monthly; delete to stop |
| Vultr Regular | $5 | 1 core/1GB/25GB | 1TB+ | Hourly billing capped monthly; most regions |
| Alibaba Cloud International lightweight | $5 (list price) | 2 cores/1GB/30GB | Current plans do not meter traffic | Checkout price requires login to confirm |
| OVHcloud VPS-1 | $5.35 | **2 cores/4GB/40GB** | Singapore 500GB, throttled beyond | Best specs for the price; Singapore only |
| DigitalOcean Basic | $6 | 1 core/1GB/25GB | 1000GiB | Singapore is the only Asian region |
| AWS Lightsail | $7 | 2 cores/1GB/40GB | 2TB (inbound + outbound both counted) | Expensive overage traffic |
| Hetzner CPX02 | €7.99 | 1 core/1GB/20GB | Singapore 0.5TB | European regions are cheaper |
| Oracle A1.Flex paid | $10.52 | 1 OCPU/1GB/50GB | First 10TB free | For heavy-traffic use |
| GCP / Azure pay-as-you-go | Instance $13+ | 1GB tier | Egress billed separately | Bills double once traffic grows; choose carefully |

The 512MB tier is cheaper (DO $4, Lightsail $5 including IPv4) and enough for lightweight services.
All providers keep charging while a machine is stopped — **only deleting stops billing**; snapshots and reserved IPs cost extra.

## ❌ Looks free, actually a trap

| Platform | Problem |
| --- | --- |
| Serv00 / CT8 | Shared hosting, no root, shared IP; proxies explicitly banned with frequent bans; account deleted after 90 days without login |
| EUserv | IPv6-only, setup fee, often sold out, manual monthly renewal |
| Hax / Woiden | IPv6-only or NAT-shared IPv4, manual weekly renewal |
| Mikr.us free tier | Poland users only + deposit; shared IPv4 forwarding only a few ports |
| Lunes | 128MB memory, 1 port, machine deleted after 15 days without panel login |
| Altare / weeny.cloud | Permanently free containers but no dedicated IPv4; the former bans proxies, the latter sleeps after 30 minutes idle |
| Cloudflare Workers | No dedicated IP, egress region not controllable; unsuitable where a fixed IP is needed |
| Fly.io / Railway old free tiers | Cancelled or moved to paid; old tutorials are outdated |
| ClawCloud Run | Shut down |
| Alibaba/Tencent student machines | Decent specs, but all mainland-China datacenter IPs; fine for learning Linux, not for scenarios needing an overseas egress |
| GitHub Student Pack | No free VPS in 2026 (DO credit discontinued, Azure for Students unavailable to mainland-China accounts) |

## 📌 General notes

- **Public IPv4 usually costs money**: about $3.65/month on AWS/Azure/GCP; idle static IPs are also billed — release the IP when deleting a machine.
- **Egress traffic**: first 100GB/month free on Azure/AWS; GCP traffic back to mainland China is billed separately and is not cheap.
- **Card verification**: most platforms place a $0–1 pre-authorization, released in 3–5 days; if verification fails, do not retry repeatedly — check your bank statement first.
- **Budget alerts**: set alerts before creating machines; alerts only notify, they do not shut anything down. Manually delete machines and release resources before a trial ends.
- **Terms compliance**: platforms generally prohibit open proxies, spam, mining and other abuse; read the AUP even for personal use, and do not share or resell.
- **Account security**: enable MFA and guard your SSH private keys and API keys — leaked keys used for mining are the classic way credits vanish overnight.

## ❓ FAQ

**Can I use these without a credit card?** Major-provider trials (Oracle, AWS, Azure, etc.) basically all require card verification ($0–1 pre-authorization, not a real charge). Card-free options are only shared hosting like Serv00 and some container platforms, with heavy restrictions.

**What do students get?** Alibaba Cloud's 云工开物 ¥300 coupon, Tencent Cloud campus plans, and the GitHub Student Pack (including some cloud credits). Note that student machines are mostly in mainland-China datacenters — choose by use case.

**How long can free last?** Only Oracle and GCP e2-micro are permanently free; when trial credit expires, machines are stopped or deleted, so back up and migrate important data in advance.

**What if my IP is blocked or "dirty"?** Major-provider IP ranges are public, and some services may block them. Hourly-billed platforms (Vultr/Linode/DO) let you destroy and rebuild to get a new IP.

**What happens if I exceed the traffic quota?** Three outcomes: overage charges (AWS/Azure/GCP are the most expensive), throttling (OVHcloud), or shutdown (some smaller providers). Budget alerts are basic hygiene.

## 🤝 Contributing updates

Spotted a credit change, a new platform, or a shut-down entry? Issues and PRs are welcome — please include the official link and your verification date.

## License

[MIT](LICENSE)
