# Tracker #1: Discarded unsold consumer products (ESPR Art. 24). Methodology

Checked on: 2026-12-28. Files: `companies.csv`, `disclosures.csv`, `disclosures.json` (same data), `build.py` (generates the CSV and JSON files).

## 1. Legal basis (verified against the EUR-Lex primary text)

**Regulation (EU) 2024/1781 (ESPR)**, 13 June 2024, OJ L 28.6.2024.
https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R1781

- **Entry into force:** Art. 80 sets the 20th day after publication, which is **18 July 2024**. Recital 8 of Implementing Regulation 2026/2 confirms the date ("namely 18 July 2024").
- **Art. 24(1), who must disclose:** "Economic operators that discard unsold consumer products directly or have unsold consumer products discarded on their behalf". Micro and small enterprises are excluded. Medium-sized enterprises are covered **from 19 July 2030**. Large enterprises are therefore covered now. The article does not use the word "large".
- **Art. 24(1), what must be disclosed:**
  - (a) the number **and** weight of discarded unsold products per year, by type or category
  - (b) the reasons for discarding, and any Art. 25(5) derogation relied on
  - (c) the share sent to preparing for reuse (including refurbishment and remanufacturing), recycling, other recovery (including energy recovery) and disposal
  - (d) the prevention measures taken and planned
- **Where:** "in a clear and visible manner at least on an easily accessible page of their website". Companies under the CSRD (Art. 19a/29a of Directive 2013/34/EU) "may also" include the information in their sustainability reporting.
- **When:** "on an annual basis", covering "the preceding financial year". "That first disclosure shall cover unsold consumer products discarded during the first full financial year during which this Regulation is in force." For calendar-year companies that is FY2025.
- **Art. 24(3):** the Commission must adopt implementing acts on the format. The first was due by 19 July 2025 and was adopted late (see below).
- **Art. 25(1), destruction ban:** "From 19 July 2026, the destruction of unsold consumer products as listed in Annex VII shall be prohibited." Medium-sized enterprises are covered from 19 July 2030, and micro and small enterprises are excluded. **Annex VII** covers apparel and clothing accessories (CN 4203, 61, 62, 6504, 6505) and footwear (CN 6401 to 6405).
- **Art. 26:** the Commission must publish consolidated information by 19 July 2027 and every 36 months after that.

**Commission Implementing Regulation (EU) 2026/2** of 9 February 2026, OJ L 10.2.2026 (details and format of the disclosure).
https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32026R0002

- The correct citation is **(EU) 2026/2**. The brief's "2026/0002" refers to the same act; the Commission document number is C(2026) 660.
- **Art. 7:** it entered into force on the 20th day after publication, i.e. **2 March 2026** (computed from Art. 7). It **applies from 2 March 2027**.
- **Art. 1:** it applies "to products discarded in each financial year as from the first full financial year after the date of application". Disclosure is due "within 12 months after the end of that financial year". For a calendar-year company, the Annex I format is first mandatory for **FY2028**, with publication **by the end of 2029**.
- **Art. 2:** visual presentation must follow Annex I. A link from the website to the CSRD or a voluntary report is allowed if the report uses the Annex I format.
- **Art. 3:** product categories are delimited by 2-digit CN chapters, or by 4-digit headings for the products listed in Annex II (textiles, electronics, furniture and others).
- **Art. 4:** records must be kept for 5 years.
- **Annex III:** authorities verify on a risk basis. A gap of less than 10% from the documentation counts as compliant.
- **Annex I:** weight in **kg**, packaging yes or no, estimates marked "±", and treatment percentages calculated **by weight**. "Destruction is the sum of recycling, other recovery and disposal." An "unknown" column is allowed.
- **Recital 3:** donated products are not "discarded" and are not covered.
- **Recital 8:** deferring the format "is without prejudice to" the Art. 24(1) duty, which runs from the first full financial year after 18 July 2024.

**Commission Delegated Regulation (EU) 2026/296** of 9 February 2026 sets the derogations from the destruction ban (Art. 25(5)). It was published in OJ L 22.4.2026.
https://eur-lex.europa.eu/eli/reg_del/2026/296/oj

- The title, number and OJ date were confirmed from EUR-Lex listing and search pages. The full text was **not** opened.
- Secondary sources state that it applies from 19 July 2026, entered into force 12 May 2026, and sets 10 derogations in Art. 2(a) to (j). These points have not been verified in the primary text.

### Corrections to the brief

- **"First reports due by 2026-12-31" is not in the legal text.** Art. 24 sets no calendar deadline. It requires annual disclosure covering the preceding financial year, and the first disclosure must cover the first full financial year in force.
- The "within 12 months after year-end" rule comes from IR 2026/2 Art. 1. That act applies only from 2 March 2027, to financial years starting after that date.
- 31 Dec 2026 for calendar-year FY2025 is a widely used **interpretation** (German Federal Environment Agency (UBA), 2B Policy, WKO, law firms). It is not a stated statutory date.
- Companies with non-calendar financial years had different first full years:
  - H&M: Dec 2024 to Nov 2025
  - Primark: Sep 2024 to Sep 2025
  - IKEA: Sep 2024 to Aug 2025
  - Inditex: Feb 2025 to Jan 2026
  - C&A: Mar 2025 to Feb 2026
- **The Annex I format is not yet mandatory** for FY2025 disclosures. Several companies use it voluntarily.

### National enforcement (not verified)

2B Policy states that Germany's Ökodesign-Gesetz has been in force since 1 Nov 2026, with fines of up to €10,000 (disclosure) and €100,000 (destruction). This was **not verified in the Federal Law Gazette (BGBl).**

## 2. Inclusion criteria

- Large enterprise (far above EU large-undertaking thresholds) selling consumer products in Germany through stores and/or online.
- Coverage across fashion, footwear, e-commerce, discount and grocery retail, drugstores, electronics, furniture and sport.
- 22 companies in total. Edeka, Kaufland (part of the Schwarz group; covered under the Lidl row), Rossmann and Esprit were not searched separately.
- Group structure: where a group discloses per legal entity (ALDI SÜD, REWE Group), the row describes what was found and does not aggregate.

## 3. Verification rule

- A value is recorded only if it was read in the company's own original document (PDF or web page) that was opened on 2026-12-28. `verified_in_original = yes` means the document was opened and the figure was read there.
- Exception: HUGO BOSS. Its figure comes from a search-engine excerpt because the PDF returned HTTP 404 on two attempts. It is marked `verified_in_original = no`.
- Totals appear in `value` only where the company itself states a total (adidas, PUMA, Tchibo, TOM TAILOR, and HUGO BOSS, unverified).
- Where only per-row data exist, the tracker's own sums appear in `notes`, labelled "computed by tracker (not stated)": H&M, Primark, adidas weight, Deichmann.
- No estimates, no conversions between units, and no figures taken from press coverage.
- Quotes are given in the document's original language. `wording_term` records the company's own term (discarded / destroyed / vernichtet / entsorgt / other).
- Limit of about 2 fetch attempts per company. "not_found" means not found within that effort as of 2026-12-28. It is not proof of non-publication.

## 4. Known gaps and data-quality issues

1. **"Discarded" is not the same as "destroyed".**
   - Under ESPR, "discarded" includes items handed over for preparing for reuse. H&M (61% reuse), adidas (61%) and Primark say so explicitly and warn that their totals are not destruction figures.
   - Tchibo instead reports only items "der Vernichtung zugeführt".
   - Headline numbers are therefore not comparable between companies.
2. **Units differ.**
   - Weight: kg (most), tonnes (Primark, Inter IKEA), and gross vs net kg (Tchibo).
   - Packaging: included at Deichmann, ALDI SÜD and partly REWE; excluded at H&M, PUMA and IKEA.
   - Counts: PUMA counts single shoes rather than pairs; REWE has fractional units and one negative row; TOM TAILOR reports weight only.
3. **Categories differ.** Most use CN chapters. Primark uses retail departments. Some include chapters that partly fall outside ESPR. Art. 1(2) excludes food, feed, medicinal products and living plants (verified on EUR-Lex). REWE includes food chapters 17/19/21/22 and pharma 30; Tchibo includes 06 plants, 09 coffee and 30 pharma; TOM TAILOR includes samples.
4. **Scope differs.**
   - Group-wide EU+UK (H&M), EU (adidas, PUMA, HUGO BOSS), EU and Northern Ireland (Primark), single German legal entity (REWE Markt GmbH), or 25 separate entity reports with no total (ALDI SÜD).
   - No disclosure gives a Germany-only figure, except the entity-level files of ALDI SÜD and REWE.
5. **Reporting periods** are not aligned (calendar year vs Sep–Aug, Sep–Sep, Dec–Nov, Feb–Jan, Mar–Feb). Several PDFs state no publication date (PUMA, Primark, Deichmann, REWE, IKEA).
6. **Treatment data are weak.**
   - PUMA reports 84% "unknown"; Tchibo and Primark give no breakdown; TOM TAILOR says splits "are not separately documented".
   - H&M applies a partner's average distribution across categories.
   - Primark lists "Unknown" as the reason for most volumes.
7. **Extraction issues.**
   - Deichmann: visually checked 2026-12-28. Every row is 100% "other recovery, e.g. energy recovery", so its discarded volume is all destruction.
   - IKEA (Ingka): visually checked 2026-12-28. Each CN code has a reuse row and a destruction row (route "unknown"). No total recorded yet (5 pages, decimal commas).
   - HUGO BOSS: PDF still 404 and no longer linked on its download page (2026-12-28); status `published_then_removed`, excluded from figures.
   - The H&M chart values (61/12/21/4.5/1.5) were legible but came from chart text.
8. **Not yet due, or not found.** Inditex, C&A and Otto have financial years that ended in Jan or Feb 2026, so their first disclosure may simply not be out yet. For Zalando/ABOUT YOU, Amazon, ALDI Nord, Lidl/Kaufland, dm, MediaMarktSaturn, s.Oliver and Decathlon, nothing was found within the search budget.

## 5. Sources consulted (other than company documents)

- EUR-Lex: CELEX 32024R1781, 32026R0002, and the 2026/296 listing.
- 2B Policy, "The Destruction of Unsold Goods Report" (2 Dec 2026), https://www.2bpolicy.eu/the-destruction-of-unsold-goods-report. Used for context only: 23 companies analysed; 17 apparel/footwear companies with about 1,480 t in total.
