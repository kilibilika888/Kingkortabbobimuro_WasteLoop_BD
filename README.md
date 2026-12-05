# WasteLoop BD

**Don’t waste it. Redirect it.**

WasteLoop BD is a food-waste recovery platform for Bangladesh. It tracks every batch of food waste from the moment it is reported to its verified final destination: either a plate (edible surplus) or a compost pile (organic waste).

- **Live demo:** `<your Vercel / Netlify / GitHub Pages URL>`
- **Pitch video:** `<your YouTube link>`
- **Category:** Agritech · Circular Economy · Waste Management
- **SDGs:** 2 (Zero Hunger), 11 (Sustainable Cities), 12 (Responsible Consumption), 13 (Climate Action)

---

## The problem

Edible surplus and organic waste usually enter the same disposal stream. Quantities are not recorded, nothing is segregated at source, and after collection the generator never learns whether the waste was donated, composted or dumped.

According to the Bangladesh SDG Report 2024 (based on UNEP’s Food Waste Index 2024), about 82 kg of food is discarded per person each year, and household food waste is estimated at 14.1 million tonnes annually.

## Our solution

Every reported batch is classified into one of two recovery pathways, and tracked end to end.

| Pathway | What goes in | Where it goes |
|---|---|---|
| **A. Edible surplus** | Damaged-but-edible produce, sealed unserved food | Verified food rescue groups, charities, discounted buyers |
| **B. Organic waste** | Peels, trimmings, overripe produce | Composting and processing partners |

**Safety rules (hard requirements, never overridden by a match score):**
- Cooked food is **held for human food-safety review**, never auto-approved.
- Waste mixed with plastic or general waste is **not redirected**.

### Food Recovery Passport

Each batch gets a unique ID (e.g. `WL-2026-0042`) and a five-stage journey:

1. Reported
2. Classified
3. Assigned (partner matched)
4. Collected
5. Outcome verified (destination confirms received quantity)

Impact is counted only after stage 5, so the dashboard shows **verified** recovery, not just reported waste.

## Prototype features

- Waste reporting form (source, waste type, weight)
- Rule-based classification into edible, organic, needs review, unsuitable
- Passport per batch with stage tracking
- Partner matching and ranking
- Impact dashboard: reported, redistributed, processed, in progress, held

### Matching score

```
Score = 0.4 × L + 0.3 × C + 0.3 × T
```

`L` = location suitability, `C` = partner capacity suitability, `T` = pickup-time suitability.
These are initial design weights, not scientifically validated values. Food-safety eligibility is checked first and cannot be overridden by a high score.

## Tech stack

**Current prototype:** a single-file frontend (HTML, CSS, vanilla JavaScript). State is held in memory, so refreshing the page resets it. All partners and quantities are **illustrative demo data**.

**Planned production stack:**
- React + Tailwind CSS
- Supabase (auth, PostgreSQL, image storage)
- JavaScript rule-based matching engine
- Recharts for analytics, Leaflet for maps
- Vercel for deployment

Planned tables: `Users`, `WasteReports`, `WasteBatches`, `RecoveryPartners`, `CollectionRequests`, `RecoveryRecords`.

## Run locally

No build step is needed.

```bash
git clone <your-repo-url>
cd <repo-folder>
# open index.html in your browser, or serve it:
npx serve .
```

## Deploy

- **Netlify:** drag the folder into [Netlify Drop](https://app.netlify.com/drop).
- **Vercel:** `npx vercel` from the project folder.
- **GitHub Pages:** Settings → Pages → deploy from the `main` branch root.

The entry file must be named `index.html`.

## Roadmap

- [ ] Supabase backend with real accounts for businesses, collectors and partners
- [ ] QR code on each passport
- [ ] Collector mobile view for accepting pickups
- [ ] Optional photo-assisted classification (always human-verified)
- [ ] Households via community collection representatives
- [ ] Dhaka pilot (Karwan Bazar and nearby restaurants)

## Pilot and validation

Planned research: about 23 interviews across restaurants, vegetable retailers, wholesale traders, waste collectors, compost producers and food recovery groups, plus a manual one-day collection experiment (weigh at pickup and at receipt, record the outcome).

> Update this section with real results before submission. Only state interview counts and findings you have actually completed.

## Business model

- Monthly business subscription for reporting and waste analytics
- Fee for scheduled collection coordination
- Enterprise dashboards for restaurant chains and supermarkets
- Service fees for coordinating organic-waste recovery

## Limitations

- Demo data only; no real partners are connected yet.
- Classification is rule-based and not a substitute for a food-safety inspection.
- No backend, authentication or persistence in the current prototype.

## Team

`<Name>` · `<Name>` · `<Name>`

Built for `<hackathon name>`, 2026.

## License

MIT (add a `LICENSE` file), or choose another license.
