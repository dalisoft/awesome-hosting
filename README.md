# awesome-hosting

List of awesome hosting sorted by minimal plan price

<a href="https://www.producthunt.com/products/awesome-hosting?embed=true&utm_source=badge-featured&utm_medium=badge&utm_source=badge-awesome&#0045;hosting" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1008384&theme=light&t=1756027219300" alt="awesome&#0045;hosting - List&#0032;of&#0032;awesome&#0032;hosting&#0032;sorted&#0032;by&#0032;minimal&#0032;plan&#0032;price | Product Hunt" style="width: 250px; height: 54px;" width="250" height="54" /></a>

## Other my awesome lists

- [awesome-storage](https://github.com/dalisoft/awesome-storage)
- [awesome-ai-coding](https://github.com/dalisoft/awesome-ai-coding)
- [awesome-ui-libraries](https://github.com/dalisoft/awesome-ui-libraries)
- [awesome-cms](https://github.com/dalisoft/awesome-cms)

## Sponsors

Donations to project with credits on LLM/AI inferences or such bonuses from providers.

| Name                                          | Status   | Tier     |
|-----------------------------------------------|----------|----------|
| [KiloCode](https://kilo.ai)                   | One-time | Silver   |
| [Prisma](https://www.prisma.io)               | One-time | Silver   |

## Status

- ✅ – Trusted and verified by author
- ⚠️ – Not trusted or broken link
- ⛔️ – Not recommended
- ❌ – Not trusted and not recommended
- 🛑 - End of life
- Without badge – Not verified by author

## Contents

- [Web Services Platform](#web-services-platform)
- [Backend-as-a-Service](#baas)
- [Containers](#containers)
- [Lambda](#lambda)
- [Node.js](#nodejs)
- [Static](#static)
- [Wordpress](#wordpress)
- [VPS](#vps)
- [Database](#database)
- [GPU Cloud](#gpu-cloud)
- [AI LLM/Inference](#llminference-api)
  - [AI Coding Providers](https://github.com/dalisoft/awesome-ai-coding?tab=readme-ov-file#providers) `[E]`
  - [AI Coding Subscriptions](https://github.com/dalisoft/awesome-ai-coding?tab=readme-ov-file#subscriptions) `[E]`
  - [Proxy services](#proxy-services)
  - [Tokens](#tokens)
  - [Gateways](#gateways)
  - [Intelligent Model Routers](#intelligent-model-routers)
  - [Fusion Model Routers](#fusion-model-routers)
- [Aggregators](#aggregators)
- [Resources](#resources)

### Web Services Platform

List of all Web services platform <sup>[1](#status)</sup>

| Name                                                                 | Minimal plan                                                     | Trial       | Free                      | Open Source | Type | Lambda |
|----------------------------------------------------------------------|------------------------------------------------------------------|-------------|---------------------------|-------------|------|--------|
| [Cloudflare Workers](https://workers.cloudflare.com/product/workers) | [Pay-as-you-Go](https://workers.cloudflare.com/pricing) (5 \$/m) | No          | Yes                       |             | All  | Yes    |
| [Alibaba Cloud][alibaba-cloud-ref]                                   | [Pay-as-you-Go][alibaba-cloud-ref]                               | $50 credit  | 70M tokens, $200 credit   |             | All  | Yes    |
| [Amazon Web Services](https://aws.amazon.com)                        | [See plans](https://aws.amazon.com/pricing)                      | $200 credit | 30+ services              |             | All  | Yes    |
| [Azure Web Services](https://azure.microsoft.com/en-us)              | [See plans](https://azure.microsoft.com/en-us/pricing)           | $200 credit | 55+ services              |             | All  | Yes    |
| [Google Cloud Platform](https://cloud.google.com)                    | [See plans](https://cloud.google.com/pricing)                    | $300 credit | 20+ products              |             | All  | Yes    |
| [IBM Cloud](https://www.ibm.com/cloud)                               | [See plans](https://www.ibm.com/cloud/pricing)                   | $200 credit | 40+ products              |             | All  | Yes    |
| [Northflank](https://northflank.com)                                 | [Pay-as-you-Go](https://northflank.com/pricing)                  | No          | -                         |             | All  | No     |
| [Oracle Cloud](https://www.oracle.com/cloud) ⚠️                      | [See plans](https://www.oracle.com/cloud/pricing.html)           | 30-day      | Always Free / $300 credit |             | All  | Yes    |
| [Sber.Cloud](https://cloud.sbercloud.ru)                             | [Pay-as-you-Go](https://cloud.ru/calculator)                     | Credit-only | -                         |             | All  | Yes    |
| [Yandex.Cloud](https://cloud.yandex.ru)                              | [Pay-as-you-Go](https://cloud.yandex.ru/prices)                  | Credit-only | ~$60 credit               |             | All  | Yes    |

---

### BaaS

List of all Backend-as-a-Service platform <sup>[1](#status)</sup>

| Name                                                                     | Minimal plan                                                  | Trial       | Free              | Open Source | Type    | Lambda |
|--------------------------------------------------------------------------|---------------------------------------------------------------|-------------|-------------------|-------------|---------|--------|
| [Cloudflare Workers](https://workers.cloudflare.com/product/workers)     | [Pro](https://workers.cloudflare.com/plans) (5 \$/m)          | No          | Yes               |             | Lambda  | Yes    |
| [DigitalOcean Platform][do-ref]                                          | [Pay-as-you-Go][do-ref] (5 \$/m)                              | $200 credit | Yes               |             | Static  | No     |
| [ApexWeave](https://apexweave.com)                                       | [Plans](https://apexweave.com/compare) (5 \$/m)               | Yes         | Yes               |             | Dynamic | No     |
| [Heroku](https://www.heroku.com)                                         | [Eco](https://www.heroku.com/pricing) (5 \$/m)                | No          | No                |             | Dynamic | No     |
| [PocketHost](https://pockethost.io)                                      | [Starter](https://pockethost.io/pricing) (5 \$/m)             | No          | Yes               |             | Dynamic |        |
| [litegix](https://litegix.com) ⚠️                                        | [Hobby](https://litegix.com/pricing) (5 \$/m)                 | No          | Yes               |             | Dynamic | -      |
| [Sevalla](https://sevalla.com)                                           | [Pricing](https://sevalla.com/pricing) (5 \$/m)               | $20 credit  | No                |             | Dynamic | No     |
| [Shiper](https://shiper.app)                                             | [Builder](https://shiper.app/#pricing) (5 \$/m)               | $1          | Yes               |             | Dynamic | -      |
| [Light Cloud](https://light-cloud.com)                                   | [Lite](https://light-cloud.com/pricing) (5 \$/m)              | No          | Yes               |             | Dynamic | No     |
| [Zenavo](https://zenavo.app)                                             | [Dev](https://zenavo.app/pricing) (5 \$/m)                    | No          | Yes               |             | Dynamic | No     |
| [1ClickOps](https://www.1clickops.com)                                   | [Solo](https://www.1clickops.com/pricing) (5 \$/m + server)   | 14-Day      | No                |             | Dynamic | No     |
| [fortrabbit](https://www.fortrabbit.com)                                 | [Small website](https://www.fortrabbit.com/pricing) (€ 4.5/m) | 1-Week      | No                |             | Dynamic | No     |
| [Render](https://render.com)                                             | [Starter](https://render.com/pricing) (7 \$/m)                | No          | Yes               |             | Dynamic | No     |
| [Netlify Functions](https://www.netlify.com/platform/core/functions)     | [Personal](https://www.netlify.com/pricing) (9 \$/m)          | No          | Yes               | Yes         |         |        |
| [Zerops](https://zerops.io)                                              | [Pricing](https://zerops.io/pricing) (10 \$/m)                | No          | No                |             | Dynamic | No     |
| [blitz.cloud](https://blitz.cloud)                                       | [Pro](https://blitz.cloud/pricing) (€ 9/m)                    | No          | Yes               |             | Dynamic | No     |
| [Leapcell](https://leapcell.io)                                          | [Plus](https://leapcell.io/pricing) (12.9 \$/m)               | No          | Yes               |             | Dynamic | -      |
| [Sherpa](https://www.sherpa.sh)                                          | [Hobby](https://www.sherpa.sh/pricing) (13.99 \$/m)           | No          | Yes               |             | Dynamic |        |
| [Vercel](https://vercel.com)                                             | [Pro](https://vercel.com/pricing) (20 \$/m)                   | No          | Yes               |             | Dynamic | Yes    |
| [appwrite Cloud](https://appwrite.io)                                    | [Pro](https://appwrite.io/pricing) (25 \$/m)                  | No          | Yes & Self-hosted | Yes         | Dynamic | ?      |
| [Supabase](https://supabase.com)                                         | [Pro](https://supabase.com/pricing) (25 \$/m)                 | No          | Yes               |             | Dynamic | No     |
| [Nhost](https://nhost.io)                                                | [Pro](https://nhost.io/pricing) (25 \$/m)                     | No          | Yes               | Yes         | Dynamic | Yes    |
| [back4apps](https://www.back4app.com)                                    | [MVP](https://www.back4app.com/pricing) (25 \$/m)             | No          | No                |             | Dynamic | -      |
| [Koyeb](https://koyeb.com)                                               | [Pro](https://koyeb.com/pricing) (29 \$/m)                    | No          | Yes               |             | Dynamic | No     |
| [Bunker](https://getbunker.net)                                          | [Managed](https://getbunker.net/pricing) (€ 30/m)             | No          | Yes (1 project)   | Yes         | Dynamic | No     |
| [directus](https://directus.io)                                          | [Professional](https://directus.io/pricing) (99 \$/m)         | No          | Self-Hosted       | Yes         | Dynamic | No     |
| [Firebase App Hosting](https://firebase.google.com/products/app-hosting) | [Pay-as-you-Go](https://firebase.google.com/pricing)          | No          | Yes               |             | Dynamic | No     |
| [Northflank](https://northflank.com)                                     | [Pay-as-you-Go](https://northflank.com/pricing)               | No          | Developer Sandbox |             | Dynamic | No     |
| [CapRover](https://caprover.com)                                         | Your infrastructure                                           | -           | Self-Hosted       |             | Dynamic | -      |
| [Coolify](https://coolify.io)                                            | Your infrastructure                                           | -           | Self-Hosted       |             | Dynamic | -      |
| [Disco](https://disco.cloud)                                             | Your infrastructure                                           | -           | Self-Hosted       |             | Dynamic | -      |
| [Dokku](https://dokku.com)                                               | Your infrastructure                                           | -           | Self-Hosted       |             | Dynamic | -      |
| [Dokploy](https://dokploy.com)                                           | Your infrastructure                                           | -           | Self-Hosted       | Yes         | Dynamic | -      |
| [Levelrail](https://levelrail.com)                                       | Your infrastructure                                           | -           | Self-Hosted       | Yes         | Dynamic | -      |
| [Noust](https://noust.dev)                                               | Your infrastructure                                           | -           | Self-Hosted       |             | Dynamic | -      |
| [Peon](https://peon.sh)                                                  | Your infrastructure                                           | -           | Self-Hosted       | Yes         | Dynamic | -      |
| [PocketBase](https://pocketbase.io)                                      | Your infrastructure                                           | -           | Self-Hosted       |             | Dynamic | -      |
| [ServerKit](https://www.serverkit.ai)                                    | Your infrastructure                                           | -           | Self-Hosted       | Yes         | Dynamic | -      |

---

### Containers

List of all Container-as-a-Service platform (likely Docker and Podman containers) <sup>[1](#status)</sup>

| Name                                                                  | Minimal plan                                                                   | Trial       | Free                   | Open Source |
|-----------------------------------------------------------------------|--------------------------------------------------------------------------------|-------------|------------------------|-------------|
| [Google Run](https://cloud.google.com/run)                            | [Pay-as-you-Go](https://cloud.google.com/run/pricing) (0.4 \$/m req)           | No          | 2M invocations / month |             |
| [Zenifra](https://www.zenifra.com/en)                                 | [Static](https://www.zenifra.com/en/pricing) (R$ 5.90/m)                       | No          | 1 app 24/7, 512 MB RAM |             |
| [Deployka](https://deployka.dev)                                      | [Nano](https://deployka.dev/en/pricing) (1.09 \$/m)                            | 30-Day      | No                     |             |
| [Fly.io Machines](https://fly.io/machines)                            | [shared-cpu-1x](https://fly.io/pricing) (2.19 \$/m)                            | No          | Yes ($5 / month)       |             |
| [Northflank](https://northflank.com)                                  | [Pay-as-you-Go](https://northflank.com/pricing) (2.7 \$/m)                     | No          | Developer Sandbox      |             |
| [Hostim.dev](https://hostim.dev)                                      | [sa-1-1](https://hostim.dev/pricing/) (€ 2.5/m)                                | 5-Day       | No                     |             |
| [The Vibe Hosting](https://thevibehosting.com)                        | [Pay-as-you-Go](https://thevibehosting.com/pricing) (3.6 \$/m per GB RAM)      | No          | 512 MB 24/7, 1 GB disk |             |
| [podway](https://podway.io)                                           | [Mini](https://podway.io/apps) (4 \$/m)                                        | No          | 1 app                  |             |
| [SmallRun](https://www.smallrun.app)                                  | [App slot](https://www.smallrun.app/pricing) (4 \$/m)                          | 1-Day       | No                     |             |
| [Cloudflare Containers](https://developers.cloudflare.com/containers) | [Pay-as-you-Go](https://developers.cloudflare.com/containers/pricing) (5 \$/m) | No          | No                     |             |
| [DigitalOcean Platform][do-ref]                                       | [Pay-as-you-Go][do-ref] (5 \$/m)                                               | $200 credit | Yes                    |             |
| [Dockhold](https://dockhold.eu)                                       | Compute (5 \$/m)                                                               | -           | Always-on public apps  |             |
| [Ownkube](https://ownkube.io)                                         | [Personal](https://ownkube.io/pricing) (5 \$/m)                                | $5 credit   | No                     |             |
| [Rivet](https://rivet.dev)                                            | [Hobby](https://rivet.dev/pricing) (5 \$/m)                                    | No          | Yes                    |             |
| [Weeny Cloud](https://weeny.cloud)                                    | [Teeny](https://weeny.cloud/pricing) (5 \$/m)                                  | 7-Day       | Free (1 GB, sleeps)    |             |
| [DeployBase](https://deploybase.io)                                   | [Starter](https://deploybase.io/pricing) (6 \$/m)                              | No          | No                     |             |
| [Pethost](https://pethost.dev)                                        | [Starter](https://pethost.dev/#pricing) (€ 9.99/m)                             | No          | No                     |             |
| [SnapDeploy](https://snapdeploy.dev)                                  | [Always-On Small](https://snapdeploy.dev/pricing) (12 \$/m)                    | No          | 100 h / month          |             |

### Lambda

List of all Lambda(Serverless)-as-a-Service platform <sup>[1](#status)</sup>

| Name                                                                 | Minimal plan                                                                                         | Trial       | Free                   | Open Source |
|----------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|-------------|------------------------|-------------|
| [DigitalOcean Functions][do-ref]                                     | [Pay-as-you-Go][do-ref]                                                                              | $200 credit | Yes                    |             |
| [Azure Functions](https://azure.microsoft.com/products/functions)    | [Pay-as-you-Go](https://azure.microsoft.com/en-us/pricing/details/functions/#pricing) (0.2 \$/m req) | No          | 1M invocations / month |             |
| [AWS Lambda](https://aws.amazon.com/lambda)                          | [Pay-as-you-Go](https://aws.amazon.com/lambda/pricing) (0.2 \$/m req)                                | No          | 100K request / day     |             |
| [Google Functions](https://cloud.google.com/functions)               | [Pay-as-you-Go](https://cloud.google.com/functions/pricing) (0.4 \$/m req)                           | No          | 2M invocations / month |             |
| [Serverless Cloud](https://www.serverless.com/cloud)                 | [Pay-as-you-Go](https://www.serverless.com/pricing) (4 \$/m)                                         | No          |                        |             |
| [Cloudflare Workers](https://workers.cloudflare.com)                 | [Pay-as-you-Go](https://workers.cloudflare.com) (5 \$/m)                                             | No          | 1M request / month     |             |
| [Netlify Functions](https://www.netlify.com/platform/core/functions) | [Personal](https://www.netlify.com/pricing) (9 \$/m)                                                 | No          | 125K request / month   | Yes         |
| [Sherpa](https://www.sherpa.sh)                                      | [Hobby](https://www.sherpa.sh/pricing) (13.99 \$/m)                                                  | No          | Yes                    |             |
| [Deno Deploy](https://deno.com/deploy)                               | [Pro](https://deno.com/deploy/pricing) (20 \$/m)                                                     | No          | 1M requests / month    |             |
| [Vercel Edge](https://vercel.com/features/edge-functions)            | [Pro](https://vercel.com/pricing) (20 \$/m)                                                          | No          | 1M invocations / month |             |

---

### Node.js

List of all Node.js hosting platform <sup>[1](#status)</sup>

| Name                                                | Minimal plan                                                         | Trial  | Free                     | Open Source | Type | Lambda |
|-----------------------------------------------------|----------------------------------------------------------------------|--------|--------------------------|-------------|------|--------|
| [ESN Hosting](https://esnoffical.com)               | [Nano](https://panel.esnoffical.com/plans) (0.5 \$/m)                | No     | No                       |             | All  | No     |
| [FadeHost](https://fadehost.com/app-hosting)        | [Starter](https://fadehost.com/plans-and-limits) (2 \$/m)            | No     | Yes (1 app, 256 MB)      |             | All  | No     |
| [Fly.io](https://fly.io)                            | [shared-cpu-1x](https://fly.io/pricing) (2.19 \$/m)                  | No     | Yes ($5 / month)         |             | All  | No     |
| [Northflank](https://northflank.com)                | [Pay-as-you-Go](https://northflank.com/pricing) (2.7 \$/m)           | No     | Developer Sandbox        |             | All  | No     |
| [Cyclic](https://www.cyclic.sh) 🛑                  | [Usage Based](https://cyclic.sh/pricing) (3 \$/m)                    | No     | Yes (1 app)              |             | All  | Yes    |
| [Ownkube](https://ownkube.io)                       | [Personal](https://ownkube.io/pricing) (5 \$/m)                      | No     | No                       |             | All  | No     |
| [Railway](https://railway.com)                      | [Hobby](https://railway.com/pricing) (5 \$/m)                        | No     | No                       |             | All  | Yes    |
| [Qoddi](https://qoddi.com)                          | [XS](https://qoddi.com/pricing) (6 \$/m)                             | No     | Static-only              |             | All  | No     |
| [HostPresto](https://hostpresto.com/nodejs-hosting) | [Node.js starter](https://hostpresto.com/nodejs-hosting) (6.85 \$/m) | No     | No                       |             | All  | No     |
| [Glitch](https://glitch.com) 🛑                     | [Pro](https://glitch.com/pricing) (8 \$/m)                           | No     | Open-source ideas        |             | All  | ?      |
| [GearHost](https://www.gearhost.com)                | [Hobby](https://www.gearhost.com/pricing) (10 \$/m)                  | No     | Yes (1 App + 1 Database) |             | All  | No     |
| [Prisma Compute](https://www.prisma.io/compute)     | [Starter](https://www.prisma.io/pricing) (10 \$/m)                   | No     | Yes (1M req / month)     |             | All  | No     |
| [Simafri](https://www.simafri.com/en)               | [App Hosting 1](https://www.simafri.com/en/app-hosting) (10 \$/m)    | No     | No                       |             | All  | No     |
| [StormKit](https://www.stormkit.io)                 | [Starter](https://www.stormkit.io/#pricing) (20 \$/m)                | No     | Yes (1 App)              |             | All  | No     |
| [upsun](https://upsun.com)                          | [Professional](https://upsun.com/fixed-pricing)                      | ?      | No                       |             | All  | No     |
| [OpenShift](https://www.openshift.com)              | [Pay-as-you-Go](https://www.openshift.com/products/pricing)          | 30-day | No                       |             | All  | No     |

---

### Static

List of all static site hosting platform <sup>[1](#status)</sup>

| Name                                                             | Minimal plan                                             | Trial       | Free      | Open Source       | Type   | Lambda |
|------------------------------------------------------------------|----------------------------------------------------------|-------------|-----------|-------------------|--------|--------|
| [BrewPage](https://brewpage.app)                                 | -                                                        | No          | Yes       |                   | Static | No     |
| [FreeKit](https://freekit.dev)                                   | -                                                        | No          | Yes       |                   | Static | No     |
| [Github Pages](https://pages.github.com)                         | -                                                        | No          | Yes       |                   | Static | No     |
| [MyVibe](https://myvibe.so)                                      | -                                                        | No          | Yes       |                   | Static | No     |
| [Rollout](https://rollout.run)                                   | -                                                        | No          | Yes       |                   | Static | No     |
| [Sevalla Static Sites](https://sevalla.com/static-site-hosting)  | -                                                        | No          | Yes       |                   | Static | No     |
| [PlayNHost](https://playnhost.com)                               | [Web](https://playnhost.com/website-hosting) (1.49 \$/m) | No          | No        |                   | Static | No     |
| [deed.page](https://deed.page)                                   | [Hobby](https://deed.page/pricing) (3 \$/m)              | No          | Yes       |                   | Static | No     |
| [Sobolak Hosting](https://sobolak.org)                           | [Starter](https://sobolak.org) (3 \$/m)                  | No          | 1 site    |                   | Static | No     |
| [Pagehaus](https://pagehaus.app)                                 | [Personal](https://pagehaus.app/pricing) (4 \$/m)        | No          | Yes       |                   | Static | No     |
| [Livops](https://livops.dev)                                     | [Hobby](https://livops.dev/en/docs/pricing) (4 \$/m)     | No          | Yes       |                   | Static | No     |
| [DigitalOcean Platform][do-ref]                                  | [Pay-as-you-Go][do-ref] (5 \$/m)                         | $200 credit | Yes       |                   | Static | No     |
| [Handoff](https://handoff.host)                                  | [Pro](https://handoff.host/#pricing) (5 \$/m)            | No          | Yes       |                   | Static | No     |
| [harvis.dev](https://harvis.dev)                                 | [Usage-based](https://harvis.dev/pricing) (5 \$/m)       | No          | Yes       |                   | Static | No     |
| [Reliant](https://reliantlabs.io)                                | [Pay-as-you-Go](https://reliantlabs.io/pricing) (5 \$/m) | No          | 1 site    |                   | Static | No     |
| [tiiny.host](https://tiiny.host)                                 | [Tiny](https://tiiny.host) (5 \$/m)                      | No          | No        |                   | Static | No     |
| [droply](https://droply.so)                                      | [Starter](https://droply.so/pricing) (6 \$/m)            | 7 days      | 1 project |                   | Static | No     |
| [Qoddi](https://qoddi.com)                                       | [XS](https://qoddi.com/pricing) (6 \$/m)                 | No          | 3 apps    |                   | Static | No     |
| [Stacktree](https://stacktr.ee)                                  | [Pro](https://stacktr.ee/pricing) (8 \$/m)               | No          | Yes       |                   | Static | No     |
| [PreviewShip](https://previewship.com)                           | [Pro](https://previewship.com/#pricing) (8.10 \$/m)      | 1 day       | Yes       |                   | Static | No     |
| [Benchlight](https://benchlight.dev)                             | [Own address](https://benchlight.dev/pricing) (9 \$/m)   | 14 days     | Yes       |                   | Static | No     |
| [Netlify](https://www.netlify.com)                               | [Personal](https://www.netlify.com/pricing) (9 \$/m)     | No          | Yes       | Yes               | Static | Yes    |
| [Statpio](https://statpio.com)                                   | [Solo Pro](https://statpio.com/pricing) (9 \$/m)         | No          | 1 website |                   | Static | No     |
| [FileShare Pro](https://file-share-pro.com)                      | [Pro](https://file-share-pro.com/pricing) (10 \$/m)      | No          | Yes       |                   | Static | No     |
| [Layero](https://layero.ru)                                      | [Pro](https://layero.ru/pricing) (12.69 \$/m)            | No          | Yes       |                   | Static | No     |
| [Sherpa](https://www.sherpa.sh)                                  | [Hobby](https://www.sherpa.sh/pricing) (13.99 \$/m)      | No          | Yes       |                   | Static | Yes    |
| [dAppling Network](https://dappling.network)                     | [Grow](https://www.dappling.network) (20 \$/user/m)      | No          | Yes       |                   | Static | No     |
| [Vercel](https://vercel.com)                                     | [Pro](https://vercel.com/pricing) (20 \$/m)              | No          | Yes       | Increase resource | Static | Yes    |
| [appwrite Sites](https://appwrite.io/products/sites)             | [Pro](https://appwrite.io/pricing) (25 \$/m)             | No          | Yes       | Yes               | Static | No     |
| [Cloudflare Pages](https://pages.cloudflare.com)                 | [Pro](https://pages.cloudflare.com) (25 \$/m)            | No          | Yes       |                   | Static | No     |
| [Shipvela](https://shipvela.com)                                 | [Pro](https://shipvela.com/#pricing) (29 \$/m)           | No          | Hobby     |                   | Static | No     |
| [tinacms](https://tina.io)                                       | [Team](https://tina.io/pricing) (29 \$/user/m)           | No          | -         |                   | Static | No     |
| [ZeroDeploy](https://zerodeploy.dev)                             | [Pro](https://zerodeploy.dev) (29 \$/m)                  | No          | Yes       |                   | Static | No     |
| [Surge](https://surge.sh)                                        | [Surge Professional](https://surge.sh/pricing) (30 \$/m) | No          | Yes       |                   | Static | No     |
| [AWS Amplify](https://aws.amazon.com/amplify)                    | [Pay-as-you-Go](https://aws.amazon.com/amplify/pricing)  | No          | Yes (5Gb) |                   | Static | ?      |
| [Firebase Hosting](https://firebase.google.com/products/hosting) | [Pay-as-you-Go](https://firebase.google.com/pricing)     | No          | Yes       |                   | Static | No     |

---

### WordPress

List of Wordpress hosting <sup>[1](#status)</sup>

| Name                                    | Minimal Plan                                                                   | Trial   | Free | Open Source |
|-----------------------------------------|--------------------------------------------------------------------------------|---------|------|-------------|
| [FasterHost](https://www.fasterhost.in) | [WordPress Spark](https://www.fasterhost.in/wordpress-hosting.php) (1.06 \$/m) | No      |      |             |
| [Sobolak Hosting](https://sobolak.org)  | [Starter](https://sobolak.org/wordpress) (3 \$/m)                              | No      |      |             |
| [Simafri](https://www.simafri.com/en)   | [Perso](https://www.simafri.com/en/web-hosting) (4 \$/m)                       | No      |      |             |
| [EasyWP](https://www.easywp.com)        | [Starter](https://www.easywp.com/pricing) (9.88 \$/m)                          | 1-Month |      |             |
| [MoodLensAI](https://moodlensai.com)    | [Builder](https://moodlensai.com/pricing) (10 \$/m)                            | 1-Day   |      |             |
| [Flywheel](https://getflywheel.com)     | [Tiny](https://getflywheel.com/pricing) (15 \$/m)                              | No      |      |             |
| [Zabhost](https://zabhost.com) ⚠️       | [Starter](https://zabhost.com/pricing) (20 \$/m)                               | No      |      |             |
| [WP Engine](https://wpengine.com)       | [Startup](https://wpengine.com/plans) (30 \$/m)                                | No      |      |             |
| [Kinsta](https://kinsta.com)            | [Single 20GB](https://kinsta.com/pricing) (35 \$/m)                            | 1-Month |      |             |

---

### VPS

List of all Virtual Private Server <sup>[1](#status)</sup>

| Name                                              | Minimal plan                                                                  | Trial              | Free                  | Open Source      |
|---------------------------------------------------|-------------------------------------------------------------------------------|--------------------|-----------------------|------------------|
| [MrVM](https://mrvm.net)                          | [LXC-256](https://mrvm.net/lxc) (€ 0.5/m)                                     | No                 | No                    |                  |
| [OVHCloud](https://www.ovhcloud.com)              | [Starter](https://www.ovhcloud.com/en/vps) (0.97 \$/m)                        | No                 |                       |                  |
| [ZAP CLOUD](https://zapcloud.dev)                 | [Micro 1c1g](https://zapcloud.dev/pricing) (0.99 \$/m)                        | No                 | No                    |                  |
| [4VPS][4vps-ref]                                  | [See pricing][4vps-ref] (1.5 \$/m)                                            | No                 | No                    |                  |
| [AdminVPS][adminvps-ref]                          | [Lite](https://adminvps.ru/vps/vps_russia.php) (1.8 \$/m)                     | No                 | No                    |                  |
| [CloudCone][cloudcone-ref]                        | [VPS Plan 1][cloudcone-ref] (1.8 \$/m)                                        | No                 | No                    |                  |
| [RackNerd][racknerd-ref]                          | [See pricing](https://www.racknerd.com/kvm-vps) (1.92 \$/m)                   | No                 | No                    |                  |
| [BuyVM](https://buyvm.net)                        | [Slice 512](https://buyvm.net/kvm-dedicated-server-slices) (2 \$/m)           | No                 | No                    |                  |
| [IONOS](https://ionos.com)                        | [See plans](https://ionos.com/hosting/vps) (2 \$/m)                           | No                 | No                    |                  |
| [VDSina][vdsina-ref]                              | Standard (2.1 \$/m)                                                           | No                 | No                    |                  |
| [VScale](https://www.vscale.io)                   | [See pricing](https://vscale.io/cloud/instances/order) (~2.15 \$/m)           | No                 |                       |                  |
| [fly.io](https://fly.io)                          | [shared-cpu-1x](https://fly.io/pricing) (2.19 \$/m)                           | No                 | Yes ($5 / month)      |                  |
| [beget](https://beget.com)                        | [Pricing](https://beget.com/en/vps) (€ 2.09/m)                                |                    |                       |                  |
| [FirstVDS][firstvds-ref]                          | Прогрев (2.5 \$/m)                                                            | No                 | No                    |                  |
| [LandVPS](https://landvps.ru)                     | [UFA-1](https://landvps.ru/vps) (2.5 \$/m)                                    | No                 | No                    |                  |
| [Vultr][vultr-ref]                                | Regular Performance (2.5 $/m)                                                 | $300 credit        | No                    |                  |
| [RuVDS][ruvds-ref]                                | Start->Start (2.6 \$/m)                                                       | 3-day              | No                    |                  |
| [U1-Host][u1-host-ref]                            | [DE-PROMO][u1-host-ref] (€ 2.31/m)                                            | No                 | No                    |                  |
| [aruba Cloud](https://www.cloud.it)               | [STARTER](https://www.cloud.it/vps.aspx) (€ 2.49/m)                           | No                 | No                    |                  |
| [FREAKHOSTING](https://freakhosting.com/vps/)          | [BVPS-1](https://freakhosting.com/budget-vps/) (€ 2.49/m)                     | No                 | No                    |                  |
| [HostSailor](https://hostsailor.com)              | [Mini sailor](https://hostsailor.com/vps-hosting/kvm-vps) (3 \$/m)            | No                 | No                    |                  |
| [InterServer](https://www.interserver.net)        | [1 Slice](https://www.interserver.net/vps) (3 \$/m)                           | No                 | No                    |                  |
| [ihc][ihc-ref]                                    | ssdVPS:1 (3.23 \$/m)                                                          | 3-day              | No                    |                  |
| [TimeWeb Cloud](https://cloud.timeweb.com) ❌     | Danny (3.25 \$/m)                                                             | No                 | No                    |                  |
| [LightSail](https://aws.amazon.com/lightsail)     | [See plans](https://aws.amazon.com/lightsail/pricing) (3.5 \$/m)              | 3-Month            | No                    | Unlimited cloud? |
| [UpCloud][upcloud-ref] ✅                         | Starter (€ 3/m)                                                               | -                  | $25 credit            |                  |
| [Waicore][waicore-ref]                            | Germany EP1 (€ 3/m)                                                           | No                 | No                    |                  |
| [EliteStarHosting](https://elitestarhosting.com)  | [2GB Intel Xeon](https://elitestarhosting.com/en/vps-hosting) (€ 3/m)         | No                 | No                    |                  |
| [netcup](https://www.netcup.com)                  | [VPS 250 G11s](https://www.netcup.com/en/server/vps) (€ 3.35/m)               | No                 | No                    |                  |
| [Scaleway](https://www.scaleway.com)              | [Stardust1-s](https://www.scaleway.com/en/pricing) (€ 3.35/m)                 | No                 | No                    |                  |
| [Arct Cloud](https://www.arct.cloud/pricing)      | [Pricing](https://www.arct.cloud/pricing) (3.89 \$/m)                         | No                 | No                    |                  |
| [DigitalOcean][do-ref]                            | Standard 512MiB (4 \$/m)                                                      | $200 credit        | No                    |                  |
| [Kamatera](https://www.kamatera.com) ⛔️           | Simple (4 \$/m)                                                               | 30-day             |                       |                  |
| [VPSServer](https://www.vpsserver.com)            | [Starter](https://www.vpsserver.com/plans) (4 \$/m)                           | 30-day             | $100 credit           |                  |
| [RuVPS](https://ruvps.net)                        | [VPS-1](https://ruvps.net/en/vps) (4.5 \$/m)                                  | No                 | No                    |                  |
| [Hetzner](https://www.hetzner.com) ⛔️             | [See plans](https://www.hetzner.com/cloud) (€ 4/m)                            | No                 | No                    |                  |
| [DataCheap](https://en.datacheap.ru)              | [LINUX](https://en.datacheap.ru/services/arenda-vps-vds-serverov) (4.91 \$/m) | No                 | No                    |                  |
| [Fasting Host](https://fasting.host)              | [Performance Nano](https://fasting.host/performance-cloud-vps) (4.99 \$/m)    | No                 | No                    |                  |
| [Simafri](https://www.simafri.com/en)             | [VPS Pro 1](https://www.simafri.com/en/vps) (5 \$/m)                          | No                 | No                    |                  |
| [Akamai Cloud][linode-ref] ✅                     | [Nanode 1GB][linode-ref] (5 \$/m)                                             | $100 credit        | No                    |                  |
| [Rackgenius](https://rackgenius.com)              | [2GB Value KVM VPS](https://rackgenius.com/vps) (5 \$/m)                      | No                 | No                    |                  |
| [SSD Nodes](https://www.ssdnodes.com) ⛔️          | [KVM / Small](https://www.ssdnodes.com/pricing) (5 \$/m)                      | 14-day refund only | No                    |                  |
| [RX-NAME](https://rx-name.net)                    | [VM-1Gs](https://rx-name.net/vps) (5.08 \$/m)                                 | 14-day             |                       |                  |
| [Contabo](https://contabo.com/en/vps)             | [See pricing](https://contabo.com/en/pricing) (€ 4.40/m)                      | No                 | No                    |                  |
| [Serverspace](https://serverspace.io)             | [vStack](https://serverspace.io/pricing) (€ 4.63/m)                           | No                 | No                    |                  |
| [aeza][aeza-ref]                                  | [Shared ALBs-1](https://aeza.net/virtual-servers) (€ 4.94/m)                  |                    |                       |                  |
| [VMHeaven](https://vmheaven.io)                   | [Standard KVM 1](https://vmheaven.io/standard-kvm) (€ 4.99/m)                 | No                 | No                    |                  |
| [alwaysdata](https://www.alwaysdata.com/en)       | [Plus](https://www.alwaysdata.com/en/offers) (€ 5/m)                          | No                 | Yes                   |                  |
| [Evolution Host](https://evolution-host.com)      | [Starter](https://evolution-host.com/vps) (€ 5/m)                             | No                 | No                    |                  |
| [AlfaHost](https://alfahost.io)                   | [Pricing](https://alfahost.io/?tab=vps) (6 \$/m)                              | No                 | No                    |                  |
| [CloudTTK](https://cloud.ttk.ru)                  | [VMWare](https://cloud.ttk.ru/infrastructure/#uc-tab2) (6 \$/m)               | No                 | No                    |                  |
| [GreenCloud](https://greencloudvps.com)           | [SSDKVM-1](https://greencloudvps.com/budget-kvm-vps.php) (6 \$/m)             | No                 | No                    |                  |
| [FFxF](https://ffxf.net)                          | [Nano](https://ffxf.net/pricing) (6.05 \$/m)                                  | $3.56 credit       | No                    |                  |
| [ServerExpress](https://server.express/vps)       | [Starter](https://server.express/vps) (6.39 \$/m)                             | No                 | No                    |                  |
| [Hyonix](https://hyonix.com)                      | HS-1 (6.5 \$/m)                                                               | No                 | No                    |                  |
| [Megahost](https://megahost.kz/vps)               | [SSD-mini](https://megahost.kz/vps) (6.5 \$/m)                                | No                 | No                    |                  |
| [Adaptable](https://adaptable.io)                 | Hobby (7 \$/m)                                                                | No                 | Public-repos only     |                  |
| [FasterHost](https://www.fasterhost.in)           | [Starter](https://www.fasterhost.in/vps-hosting.php) (7.07 \$/m)              | No                 | No                    |                  |
| [Cloudzy](https://cloudzy.com)                    | [Basic](https://cloudzy.com/pricing) (7.48 \$/m)                              | 14-day             | No                    |                  |
| [Hostworld](https://hostworld.uk)                 | [See pricing](https://hostworld.uk/ssd-vps) (9.58 \$/m)                       | No                 | No                    |                  |
| [rdp.monster][rdp-monster-ref]                    | [Basic](https://rdp.monster) (€ 9/m)                                          | No                 | No                    |                  |
| [TovaHub](https://tovahub.com)                    | [Core 4 EU](https://tovahub.com/pricing/) (9.90 \$/m)                         | No                 | No                    |                  |
| [NoctHost](https://nocthost.com)                  | [Micro](https://nocthost.com/pricing) (10 \$/m)                               | No                 | No                    |                  |
| [CloudSigma](https://cloudsigma.com)              | [Small-2](https://cloudsigma.com/pricing) (12 \$/m)                           | 7-day              | No                    |                  |
| [VPSBG](https://www.vpsbg.eu)                     | [Pricing](https://www.vpsbg.eu/cloud-vps) (€ 12.50/m)                         | No                 | No                    |                  |
| [Hostinger](https://hostinger.com)                | [KVM 1](https://hostinger.com/vps-hosting) (14 \$/m)                          | No                 | No                    |                  |
| [DotMoose](https://dotmoose.com/vps)              | [VPS 2](https://dotmoose.com/vps) (14.44 \$/m)                                | No                 | No                    |                  |
| [Valebyte](https://valebyte.com)                  | [VPS-1](https://valebyte.com/en/pricing) (15 \$/m)                            | No                 | No                    |                  |
| [DarkVPS](https://darkvps.pro)                    | [See plans](https://darkvps.pro/#pricing) (€ 15/m)                            | No                 | No                    |                  |
| [Hosting](https://hosting.com)                    | [VPS XS](https://hosting.com/hosting/vps-hosting/unmanaged/linux) (20 \$/m)   | No                 | No                    |                  |
| [ScalaHosting](https://www.scalahosting.com)      | [Build #1](https://www.scalahosting.com/linux-vps-hosting.html) (24.95 \$/m)  | No                 | No                    |                  |
| [Buddy Sandboxes](https://buddy.works/sandboxes)  | [Pro](https://buddy.works/pricing) (29 \$/m)                                  | 14-day             | $1 credit / month     |                  |
| [Squish](https://squish.co/hosting)               | [Nook](https://squish.co/hosting) (30 \$/m)                                   | No                 | No                    |                  |

---

### Database

List of all managed databases <sup>[1](#status)</sup>

| Name                                                            | Type                   | Minimal plan                                                                                     | Trial        | Free             | Open Source |
|-----------------------------------------------------------------|------------------------|--------------------------------------------------------------------------------------------------|--------------|------------------|-------------|
| [Zenifra](https://www.zenifra.com/en)                           | PostgreSQL             | [DB-Starter](https://www.zenifra.com/en/pricing) (R$ 11.90/m)                                    | Yes          | 1GB Storage      |             |
| [Bot-Hosting.net](https://bot-hosting.net/database-hosting)     | Any                    | [Starter](https://bot-hosting.net/pricing) (2.29 \$/m)                                           | No           | 512Mb Storage    |             |
| [Filess](https://filess.io)                                     | Any                    | [Basic](https://filess.io/#pricing) (€ 3/m)                                                      | No           | 10Mb Storage     |             |
| [Fly.io Managed Postgres](https://fly.io/mpg)                   | PostgreSQL             | [Developer](https://fly.io/pricing) (4 \$/m)                                                     | No           | Yes ($5 / month) |             |
| [Ownkube](https://ownkube.io)                                   | PostgreSQL             | [DB 0.5](https://ownkube.io/pricing) (4 \$/m)                                                    | $5 credit    | No               |             |
| [alwaysdata](https://www.alwaysdata.com/en)                     | Any                    | [Plus](https://www.alwaysdata.com/en/offers) (€ 5/m)                                             | No           | Yes              |             |
| [freedb.tech](https://freedb.tech)                              | MySQL                  | [PRO](https://freedb.tech) (5 \$/m)                                                              | No           | Yes              |             |
| [neon](https://neon.tech)                                       | PostgreSQL             | [Launch](https://neon.tech/pricing) (5 \$/m)                                                     | No           | Yes              |             |
| [PlanetScale](https://planetscale.com)                          | MySQL/PostgreSQL       | [PS-5](https://planetscale.com/pricing) (5 \$/m)                                                 | No           | No               |             |
| [Railway](https://railway.app)                                  | Any                    | [Usage](https://railway.app/pricing) (5 \$/m)                                                    | No           |                  |             |
| [Redis Cloud](https://redis.com/redis-enterprise-cloud)         | Redis                  | [Fixed](https://redis.com/redis-enterprise-cloud/pricing) (5 \$/m)                               | No           | 30Mb storage     |             |
| [Turso](https://turso.tech)                                     | SQLite                 | [Developer](https://turso.tech/pricing) (5 \$/m)                                                 | No           | Yes              |             |
| [Zektor](https://zektor.io)                                     | PostgreSQL/MariaDB     | [AKPG-5](https://zektor.io/pricing) (€ 5/m)                                                      | 7-Day        | No               |             |
| [clever cloud](https://www.clever-cloud.com/postgresql-hosting) | Any                    | [XXS Small Space](https://www.clever-cloud.com/postgresql-hosting) (€ 5.25/m)                    | No           | 10-256Mb storage |             |
| [Scalingo](https://scalingo.com/databases)                      | Any                    | [Starter 512M](https://scalingo.com/pricing) (€ 7.2/m)                                           | No           | Yes              |             |
| [beget](https://beget.com)                                      | MySQL/PostgreSQL       | [Pricing](https://beget.com/en/cloud/dbaas-postgresql) (€ 8.65/m)                                | No           | No               |             |
| [xata](https://xata.io)                                         | PostgreSQL             | [Pay-as-you-Go](https://xata.io/pricing) (9 \$/m)                                                | No           | No               |             |
| [Prisma Postgres](https://www.prisma.io/postgres)               | PostgreSQL             | [Starter](https://www.prisma.io/pricing) (10 \$/m)                                               | No           | 1Gb storage      |             |
| [FFxF](https://ffxf.net/databases)                              | Any                    | [1 GB](https://ffxf.net/pricing) (10.39 \$/m)                                                    | $3.56 credit | No               |             |
| [Aiven][aiven-ref]                                              | Any                    | Hobbyist (12 \$/m)                                                                               | Cloud        | `do-nyc` plans   |             |
| [DigitalOcean Database][do-ref]                                 | Any                    | [Pay-as-you-Go][do-ref] (15 \$/m)                                                                | $200 credit  | No               |             |
| [Vultr Database][vultr-ref]                                     | Any                    | [Pay-as-you-Go][vultr-ref] (15 \$/m)                                                             | $300 credit  | No               |             |
| [Nile](https://www.thenile.dev)                                 | PostgreSQL             | [Pro](https://www.thenile.dev/pricing) (15 \$/m)                                                 | No           | Yes              |             |
| [Supabase Database](https://supabase.com/database)              | PostgreSQL             | [Pro](https://supabase.com/pricing) (25 \$/m)                                                    | No           | 500Mb storage    |             |
| [Convex](https://convex.dev)                                    | ?                      | [Professional](https://convex.dev/plans) (25 \$/m)                                               | No           | Starter plan     |             |
| [Rivestack](https://rivestack.io)                               | PostgreSQL             | [Starter](https://rivestack.io/#pricing) (35 \$/m)                                               | No           | 500Mb Storage    |             |
| [Atlas](https://www.mongodb.com/atlas/database)                 | MongoDB                | [Dedicated](https://www.mongodb.com/pricing) (57 \$/m)                                           | No           | Shared plan      |             |
| [Koyeb Database](https://www.koyeb.com/docs/databases)          | PostgreSQL             | [Startup](https://koyeb.com/pricing) (79 \$/m)                                                   | No           | 1Gb storage      |             |
| [Upstash](https://upstash.com)                                  | Redis+Kafka            | Pay-as-you-Go                                                                                    | No           | 10K commands/day |             |
| [TiDB Serverless](https://www.pingcap.com/tidb-serverless)      | MySQL                  | [Pay-as-you-Go](https://www.pingcap.com/tidb-serverless-pricing-details)                         | No           | 5GB & 50M req/m  |             |
| [realm](https://realm.io)                                       | SQLite alternative     | [Pay-as-you-Go](https://www.mongodb.com/docs/atlas/app-services/billing/#std-label-billing-sync) | No           | 1M req or 500 hr |             |
| [yugabyteDB](https://www.yugabyte.com)                          | PostgreSQL             | [Standard](https://www.yugabyte.com/pricing) (125 \$/m)                                          | No           | Self-hosted      |             |
| [DBHub.io](https://dbhub.io)                                    | SQLite                 | Free                                                                                             | No           | Free tier        |             |
| [CockroachDB](https://www.cockroachlabs.com)                    | PostgreSQL alternative | [Dedicated](https://www.cockroachlabs.com/pricing) (295 \$/m)                                    | 30-Day       | 1M req & 10 GiB  |             |
| [PocketBase](https://pocketbase.io)                             | ?                      | Self-hosted                                                                                      | No           | Self-hosted      |             |

---

### GPU Cloud

List of all GPU renting/hosting providers <sup>[1](#status)</sup>

> Minimal plan and/or price is referred for single (1x) GPU per hour and GPU should be RTX 3090 or similar performance

| Name                                                        | Minimal plan                                                           | Trial       | Free | Open Source |
|-------------------------------------------------------------|------------------------------------------------------------------------|-------------|------|-------------|
| [Featherless](https://featherless.ai)                       | [Lite](https://featherless.ai/#pricing) (10 \$/m)                      |             |      |             |
| [clore][clore-ref]                                          | [Pricing][clore-ref] (1.2 \$/day)                                      | No          |      |             |
| [Lightning](https://lightning.ai)                           | [Pricing](https://lightning.ai/pricing) (50 \$/m)                      | No          | Yes  |             |
| [OctaSpace](https://octa.space)                             | [Pricing](https://console.octa.space/marketplace/compute) (0.12 \$/h)  | No          |      |             |
| [VastAI][vastai-ref]                                        | [Pricing](https://vast.ai/pricing) (0.15 \$/h)                         | No          |      |             |
| [Lium](https://lium.io/?utm_source=awesome-hosting)         | [Pricing](https://lium.io/pricing) (0.16 \$/h)                         | No          |      |             |
| [Salad](https://salad.com)                                  | [Pricing](https://salad.com/pricing) (0.2 \$/h)                        | No          |      |             |
| [TensorDock](https://tensordock.com)                        | [Pricing](https://tensordock.com/cloud-gpus) (0.2 \$/h)                | No          |      |             |
| [Novita](https://novita.ai)                                 | [Pricing](https://novita.ai/gpu-instance/pricing) (0.21 \$/h)          | $20 credit  |      |             |
| [CloudGPU](https://cloudgpu.app)                            | [Pricing](https://cloudgpu.app/pricing) (0.21 \$/h)                    | No          |      |             |
| [CoreHu](https://corehu.com)                                | [Pricing](https://corehu.com/gpu-prices) (0.21 \$/h)                   | No          |      |             |
| [RunPod][runpod-ref]                                        | [Pricing][runpod-ref] (0.22 \$/h)                                      | $5 credit   |      |             |
| [Runcrate](https://www.runcrate.ai)                         | [Pricing](https://www.runcrate.ai/pricing) (0.23 \$/h)                 | No          |      |             |
| [Akash](https://akash.network)                              | [Pricing](https://akash.network/pricing/gpus) (0.26 \$/h)              |             |      |             |
| [GPYou](https://gpyou.ai)                                   | [Pricing](https://gpyou.ai/gpus) (0.26 \$/h)                           |             |      |             |
| [gpu.nz](https://gpu.nz/en)                                 | [Pricing](https://gpu.nz/en/pricing) (0.31 \$/h)                       | No          |      |             |
| [CUDO Compute](https://www.cudocompute.com)                 | [Pricing](https://www.cudocompute.com/gpu-rental) (0.35 \$/h)          | No          |      |             |
| [EmpirioLabs AI](https://empiriolabs.ai)                    | [Pricing](https://empiriolabs.ai/gpu-cloud) (0.35 \$/h)                | No          |      |             |
| [CloudTTK](https://cloud.ttk.ru)                            | [Pricing](https://cloud.ttk.ru/computing) (0.38 \$/h)                  | No          |      |             |
| [dCompute](https://dcompute.cloud)                          | [Pricing](https://dcompute.cloud) (0.38 \$/h)                          |             |      |             |
| [CloudRift](https://www.cloudrift.ai)                       | [Pricing](https://www.cloudrift.ai/pricing) (0.39 \$/h)                |             |      |             |
| [Apidly](https://apidly.com)                                | [Pricing](https://apidly.com/pricing)                                  | No          |      |             |
| [VDSina][vdsina-ref]                                        | L4 (0.43 \$/h)                                                         | No          |      |             |
| [Jarvislabs](https://jarvislabs.ai)                         | [Pricing](https://jarvislabs.ai/pricing) (0.44 \$/h)                   | No          |      |             |
| [Valdi](https://valdi.ai)                                   | [Pricing](https://valdi.ai) (0.45 \$/h)                                | No          |      |             |
| [AIME](https://aime.info)                                   | [Pricing](https://aime.info/en/gpucloud) (0.49 \$/h)                   | No          |      |             |
| [LambdaLabs](https://lambdalabs.com)                        | [Pricing](https://lambdalabs.com/service/gpu-cloud) (0.5 \$/h)         | No          |      |             |
| [Shadeform](https://www.shadeform.ai)                       | [Pricing](https://www.shadeform.ai/#pricing) (0.5 \$/h)                | No          |      |             |
| [Hyperstack](https://www.hyperstack.cloud)                  | [Pricing](https://www.hyperstack.cloud/gpu-pricing) (0.5 \$/h)         | No          |      |             |
| [Modal](https://modal.com)                                  | [Pricing](https://modal.com/pricing) (0.59 \$/h)                       | No          |      |             |
| [FluidStack](https://fluidstack.io)                         | [Pricing](https://fluidstack.io/pricing) (0.59 \$/h)                   | No          |      |             |
| [MLGPU](https://mlgpu.ru)                                   | [Pricing](https://mlgpu.ru/#pricing) (0.63 \$/h)                       | 3-day       |      |             |
| [Meshive](https://meshive.ai)                               | [Pricing](https://meshive.ai/gpus/rtx-5090) (0.65 \$/h)                | No          |      |             |
| [Parasail](https://www.saas.parasail.io/i/perskn6ipykbqr9w) | [Pricing](https://www.saas.parasail.io/pricing) (0.65 \$/h)            | $10 credit  |      |             |
| [Seimaxim](https://seimaxim.com)                            | [Pricing](https://seimaxim.com/dedicated-servers/gpu) (480 \$/m)       | No          |      |             |
| [beam](https://beam.cloud)                                  | [Pricing](https://www.beam.cloud/pricing) (0.68 \$/h)                  | No          |      |             |
| [Cloud4U](https://cloud4u.com)                              | [Pricing](https://cloud4u.com/cloud-hosting/gpu) (0.69 \$/h)           | No          |      |             |
| [NoctHost](https://nocthost.com/gpu-vps)                    | [Pricing](https://nocthost.com/gpu-vps) (0.73 \$/h)                    | No          |      |             |
| [CoreWeave](https://coreweave.com)                          | [Pricing](https://coreweave.com/gpu-cloud-pricing) (0.77 \$/h)         | No          |      |             |
| [Thunder Compute](https://thundercompute.com)               | [Pricing](https://thundercompute.com/pricing) (0.78 \$/h)              | No          |      |             |
| [GPUwerk](https://gpuwerk.com)                              | [Pricing](https://gpuwerk.com/pricing) (0.79 \$/h)                     | No          |      |             |
| [Northflank](https://northflank.com)                        | [L4](https://northflank.com/pricing) (0.8 \$/h)                        | No          |      |             |
| [TitanGPU](https://titangpu.com)                            | [Pricing](https://titangpu.com/#pricing) (€ 0.69/h)                    | No          |      |             |
| [LeaderGPU](https://leadergpu.com)                          | [Pricing](https://leadergpu.com/#chose-best) (€ 523.38/m)              | No          |      |             |
| [Baseten](https://www.baseten.co)                           | [Pricing](https://www.baseten.co/pricing) (0.84 \$/h)                  | $5 credit   |      |             |
| [Verda](https://verda.com)                                  | [Pricing](https://verda.com/products) (0.91 \$/h)                      |             |      |             |
| [Qoddi](https://qoddi.com)                                  | [GPU-XS](https://qoddi.com/pricing) (0.98 \$/h)                        | No          |      |             |
| [Lyceum](https://lyceum.technology)                         | [Pricing](https://lyceum.technology) (1.05 \$/m)                       |             |      |             |
| [crusoe](https://crusoe.ai)                                 | [Pricing](https://crusoe.ai/cloud) (1.1 \$/h)                          | No          |      |             |
| [Lepton](https://www.lepton.ai)                             | [Pricing](https://www.lepton.ai/pricing) (1.21 \$/h)                   | No          |      |             |
| [Render Network](https://rendernetwork.com)                 | [Pricing](https://rendernetwork.com/pricing) (€ 1/m)                   |             |      |             |
| [ShaktiCloud](https://shakticloud.ai)                       | [Spark](https://shakticloud.ai/pricing.html) (1.52 \$/h)               | No          |      |             |
| [EverXCloud](https://everxcloud.ai)                         | [Pricing](https://everxcloud.ai/en/gpu/rtx-pro-6000-96gb) (1.77 \$/h)  | $5 credit   |      |             |
| [Nebius](https://nebius.com)                                | [Pricing](https://nebius.com/prices) (2 \$/h)                          | No          |      |             |
| [DigitalOcean][do-ref] ⚠️                                   | [Pricing][do-ref] (2.5 \$/h)                                           | $200 credit |      |             |
| [Friendli](https://friendli.ai)                             | [Pricing](https://friendli.ai/products/dedicated-endpoints) (2.9 \$/h) | $5 credit   |      |             |
| [NEOXIS](https://neoxis.ai)                                 | [3-month term](https://neoxis.ai/pricing) (11680 \$/m)                 | No          |      |             |
| [GMICloud](https://www.gmicloud.ai)                         | [Pricing](https://www.gmicloud.ai/pricing)                             |             |      |             |
| [Cerebrium](https://cerebrium.ai)                           | [Pricing](https://cerebrium.ai/pricing)                                |             |      |             |
| [Fal AI](https://fal.ai)                                    | [Pricing](https://fal.ai/pricing)                                      |             |      |             |

---

### LLM/Inference API

List of LLM/AI inference API's <sup>[1](#status)</sup>

#### AI Coding providers

See [AI Coding Providers](https://github.com/dalisoft/awesome-ai-coding?tab=readme-ov-file#providers) `[E]`

#### AI Coding subscriptions

See [AI Coding Subscriptions](https://github.com/dalisoft/awesome-ai-coding?tab=readme-ov-file#subscriptions) `[E]`

#### Proxy services

> The proxy services and providers are not guaranteed to being geninue nor legally.
> Please check your country and company legal terms before using these proxy services

| Name                                         | Minimal plan                                  | Trial | Usage       |
|----------------------------------------------|-----------------------------------------------|-------|-------------|
| [Cavoti][proxy-cavoti-ref]                   | [Pro][proxy-cavoti-ref] (0.50 \$/m)           | -     | $30 / month |
| [AICodeMirror](https://www.aicodemirror.com) | [PRO](https://www.aicodemirror.com) (2 \$/m)  | -     | -           |
| [aerolink][proxy-aerolink-ref]               | [Builder][proxy-aerolink-ref] (10 \$/m)       | -     | $140 / week |
| [ccapi][proxy-ccapi-ref]                     | [Pricing][proxy-cavoti-ref] (<= 93% off)      | -     | -           |
| [CCode](https://www.ccode.dev)               | [Pricing](https://www.ccode.dev) (<= 88% off) | -     | -           |
| [Packy][proxy-packy-ref]                     | [Pricing][proxy-packy-ref] (<= 71% off)       | -     | -           |
| [Code0][proxy-code0-ref]                     | [Pricing][proxy-code0-ref] (<= 65% off)       | -     | -           |
| [ClaudeAPI][proxy-claudeapi-ref]             | [Pricing][proxy-claudeapi-ref] (<= 20% off)   | -     | -           |
| [B AI](https://b.ai)                         | [Pricing](https://b.ai) (<= unknown)          | -     | -           |
| [VisionCoder](https://coder.visioncoder.cn)  | -                                             | -     | -           |

#### Tokens

> Minimal plan and/or price is referred for price per million token (input/output)
> for gpt-oss-120b

| Name                                          | Minimal plan                                                                  | Trial       | Free |
|-----------------------------------------------|-------------------------------------------------------------------------------|-------------|------|
| [Deepinfra](https://deepinfra.com)            | [Pricing](https://deepinfra.com/pricing) (0.037/0.17 \$/1M token)             | -           |      |
| [Novita](https://novita.ai)                   | [Pricing](https://novita.ai/pricing) (0.05/0.25 \$/1M token)                  | -           |      |
| [Isoquant](https://isoquant.ai)               | [Pricing](https://isoquant.ai) (0.07/0.20 \$/1M token)                        | -           | -    |
| [Baseten](https://www.baseten.co)             | [Pricing](https://www.baseten.co/pricing) (0.10/0.50 \$/1M token)             | $1 credit   |      |
| [GMICloud](https://www.gmicloud.ai)           | [Pricing](https://www.gmicloud.ai/en/models/maas) (0.10/0.50 \$/1M token)     |             |      |
| [Parasail](https://parasail.io)               | [Pricing](https://www.parasail.io/pricing) (0.10/0.75 \$/1M token)            | $10 credit  |      |
| [RunInfra](https://runinfra.ai)               | [Pricing](https://runinfra.ai/inference-api) (0.11/0.45 \$/1M token)          | -           | -    |
| [Friendli](https://friendli.ai)               | [Pricing](https://friendli.ai/pricing) (0.15/0.50 \$/1M token)                | -           |      |
| [Inco AI](https://inco.ai)                    | [Pricing](https://platform.inco.ai) (0.15/0.50 \$/1M token)                   | -           | -    |
| [LithosAI](https://lithosai.com)              | [Pricing](https://www.lithosai.com/pricing) (0.15/0.50 \$/1M token)           | -           | -    |
| [NodeHelix](https://nodehelix.io)             | [Pricing](https://nodehelix.io/pricing) (0.15/0.50 \$/1M token)               | -           | -    |
| [Prism](https://prisminference.com)           | [Pricing](https://prisminference.com/pricing) (0.15/0.50 \$/1M token)         | -           | -    |
| [ScitiX](https://scitix.ai)                   | [Pricing](https://scitix.ai/inference) (0.15/0.50 \$/1M token)                | -           | -    |
| [Fireworks.ai](https://fireworks.ai)          | [Pricing](https://fireworks.ai/pricing) (0.15/0.60 \$/1M token)               | $1 credit   |      |
| [Groq](https://groq.com)                      | [Pricing](https://groq.com/pricing) (0.15/0.60 \$/1M token)                   | -           | Yes  |
| [Nebius](https://nebius.com)                  | [Pricing](https://nebius.com/token-factory/prices) (0.15/0.60 \$/1M token)    | -           |      |
| [together.ai](https://together.ai)            | [Pricing](https://together.ai/pricing) (0.15/0.60 \$/1M token)                | $5 credit   |      |
| [AWS Bedrock](https://aws.amazon.com/bedrock) | [Pricing](https://aws.amazon.com/bedrock/pricing) (0.1545/0.6180 \$/1M token) | -           |      |
| [Replicate](https://replicate.com)            | [Pricing](https://replicate.com/openai/gpt-oss-120b) (0.18/0.72 \$/1M token)  | -           |      |
| [SambaNova](https://sambanova.ai)             | [Pricing](https://cloud.sambanova.ai/pricing) (0.22/0.59 \$/1M token)         | $5 credit   |      |
| [Aster](https://asterlab.ai)                  | [Pricing](https://asterlab.ai/inference) (0.30/1.20 \$/1M token)              | -           | -    |
| [Cerebras](https://www.cerebras.ai) ⛔️        | [Pricing](https://www.cerebras.ai/pricing) (0.35/0.75 \$/1M token)            | 200K tokens | Yes  |
| [wafer](https://wafer.ai)                     | [Pricing](https://www.wafer.ai) (0.60/3.60 \$/1M token)                       | -           |      |
| [Atlara](https://atlara.ai)                   | [Pricing](https://atlara.ai/pricing)                                          | -           | -    |
| [Atlas Cloud](https://www.atlascloud.ai)      | [Pricing](https://www.atlascloud.ai/pricing/models)                           | No          |      |
| [Chutes](https://chutes.ai)                   | [Pricing](https://chutes.ai/pricing)                                          | -           | -    |
| [EmpirioLabs AI](https://empiriolabs.ai)      | [Pricing](https://empiriolabs.ai/pricing)                                     | -           | -    |
| [nahcrof](https://ai.nahcrof.com) ❌          | [Pricing](https://ai.nahcrof.com/pricing)                                     | -           |      |
| [Nodecode](https://nodecode.ai)               | [Pricing](https://nodecode.ai/pricing)                                        | -           | -    |
| [Sciforium](https://sciforium.com)            | [Pricing](https://console.sciforium.com/on-demand)                            | -           | -    |
| [Wally](https://runwally.com)                 | [Pricing](https://runanywhere.ai)                                             | $5 credit   | -    |

#### Gateways

| Name                                                         | Minimal plan                                    | Trial     | Free |
|--------------------------------------------------------------|-------------------------------------------------|-----------|------|
| [BetterToken](https://bettertoken.ai/en/)                    | [Pricing](https://bettertoken.ai/en/pricing)    | -         | -    |
| [Cloudflare](https://www.cloudflare.com/products/ai-gateway) | -                                               | -         | -    |
| [HiAPI](https://hiapi.ai)                                    | [Pricing](https://hiapi.ai/en/pricing)          | $0.10     | -    |
| [NagaAI][naga-ai-ref]                                        | [Pricing](https://naga.ac/pricing)              | -         |      |
| [OpenRouter](https://openrouter.ai)                          | [Pricing](https://openrouter.ai/pricing)        | -         |      |
| [OrcaRouter](https://orcarouter.ai)                          | [Pricing](https://orcarouter.ai/pricing)        | $5 credit |      |
| [Outer Labs](https://outerlabs.ai)                           | [Pricing](https://outerlabs.ai/pricing)         | $5 credit | -    |
| [Requesty][requesty-ai-ref]                                  | [Pricing](https://www.requesty.ai/pricing)      | $6 credit |      |
| [SayGM](https://saygm.com)                                   | [Pricing](https://saygm.com/models)             | $1 credit | -    |
| [Surplus Intelligence](https://surplusintelligence.ai)       | [Pricing](https://surplusintelligence.ai)       | -         | -    |
| [TokenRouter](https://www.tokenrouter.com)                   | [Pricing](https://www.tokenrouter.com/models)   | -         | -    |
| [MartLLM](https://martllm.com)                               | [Pricing](https://martllm.com/docs/pricing)     | -         | -    |
| [UsePod.ai](https://usepod.ai)                               | [Pricing](https://usepod.ai)                    | -         | -    |
| [Vectoree](https://vectoree.ai)                              | [Pricing](https://vectoree.ai/#pricing)         | $5 credit | -    |
| [Venice](https://venice.ai)                                  | [Pricing](https://venice.ai)                    | -         | -    |
| [Vercel](https://vercel.com/ai-gateway)                      | [Pricing](https://vercel.com/ai-gateway/models) | -         | -    |
| [Zyloo](https://zyloo.io)                                    | [Pricing](https://zyloo.io/models)              | -         |      |

#### Intelligent Model Routers

This method known as: Auto-switch, Auto Router

| Name                                                                | Fee          | Trial | Tied to                     |
|---------------------------------------------------------------------|--------------|-------|-----------------------------|
| [BTL Runtime](https://runtime.badtheorylabs.com)                    | 4%           | $5    | -                           |
| [Factory Router](https://factory.ai/news/factory-router)            | 0%           | -     | [Droid](https://factory.ai) |
| [FireRouter](https://app.fireworks.ai/fire-router)                  | -            | $1    | -                           |
| [Fireworks Nexus](https://nexus.fireworks.ai)                       | $8/m         | -     |                             |
| [Kilo Auto Efficient](https://kilo.ai/auto-model)                   | 0%           | -     | -                           |
| [NadirClaw](https://github.com/NadirRouter/NadirClaw)               | -            | -     | -                           |
| [OpenRouter Auto](https://openrouter.ai/openrouter/auto)            | Platform Fee | -     | -                           |
| [Orca Router](https://www.orcarouter.ai/solutions/adaptive-routing) | 0%           | -     | -                           |
| [Standard Compute](https://docs.standardcompute.com/models)         | Fixed rate   | $0.25 | -                           |
| [Weave Router](https://github.com/workweave/router)                 | -            | -     | -                           |

#### Fusion Model Routers

This method known as: Fusion, Smart Router.

How it works: it asks Advisor (smart) model for hard question or planning
while executes with Build (cheap) model.

| Name                                                                                | Fee          | Trial | Tied to                                               |
|-------------------------------------------------------------------------------------|--------------|-------|-------------------------------------------------------|
| [Anthropic Advisor](https://code.claude.com/docs/en/advisor)                        | Model fee    | -     | [Claude](https://claude.com)                          |
| [Antigravity Orchestrator](https://antigravity.google/docs/models)                  | 0%           | -     | [Antigravity](https://antigravity.google)             |
| [Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) | Model fee    | -     | [GitHub Copilot](https://github.com/features/copilot) |
| [Devin Fusion](https://cognition.com/blog/devin-fusion)                             | 0%           | -     | [Devin](https://devin.ai)                             |
| [OpenRouter Fusion](https://openrouter.ai/openrouter/fusion)                        | Platform Fee | -     | -                                                     |
| [Sakana Fugu](https://sakana.ai/fugu)                                               | Fixed rate   | -     |                                                       |

---

### Aggregators

| Name                                                                              | Type | Providers |
|-----------------------------------------------------------------------------------|------|-----------|
| [AIblogly][aiblogly-gpu]                                                          | GPU  | 12        |
| [Cheap VPS Finder](https://cheapvpsfinder.com)                                    | VPS  | 4+        |
| [Cheap VPS List](https://cheapvpslist.com)                                        | VPS  | 4+        |
| [Cloud GPUs](https://cloud-gpus.com)                                              | GPU  | ~5        |
| [CloudCompare.dev](https://cloudcompare.dev)                                      | All  | 40+       |
| [Cloudorado](https://www.cloudorado.com) ⚠️                                       | VPS  | -         |
| [CompareVPS](https://www.comparevps.com)                                          | VPS  | 4+        |
| [Compute Comparison](https://computecomparison.com/live-gpu-cloud-compute-prices) | GPU  | 153       |
| [ComparisonHost](https://www.comparisonhost.com)                                  | All  | 55        |
| [Dedistock](https://dedistock.com)                                                | VDS  | 41        |
| [FindHost](https://www.findhost.app)                                              | All  | 218       |
| [Free LLM API Hub](https://freellmapihub.com)                                     | LLM  | 60+       |
| [GetDeploying](https://getdeploying.com)                                          | All  | 10+       |
| [Good Web Hosts](https://www.goodwebhosts.com)                                    | All  | 19        |
| [GPU Desk](https://gpudesk.in)                                                    | GPU  | 22        |
| [GPUCompare.cloud](https://gpucompare.cloud)                                      | GPU  | 32        |
| [GPUs](https://gpus.io)                                                           | GPU  | ~5        |
| [GPUVista](https://gpuvista.com)                                                  | GPU  | 12+       |
| [GrabGPU](https://grabgpu.com)                                                    | GPU  | 22        |
| [HostBilgim](https://hostbilgim.com/en)                                           | All  | 1380+     |
| [HostingHub](https://hostinghub.ru/top/vds/desheviy)                              | VPS  | 10+       |
| [Infracircle](https://infracircle.dev)                                            | VDS  | 3388      |
| [InfraRabbit](https://infrarabbit.com/prices/vps)                                 | All  | 184       |
| [Lantern Works](https://thelanternworks.com)                                      | GPU  | 25        |
| [LowENDBox](https://lowendbox.com)                                                | VPS  | -         |
| [Neocloud Companies](https://neocloudcompanies.com)                               | GPU  | 89        |
| [NodeRings](https://noderings.com)                                                | VPS  | -         |
| [offers.ninja](https://offers.ninja/)                                             | All  | 230       |
| [ServerBudget](https://serverbudget.com)                                          | VPS  | 3         |
| [Serverhunter](https://www.serverhunter.com)                                      | VPS  | 900+      |
| [serverlist.dev](https://serverlist.dev)                                          | All  | 44        |
| [SpotVPS](https://spotvps.com)                                                    | VPS  | 20        |
| [StackRates](https://stackrates.ai)                                               | VPS  | 103       |
| [VPSRanker](https://vpsranker.com)                                                | VPS  | 41        |
| [vpsticker](https://vpsticker.com)                                                | VPS  | 15        |

---

## Note

- **Open Source** column means is hosting provides free tier or discounts for **Open Source** projects

## Resources

- <https://free-for.dev/#/?id=web-hosting>
- <https://gist.github.com/bmaupin/0ce79806467804fdbbf8761970511b8c>
- <https://gist.github.com/bmaupin/d2d243218863320b01b0c1e1ca0cf5f3>
- <https://github.com/666break/vps-price-dataset>
- <https://github.com/666break/vps-pricing-research-kit>
- <https://github.com/AlonDrilich/tld-renewal-prices>
- <https://github.com/anaibol/awesome-serverless#hosting-and-code-execution-in-the-cloud>
- <https://github.com/Simpix/researched-prices>
- <https://hostdealradar.com>
- <https://hostingshortlist.com/data/price-index>
- <https://huggingface.co/datasets/InfraRabbit/compute-prices>
- <https://indieperks.dev>
- <https://shielddigest.com/web-hosting>
- <https://progeofde.tech>
- <https://vpshostreview.com>
- <https://workflowcost.srvxr.com>
- <https://www.flightcontrol.dev>
- <https://www.vpsbenchmarks.com>

---

## License

MIT

<!-- referral links -->

[4vps-ref]: https://4vps.su/r/9vcdaY54bGZ8
[adminvps-ref]: https://my.adminvps.ru/aff.php?aff=28412
[aeza-ref]: https://aeza.net/?ref=550011
[aiblogly-gpu]: https://www.aiblogly.com/gpu-cloud-providers-list-and-their-latest-pricing
[aiven-ref]: https://console.aiven.io/signup?referral_code=c5lqcgdy1bmva03f1jer
[alibaba-cloud-ref]: https://www.alibabacloud.com/campaign/benefits?referral_code=A924PN
[clore-ref]: https://clore.ai?ref_id=op6qrcpw
[cloudcone-ref]: https://app.cloudcone.com/?ref=11853
[do-ref]: https://m.do.co/c/030da2341a70
[firstvds-ref]: https://firstvds.ru/?from=1025225
[ihc-ref]: https://www.ihc.ru/?ref=423754
[linode-ref]: https://www.linode.com/lp/refer/?r=8aba5a0b35082328df6522752b8bb805536b892e
[naga-ai-ref]: https://naga.ac/join?ref=374-UXE
[proxy-aerolink-ref]: https://aerolink.lat/register?ref=ITZKKUI
[proxy-cavoti-ref]: https://cavoti.com/register?aff=K6XBNP53XWY9
[proxy-ccapi-ref]: https://ccapi.us/register?aff=wnpz7zef
[proxy-claudeapi-ref]: https://console.claudeapi.com/register?aff=Lnhb
[proxy-code0-ref]: https://console.code0.ai/register?aff=WkDx
[proxy-packy-ref]: https://www.packyapi.com/register?aff=Ihn8
[racknerd-ref]: https://my.racknerd.com/aff.php?aff=12402
[rdp-monster-ref]: https://rdp.monster/?ref=144
[requesty-ai-ref]: https://app.requesty.ai/join?ref=02b543cf
[runpod-ref]: https://runpod.io?ref=r5akk8kx
[ruvds-ref]: https://ruvds.com/pr3299
[u1-host-ref]: https://u1host.com/?from=30122
[upcloud-ref]: https://upcloud.com/signup/?promo=D5VUZ2
[vastai-ref]: https://cloud.vast.ai/?ref_id=187311
[vdsina-ref]: https://www.vdsina.com/?partner=8e5e1gf48t
[vultr-ref]: https://www.vultr.com/?ref=9628836-8H
[waicore-ref]: https://waicore.com/?from=3872
