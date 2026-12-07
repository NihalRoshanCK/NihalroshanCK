<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Nihal Roshan CK. Software engineer. I build the systems underneath: backends, workflow engines, AI agents, and the apps on top." src="assets/banner-dark.svg" width="100%">
</picture>

I work where correctness is the whole job: stock that has to reconcile, reservations that can't double up, audit trails that have to hold. Python and JavaScript, about 3 years in production, one small team led.

### Status is an output, not a field

On the automotive ERP I work on, nobody types a car's status. Every VIN moves only when a real document says so, and every move is logged:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> InStock: purchase receipt
    InStock --> Reserved: advance paid
    Reserved --> InStock: order cancelled
    Reserved --> Sold: invoice
    Sold --> Delivered: delivery note
    Delivered --> InStock: sales return
    InStock --> TestDrive: test drive started
    TestDrive --> InStock: test drive done
    InStock --> Rented: rental agreement
    Rented --> InStock: agreement closed
    InStock --> InWorkshop: repair order
    InWorkshop --> InStock: repair done
```

Ask a car "why are you In Workshop?" and it answers with a repair order you can click.

### Where I am

```text
2025 → now   Technical Consultant · Quark Cyber Systems
             primary Frappe developer on an automotive dealer ERP (ERPNext v15)
             per-VIN tracking · reservations · workshop · scheduling · sub-dealers
             built QCS Flow (durable workflows + AI agents) and QCS Marketing

2024 → 2025  Technical Lead · Anther Technology
             led 2–3 engineers · antPOS from client requirements to production

2024         Software Engineer · Anther Technology
             POS counters: batches, serial numbers, returns · UPI payment QR codes
```

### Things I've built

| | |
|---|---|
| **[Test Studio](https://github.com/NihalRoshanCK/Test-Studio)** | Browser tests that read like sentences. Frappe-aware steps on Playwright, 3 browsers, and an MCP server so AI agents can write and run tests. MIT. |
| **[antPOS](https://github.com/anthertech/antPOS)** | Point of sale for ERPNext with live stock, a full audit trail and reports. Led it end to end. |
| **Karate Championship** | Tournament platform: entries, fair knockout brackets that keep club mates apart, live scoring. *(private)* |
| **[Runway](https://github.com/NihalRoshanCK/Runway-server)** | Courier and logistics platform. [client](https://github.com/NihalRoshanCK/Ranway-client) · [live](https://ranway-client.vercel.app) |

Small tools, because I'd rather build it than click it 40 times: [YouTube downloader](https://github.com/NihalRoshanCK/youtube-downloder) · [snipping tool](https://github.com/NihalRoshanCK/snipping-tool) · [barcode generator](https://github.com/NihalRoshanCK/barcode_generater)

### Toolbox

`Python` `JavaScript` `SQL` · `Frappe / ERPNext` `Django REST Framework` `REST` `GraphQL` · `Vue.js` `React` `Tailwind CSS` · `PostgreSQL` `MariaDB` `Redis` · `Docker` `NGINX` `AWS EC2` `Linux` `Playwright`

### Say hi

[nihalroshan55@gmail.com](mailto:nihalroshan55@gmail.com) · [LinkedIn](https://linkedin.com/in/nihal-roshan-aa9631244) · [LeetCode](https://leetcode.com/u/NihalRoshan)
