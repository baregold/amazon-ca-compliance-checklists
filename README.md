# Amazon.ca Health, Supplement & Personal-Care Compliance Checklists (Canada)

Open-source operational checklists, decision tables, and machine-readable regulatory deadline data for natural health product (NHP), dietary supplement, beauty, and personal-care brands selling on **Amazon.ca** (and expanding from the US into Canada).

Maintained by **[BareGold Inc.](https://baregold.ca)** (Barrie, Ontario — operating health, supplement, beauty, and personal-care brands on Amazon.ca and Amazon.com since 2017). See our [1m44s client page walkthrough](https://baregold.ca/walkthrough), [flat-fee Amazon PPC in Canada](https://baregold.ca/amazon-ppc-canada), and [Amazon.ca compliance appeals](https://baregold.ca/amazon-compliance-appeals-canada).

---

## Free Browser Tools (No Sign-Up · 100% Local)

| Tool | What It Checks | Launch |
| --- | --- | --- |
| **Amazon.ca NPN Classification Checker** | Separates Natural Health Products (NPN / DIN-HM), OTC Drugs (DIN), Cosmetics (CNF), Supplemented Foods, and Standard Foods with a Seller Central checklist | [Open NPN Checker →](https://baregold.ca/tools/npn-checker) |
| **Amazon.ca Restricted-Claims Scanner** | Scans titles, bullets, A+ copy, and label drafts locally for Schedule A.1 disease terms, prohibited endorsement phrases, and therapeutic cosmetic/food triggers | [Open Claims Scanner →](https://baregold.ca/tools/amazon-ca-claims-checker) |
| **Quebec Bill 96 Readiness Checker** | Scores packaging prominence, trademark generic/descriptive terms, pre-June 1, 2025 transition stock eligibility, inserts/QR manuals, and Amazon.ca French listings (0–100) | [Open Bill 96 Checker →](https://baregold.ca/tools/quebec-bill-96-checker) |
| **Amazon.ca FBA Landed Cost & CARM Estimator** | Models USD→CAD COGS, CUSMA/MFN duty, CBSA Value for Duty vs. Value for Tax, 5% import GST cash flow vs. CRA ITC recovery, 3PL prep, and break-even ACoS | [Open Landed Cost Estimator →](https://baregold.ca/tools/amazon-canada-landed-cost) |
| **Break-Even ACoS & TACoS Calculator** | Computes break-even ACoS, contribution before ads, target profit ACoS, and implied TACoS in CAD or USD | [Open ACoS Calculator →](https://baregold.ca/resources/ppc-audit) |

Browse all tools: **[baregold.ca/tools](https://baregold.ca/tools)** · RSS feed: **[baregold.ca/feed.xml](https://baregold.ca/feed.xml)** · Version française : **[Agence Amazon Canada](https://baregold.ca/fr/agence-amazon-canada)**, **[Amazon PPC Canada](https://baregold.ca/fr/ppc-amazon-canada)**, **[Logistique FBA Canada](https://baregold.ca/fr/chaine-approvisionnement-amazon-canada)**, **[Conformité PSN, NPN et Loi 96](https://baregold.ca/fr/conformite-psn-npn-amazon-ca)** & **[Loi 96 : emballage bilingue](https://baregold.ca/fr/loi-96-amazon-ca-emballage-bilingue)**

---

## Key Canadian Amazon.ca Compliance Milestones (2026–2028)

Machine-readable dataset: [`data/canadian-amazon-deadlines.json`](./data/canadian-amazon-deadlines.json)

| Date | Authority | Rule / Milestone | Amazon.ca Impact |
| --- | --- | --- | --- |
| **Active now** | CBSA | **CARM Client Portal** registration mandatory for commercial importers & NRIs; RPP financial security applies if enrolling in Release Prior to Payment (50% peak monthly AR, CAD 5,000 minimum surety bond, or 100% cash deposit) | Importers cannot rely on a customs broker's bond for RPP clearance into Canadian FBA |
| **Feb 16, 2026** | Health Canada (NNHPD) | **Foreign Site Reference Number (FSRN)** process ended; foreign warehouses removed from site licences | Foreign manufacturer/packager/labeller GMP evidence must be submitted directly on the Canadian importer's Site Licence |
| **Apr 12, 2026** | Health Canada (Cosmetics) | **Fragrance allergen INCI disclosure** mandatory on cosmetic labels & CNF Section 5 (>0.001% leave-on / >0.01% rinse-off) | Beauty & personal-care labels and Cosmetic Notification Forms must list triggering fragrance allergens individually |
| **Jul 1, 2026** | Amazon Canada | **Amazon.ca FBA Prep & Item Labelling Services ended** (US ended Jan 1, 2026) | Every unit must be prepped, bagged, labelled, and lot/expiry marked at origin or a Canadian 3PL before reaching FBA |
| **Jun 1, 2027** | Quebec (OQLF / Charter C-11) | **End of Bill 96 transition period** for pre-June 1, 2025 compliant stock containing untranslated generic/descriptive English words inside trademarks | New print runs, equal French prominence, Art. 51 inserts/QR manuals, and Art. 52 French listings are required **immediately** |
| **Dec 31, 2027** | Health Canada | Recommended transition date for **sports electrolyte products in food formats** moving from NHP (NPN) to Supplemented Foods | Brands holding legacy NPNs on drink mixes / electrolyte bars should plan packaging transitions early |
| **Jun 22, 2028** | Health Canada | **Improved NHP Labelling (Product Facts Table)** full compliance deadline | All Natural Health Products sold in Canada must carry the standardized bilingual Product Facts table format |

---

## Checklists in This Repository

1. **[Health Canada NPN & Product Classification Checklist](./checklists/01-health-canada-npn-amazon-ca.md)** — Distinguishing NHPs, cosmetics, OTC drugs, and supplemented foods before printing labels or shipping stock.
2. **[Quebec Bill 96 Packaging, Trademarks & Amazon.ca Listing Checklist](./checklists/02-quebec-bill-96-packaging-and-listings.md)** — Separating immediate Charter of the French Language duties from the June 1, 2027 pre-2025 inventory sell-through window.
3. **[CBSA CARM & Cross-Border US-to-Canada FBA Supply Chain Checklist](./checklists/03-cbsa-carm-and-us-to-canada-fba-supply-chain.md)** — Importer of Record, Non-Resident Importer limits for NHPs, Site Licences, 3PL prep, and FEFO lot/expiry controls.
4. **[Amazon.ca Suppression & Compliance Appeal Evidence Pack](./checklists/04-amazon-ca-suppression-appeal-evidence-pack.md)** — Exact Seller Central attributes, six-sided physical packaging photos, and non-NHP misclassification escalation structure.
5. **[Health Canada Site Licence & Post-FSRN Foreign GMP Checklist](./checklists/05-health-canada-site-licence-and-post-fsrn-gmp.md)** — Navigating Health Canada's February 16, 2026 FSRN discontinuation, Canadian Site-Licensed importers, and direct foreign GMP dossiers.
6. **[Health Canada Cosmetic Notification (CNF) & 2026 Fragrance Allergens Checklist](./checklists/06-health-canada-cosmetic-notification-cnf-amazon-ca.md)** — 10-day CNF filing, Hotlist screening, April 12, 2026 fragrance allergen thresholds, and avoiding wrongful NPN suppressions.
7. **[Amazon Supplement TIC Testing, Test Request Forms & ISO 17025 CoAs Checklist](./checklists/07-amazon-supplement-tic-testing-and-coa.md)** — Amazon Direct Product Validation via Eurofins/NSF/UL/SGS, TRF workflow, cGMP verification, and Health Canada NPN alignment.
8. **[Health Canada Supplemented Foods & Dec 31, 2027 Sports Electrolyte Transition Checklist](./checklists/08-health-canada-supplemented-foods-amazon-ca.md)** — Bilingual SFFt panels, Caution Identifier (SFCI) specs, Dec 31, 2027 electrolyte shift off NPNs, and non-NHP appeals.

---

## Long-Form Reference Guides

- [How to Sell Supplements on Amazon Canada (NPN, Site Licence & FBA)](https://baregold.ca/guides/sell-supplements-amazon-canada)
- [Health Canada Site Licence & Post-FSRN Foreign GMP Guide (Amazon.ca)](https://baregold.ca/guides/health-canada-site-licence-fsrn-amazon-ca)
- [Amazon.ca Supplement TIC Testing, Test Request Forms & CoA Guide](https://baregold.ca/guides/amazon-ca-supplement-testing-tic-coa)
- [Health Canada Supplemented Foods on Amazon.ca (SFFt, SFCI & 2027 Rules)](https://baregold.ca/guides/health-canada-supplemented-foods-amazon-ca)
- [Health Canada Cosmetic Notification (CNF) & 2026 Fragrance Allergens Guide](https://baregold.ca/guides/health-canada-cosmetic-notification-amazon-ca)
- [Quebec Bill 96 on Amazon.ca: Bilingual Labels, Trademarks & Listings](https://baregold.ca/guides/quebec-bill-96-amazon-ca-bilingual)
- [Cross-Border Amazon Canada–US Supply Chain & CBSA CARM Guide](https://baregold.ca/guides/cross-border-amazon-canada-us-supply-chain)
- [Amazon.ca NPN Missing or Invalid: Troubleshooting Guide](https://baregold.ca/guides/amazon-ca-npn-missing-invalid)
- [Amazon.ca Asks for an NPN on a Non-NHP Product (Cosmetics & Foods)](https://baregold.ca/guides/amazon-ca-npn-not-an-nhp)
- [Flat-Fee Amazon PPC Management in Canada for Health Brands](https://baregold.ca/amazon-ppc-canada)
- [Expand a US Health or Beauty Brand to Amazon.ca](https://baregold.ca/us-brands-amazon-canada)
- [Amazon.ca Compliance & Listing Suppression Appeals](https://baregold.ca/amazon-compliance-appeals-canada)

---

## Primary Government & Platform Sources

- Health Canada — [Natural Health Products Regulations (SOR/2003-196)](https://laws-lois.justice.gc.ca/eng/regulations/sor-2003-196/)
- Health Canada — [Licensed Natural Health Products Database (LNHPD)](https://health-products.canada.ca/lnhpd-bdpsnh/index-eng.jsp)
- Health Canada — [Natural Health Products Site Licensing](https://www.canada.ca/en/health-canada/services/drugs-health-products/natural-non-prescription/applications-submissions/site-licensing.html)
- Health Canada — [Notification of Cosmetics (CNF)](https://www.canada.ca/en/health-canada/services/consumer-product-safety/cosmetics/notification-of-cosmetics.html)
- Quebec — [Charter of the French Language (C-11)](https://www.legisquebec.gouv.qc.ca/en/document/cs/C-11) & [OQLF](https://www.oqlf.gouv.qc.ca/)
- CBSA — [CARM (CBSA Assessment and Revenue Management)](https://www.cbsa-asfc.gc.ca/services/carm-gcra/menu-eng.html)
- Amazon.ca Seller Central — [Drugs, drug paraphernalia and natural health products (G200164490)](https://sellercentral.amazon.ca/help/hub/reference/external/G200164490)

---

*Disclaimer: Practical operational checklists compiled from public Canadian regulatory rules and Amazon.ca Seller Central documentation. Not legal advice — confirm formal regulatory, customs tariff, tax, and Quebec Charter questions with qualified counsel or licensed advisers. MIT Licensed.*
