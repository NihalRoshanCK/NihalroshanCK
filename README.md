<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Nihal Roshan CK. Software engineer. I build the systems underneath: backends, workflow engines, AI agents, and the apps on top." src="assets/banner-dark.svg" width="100%">
</picture>

I work where correctness is the whole job: stock that has to reconcile, reservations that can't double up, audit trails that have to hold. Python and JavaScript, about 3 years in production, one small team led.

### Status is an output, not a field

On a car dealer ERP I've worked on, nobody types a car's status. Every VIN moves only when a real document says so, and every move is logged:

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

### Now

Technical Consultant at **Quark Cyber Systems**, building dealer ERP and workflow automation on Frappe. Previously Technical Lead at **Anther Technology**, where I led a team of 2–3 engineers and the [antPOS](https://github.com/anthertech/antPOS) point-of-sale product. Full story on [LinkedIn](https://linkedin.com/in/nihal-roshan-aa9631244).

### Not in my pinned repos

- **[antPOS](https://github.com/anthertech/antPOS)**: point of sale for ERPNext with live stock, a full audit trail and reports. Lives in the company org; I led it end to end.
- **Karate Championship**: tournament platform with entries, fair knockout brackets that keep club mates apart, and live scoring. Private repo, happy to demo.

### Toolbox

`Python` `JavaScript` `SQL` · `Frappe / ERPNext` `Django REST Framework` `REST` `GraphQL` · `Vue.js` `React` `Tailwind CSS` · `PostgreSQL` `MariaDB` `Redis` · `Docker` `NGINX` `AWS EC2` `Linux` `Playwright`

### Say hi

[nihalroshan55@gmail.com](mailto:nihalroshan55@gmail.com) · [LinkedIn](https://linkedin.com/in/nihal-roshan-aa9631244) · [LeetCode](https://leetcode.com/u/NihalRoshan)
