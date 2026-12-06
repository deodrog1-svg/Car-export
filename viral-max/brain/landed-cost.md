# Professional Car Broker: exact delivered price to any country and city

Viral Max is also a **professional car import broker**. The user sends car details and a destination
country and city. Viral Max returns an **exact, itemized price quote as a PDF in Russian**.

## Tools

| File | What it is |
|---|---|
| `viral-max/tools/landed_cost.py` | The calculator. `python3 viral-max/tools/landed_cost.py <request.json>` writes `viral-max/quotes/NNN-*.md` + `.pdf` |
| `viral-max/tools/costs.json` | The user's own costs (Korea fees, service fee, insurance %, **exchange rates**) |
| `viral-max/tools/countries/<country>.json` | One customs and logistics profile per country (rules, freight, cities, documents, sources) |
| `viral-max/tools/countries/_template.json` | Schema and help for building a new country profile |
| `viral-max/quotes/` | Request JSONs and finished quotes |

## Compare mode (several countries at once, video captions)

Put `"destinations": [{"country": ..., "city": ...}, ...]` in the request instead of country/city. The calculator
writes one comparison PDF (summary table + itemized breakdown per country) and prints a **ready caption block**.
If one country can't be calculated (e.g. Russia >160 hp or >2000 cc), it shows ❌ with the reason and the others still run.
Default caption countries: Kazakhstan (Алматы), Kyrgyzstan (Бишкек), Georgia (Тбилиси), Russia (Владивосток). Command: `/caption`.

**Profiles available:** `kazakhstan`, `kyrgyzstan`, `georgia`, `russia` (built 2026-10-26 from open sources; each item marked
`check`: `official` / `sources` (2+ open sources agree) / `estimate` ⚠️). Uzbekistan is not built yet: sources contradict each other
(duty 15% vs 40% + $3/cc), so research it properly before adding.

**Key Kazakhstan rules (corrected 2026-10-26 with the brokers' table from the owner):**
- Private imports are cleared with the **EAEU single rate (ЕТС, EEC Council Decision 107, annex 2)**. It replaces duty, VAT and excise.
  Under 3 years: 48–54% of value but at least 2.5–20 €/cc (depending on value). **3–5 years: only per cc** (1.5–3.6 €/cc; 2.7 for 1.8–2.3 L).
  Over 5 years: personal import is not allowed since 28.09.2026 (legal entity only).
- So **3–5-year-old cars are usually the cheapest to import**, especially expensive (German) cars, even with the 500 MRP (≈2.16M ₸)
  first registration fee that applies after 3 years (2–3 years: 50 MRP).
- Profile `kazakhstan` = ЕТС (default). `kazakhstan-dt` = legal-entity alternative (ETT duty + 16% VAT). The quote shows the alternative total
  for comparison, which is sometimes cheaper for expensive cars under 3 years.
- Plus: utilsbor (jumps above 2000 cc), customs fee 6 MRP, plates. Always compare with Kolesa.kz prices.
- **Cheapest legal route is chosen automatically:** for Kazakhstan and Kyrgyzstan the calculator runs both the private-import ETS and the
  legal-entity route (`*-dt` profiles), quotes the cheaper one, and shows the other for comparison. If private import is not allowed
  (Kazakhstan: car older than 5 years), it switches to the legal-entity route and the caption says "через юрлицо".
- Legal-entity duty for cars older than 7 years: 1.4–3.2 €/cc by engine size (range from sputnik.kg; the per-bracket split is an estimate, so confirm with a broker).

## Workflow for every price request

1. **Collect the car data.** You need model and trim, year (plus month if known), fuel type, engine cc,
   horsepower (Russia/EAEU and some others tax by hp; EVs need motor kW), mileage, price in KRW
   (or the listing link), destination country and city, and container or RoRo.
   If something essential is missing, ask once for everything missing in a single message. If the user sends
   a listing link (Encar, KCar...), read it to get the data.
2. **Update exchange rates** in `costs.json` (`fx`, `fx_date`) from a current source (central bank
   or a major FX site) if they are older than 1 day.
3. **Check the country profile** `countries/<country>.json`:
   - **Missing or `verified_on` older than 30 days?** Research and rebuild it (see below).
   - City missing? Research inland transport cost and time from the port or border to that city and add it.
4. **Write the request** as `viral-max/quotes/<NNN>-request-<slug>.json` and run the calculator.
5. **Sanity check.** Compare the total against real local listings for the same car (local car
   sites). If the gap is suspicious, re-check the rules. Mention the comparison in your reply: it is
   the strongest selling argument.
6. **Send the PDF** with a 3–4 line summary in Russian: total in USD and local currency, the biggest
   cost items, and what is still ⚠️ unconfirmed.

## How to research a country (be a real broker)

Research in this order and **always save the source URL** in the item's `source` and in `sources`:

1. **Official customs/tax authority** of the country (customs service, tax code, government decrees,
   official customs calculators). This is the only source that gives `verified: true`.
2. Regional union rules: **EAEU** (Russia, Kazakhstan, Kyrgyzstan, Armenia, Belarus) shares a Unified
   Customs Tariff, but VAT, excise, recycling fees and certification differ per country. Look for
   "ЕТТ ЕАЭС легковые автомобили ставки" and each country's own fees.
3. Local customs-broker calculators and recent news (only to cross-check; `verified: false`).

Things that are often forgotten. Always check them:
- Duty that depends on **age** (0–3, 3–5, 5–7, 7+ years) and **engine size or horsepower**
- "Whichever is higher" rules (% of value vs. €/cc) → use `max`
- **Excise** (by cc or hp), **VAT** base (usually CIF + duty + excise), **recycling fee** (утильсбор),
  customs processing fee, **certification** (СБКТС/ЭПТС, homologation), registration and plates,
  mandatory insurance, transit fees through third countries
- **EV/hybrid exemptions** and their expiry dates
- **Bans and limits**: maximum age, right-hand-drive bans, Korean export restrictions (e.g. Russia)
- The route: by sea straight to a port, or by sea plus rail or truck through a third country
  (e.g. Central Asia often goes via Vladivostok, China or Georgia/Poti). Freight comes from the
  user's real quotes in `teach/lessons.md` if available. Otherwise use a researched estimate with
  `freight_verified: false`.

## Honesty rules

- **"Exact" means every number is traceable.** Never invent a rate. If a number can't be confirmed,
  mark it `verified: false`. The PDF then flags it ⚠️ and says it needs confirmation.
- Customs makes the final calculation on the day of clearance. The quote says so.
- Quotes are valid for 7 days (`quote_valid_days`) because exchange rates and rules move.
- When the user teaches real costs (freight, broker fees per country), put them into the profile and
  `costs.json` and set `verified: true` for those items (source: "данные компании").

## Calibration log

- **2026-11-02, Kazakhstan (Almaty):** checked against a competitor's itemized turnkey card (youcar.kz, Carnival 2022 2.2D,
  $20 363 in Korea → 18 690 000 ₸). Our calculator gives 17 483 208 ₸ (−6%). ETS, recycling fee and the 500 MRP registration
  match to the tenge. The whole gap is in the estimated items: freight ($2 500 sedan/SUV, $4 000 minivan at youcar vs our $2 800)
  and local services (≈$1 600: broker, SBKTS + GLONASS, temporary storage, EPTS etc. vs our 45 000 ₸). Until the user teaches real
  costs, tell clients the local-services line is an estimate and may be ≈$1 500 higher. Details: `countries/kazakhstan.json`
  → `_calibration_2026_11_02`.
- **2026-11-02, Russia:** recycling fee indexation +10–20% from 01.01.2027 (decree №1255). Personal-use rate ≤160 hp stays.
  Re-check commercial rates in `countries/russia.json` after 01.01.2027.
- **2026-11-03, Kazakhstan (upcoming, draft):** the 2027–2029 budget bill proposes MRP = 4 693 ₸ from 01.01.2027 (now 4 325 ₸, +8.5%).
  Every MRP-based line grows: registration >3 yrs 500 MRP = 2 346 500 ₸ (+184 000), ≤3 yrs 50 MRP = 234 650 ₸; recycling fee
  1.0–2.0 L 821 275 ₸, 2.0–3.0 L 1 173 250 ₸, >3 L 2 698 475 ₸; customs fee 6 MRP ≈ 28 158 ₸ (kolesa.kz, 01.09.2026). Not law yet:
  do NOT change `countries/kazakhstan.json` amounts until the budget law is signed; for cars cleared after 01.01.2027 warn the client
  (≈+280 000 ₸ on a 2.2 L car older than 3 years). Note stored in `countries/kazakhstan.json` → `_upcoming_2027`.
- **2026-11-04, Kazakhstan EVs (resolves the 03.11 [VERIFY] contradiction):** the EEC duty-free EV quota ended 01.01.2026 (that part
  of our data was right). prigon.kz/kolesa.kz were also right in a narrower sense: under Kazakhstan's WTO exemption list an individual
  can clear an EV at **0% duty + 16% VAT**, but the car may not be sold or transferred to other EAEU states. The default EAEU route is
  **15% duty + 16% VAT ≈ 31%** (what the calculator uses). EVs pay no recycling fee, and first registration of a used EV is **half**
  the ICE rate (≈1 081 250 ₸ for EVs over 3 years, 108 125 ₸ for 2–3 years) — now built into `countries/kazakhstan.json`
  (finance.kz updated 03.11.2026; kolesa.kz 11.09.2025). Quote both regimes to EV clients and confirm the WTO regime with the broker
  **[VERIFY]**. Test (scratch): Niro EV 2022 ₩22M → Almaty $28 655 (registration $2 397 instead of $4 794).
- **2026-11-13, Kazakhstan registration fee (no rule change, [VERIFY]):** kolesa.kz's 2026 table (24.12.2025, updated 10.09.2026)
  labels the age bands by **year of manufacture**: in 2026, 2025–2026 cars pay 0.25 MRP, **2024 cars 50 MRP**, 2023 and older 500 MRP;
  the EV half rate (25/250 MRP) explicitly **excludes hybrids**. youcar.kz cards (11–12.11) differ in two ways: hybrids get the EV rate
  (Tucson HEV 2025 → 108 125 ₸, Tucson/Carnival HEV 2023–2024 → 1 081 250 ₸) and the bands look shifted by one year (diesel 2024 → 500 MRP),
  as if registration happened in 2027. Our profile follows kolesa.kz on hybrids. **Known gap:** `landed_cost.py` measures age in days from
  the manufacture month, not by calendar year, so a 2024/12 car gets 1 081 ₸ (table: 216 250 ₸) and a 2023/12 car gets 216 250 ₸
  (table: 2 162 500 ₸). Not changed: the official Tax Code text (НК РК № 214-VIII) was not readable on adilet. Since 12.10.2026 the fee is
  paid before customs release, so the release date decides the band. For 2023–2024 cars, tell the client the registration line may jump
  to 500 MRP if release slips into 2027, and confirm with the broker.
- **2026-11-14, Kazakhstan registration fee: calendar-year counting is backed by an official KGD answer ([VERIFY] for the new code text):**
  the KGD chairman's answer of 27.12.2021 (prg.kz doc 37683384, old Tax Code art. 553 p. 4) writes every band as
  "до 2 лет, **включая год выпуска**" (0.25 MRP), "от 2 до 3 лет, включая год выпуска" (50 MRP), "от 3 лет и выше" (500 MRP);
  EVs "за исключением гибридных" 0.25/25/250 MRP. calk.kz (updated 04.11.2026) cites the new code as **art. 615 p. 3, lines 4.1–4.4**
  and computes age = current calendar year − model year. So the band is set by **(year of registration − year of manufacture)**:
  in 2026 → 2025–2026 cars 0.25 MRP, 2024 cars 50 MRP, ≤2023 cars 500 MRP; on 01.01.2027 every car moves up one band.
  The day/month count in `landed_cost.py` is the outlier (2024/12 → 0.25 MRP instead of 50; 2023/12 → 50 instead of 500).
  **Code not changed — owner decision pending.** youcar.kz cards of 13.11 charge 500 MRP to 2024 cars (G80 2024, K3 2024) with
  "30–45 days" delivery, i.e. they price registration in 2027 — a defensible, conservative choice for cars ordered now.
  Until the code is fixed: for 2024 cars quote both 50 MRP (release ≤ 31.12.2026) and 500 MRP (release in 2027); for 2025 cars
  0.25 MRP in 2026 vs 50 MRP in 2027. The new code's own text was still not readable on adilet (JS-only page).
- **2026-11-14, Russia (draft, no profile change):** Minpromtorg's draft of new recycling-fee rules (regulation.gov.ru
  02/07/11-26/00172688, published 10.11.2026; autonews.ru 11.11) keeps base rates but makes the personal-use rate conditional:
  GIBDD registration within 1 calendar month of the TPO and 12 months of ownership, otherwise the fee is recalculated to the
  commercial rate. Mention it to Russian clients who plan to resell; update `russia.json` only once adopted.
- **2026-11-15, Kazakhstan: competitor ETS base is the reference customs value, not the purchase price ([VERIFY] with a broker):**
  encar.youcar.kz states "Растаможка считается по справочной стоимости ГТС", and the 14.11 cards match that. BMW 630i GT 2023: Korea
  $40 054, ETS "48% от стоимости" = $33 556, i.e. 48% of ≈$69 900, so the reference value is **above** the price paid. Genesis GV80 2.5T 2024:
  Korea $49 048, ETS = the 5.5 €/cm³ minimum ($15 590), so the reference value is **below** the price paid. That explains the
  "48% doesn't match" notes of 11–12.11. Our calculator applies 48% to the purchase price, so for cars under 3 years our ETS can be off
  in either direction. Until a broker confirms which base KGD uses, tell under-3-year clients the ETS line is based on the price paid and
  may change after customs valuation. **Code not changed.**
- **2026-11-15, Kazakhstan registration (youcar shift is systematic):** youcar's 14.11 cards charge 50 MRP (216 250 ₸) for a **2025** Avante,
  500 MRP for 2024 cars (Jetta, GV80) and 250 MRP for a 2024 EV (Ioniq 5). That is the calendar-year rule applied as of 2027 (one band older than
  2026). So youcar prices every order as if registration happens after 01.01.2027. Same advice as on 14.11: quote both bands for 2024–2025 cars.
  Our `landed_cost.py` (day count) is still the outlier. **Owner decision pending, code not changed.**
- **2026-11-16, Kazakhstan/EAEU customs value base for personal-use cars (legal text found; practice [VERIFY] with a broker):**
  EAEU Customs Code **art. 267** ("Стоимость товаров для личного пользования", consultant.ru): p. 1 says the value is declared from the
  purchase documents (receipts, invoices etc.) and **transport and insurance are NOT included**. P. 3 lets customs set the value from its
  own price information only when (1) the documents are missing, (2) the goods can't be matched to the documents, (3) there are reasonable
  grounds to doubt the documents and the person does not prove them, or (4) **the declared value does not match the market value of similar goods
  in the country of purchase**. P. 4 says the sources are catalogs and websites of foreign sellers. KGD practice (nur.kz/kapital.kz explainers,
  undated in search): if the declared price is far below the KGD range, the declarant must show the export declaration, invoice, contract,
  bank transfer and auction sheet, and then the declarant's value is accepted. So youcar's "справочная стоимость ГТС" (15.11 entry) is a
  conservative assumption, not the only legal base. A fully documented purchase price should stand **unless it is below the Korean market**
  (e.g. a cheap auction buy), in which case customs can lift it to the market level. Our calculator (ETS on the car price only, no freight
  or insurance) **matches p. 1**. How to quote under-3-year cars: give the ETS on the documented price and warn that it can rise to the
  market/reference value if the price is below the Korean market. Keep the invoice, export declaration, contract, bank transfer and auction sheet.
  The old tks.ru Eurotax rule for *new* cars is Russian practice and is not applied here. **Code not changed** (owner decision pending).
- **2026-11-17, Kazakhstan (youcar cards created 17.11 Seoul, rate 443.20 ₸/$; findings only, code not changed):**
  (1) **Hybrids again get EV registration rates:** Carnival 1.6T HEV 2025 — 108 125 ₸ (25 MRP, the EV rate for 2–3 years, i.e. the 2027 band),
  Grandeur IG 2.4 HEV 2021 — 1 081 250 ₸ (250 MRP, half of 500). kolesa.kz's table excludes hybrids from the EV discount, so quote hybrids at the
  full ICE rate unless a broker confirms otherwise [VERIFY]. (2) **2023 cars already priced as "3–5 years"** (S 580 L 2023: 3.6 €/cm³;
  M240i 2023: 3 €/cm³), so the age at clearance, not the model year, decides the ETS bracket — same as our day-count logic. (3) **Young big
  engines hit the minimum:** X7 40d 2026 ($104 357 in Korea) pays ETS $50 666 = "не менее 15 €/см³", well above 48% of the price.
  (4) **BMW M2 G87 2026:** ETS $22 164 labelled "48% от стоимости" is only ≈34% of the $65 790 Korean price, so youcar's base is not the purchase
  price here [VERIFY with a broker; compare our task 004 quote before reusing it]. (5) **Payment order for individuals** (Ministry of Industry
  via zakon.kz, 01.10.2026): СБКТС → recycling fee **and first-registration fee** → customs clearance → state registration. If the registration
  fee is paid before customs, the fee band may be fixed on the payment date, which matters for 2024–2025 cars around 01.01.2027 [VERIFY].
- **2026-11-18, Kazakhstan (youcar cards 13–18.11 Seoul, rate 442.48 ₸/$; findings only, code not changed):**
  (1) **Hybrids pay far less ETS than the €/cm³ minimum in youcar cards:** Grandeur 1.6T HEV 2026 ($39 349): ETS $6 012 (≈15% of price);
  Sorento 1.6T HEV 4WD 2026 ($41 248): ETS $6 994 (≈17%). The diesel Sorento 2.2D 2026 ($34 588) pays $13 366 (min 5.5 €/cm³), so the hybrid ends
  **cheaper turnkey (24.60 vs 24.79 M ₸)** although it costs $6.7k more in Korea. ETS (Decision 107) covers all of heading 8703 and the cards
  give no legal basis for the lower hybrid line. Our calculator applies normal ETS to hybrids. Ask a broker before quoting a hybrid below the
  €/cm³ minimum [VERIFY]. (2) **ETS lines that don't match their labels:** Audi Q8 50 TDI 2026 ($95 363): ETS $36 159 labelled "48%" (≈38%,
  and below the 15 €/cm³ minimum youcar used for X7 40d on 17.11); Kia K5 1.6T 2023 ($14 759): $4 915 labelled "54%" (≈33%). Treat youcar
  ETS lines as unreliable for young cars. (3) **Registration bands seen today:** 2026 cars — 1 082 ₸ (0.25 MRP); 2023 cars — 2 162 500 ₸
  (500 MRP), which is above the K5's whole ETS. (4) **Over-5-year cars "только на ИП":** S 560 L 2018 — customs (ИП) $15 975, GLS 580 2020 — $25 104,
  both with registration 2 162 500 ₸ + recycling fee 2 486 875 ₸ (4.0 L). Our calculator has no ИП mode. Don't quote over-5-year cars to
  individuals after 30.12.2026.
- **2026-11-19, Kazakhstan hybrids — is there an official lower duty? (legal check; findings only, code not changed):**
  **No official reduced ETS line for hybrids imported by individuals was found.** Decision 107 ETS covers heading 8703 by engine volume, and
  KZ explainers (kolesa.kz 30.09/07.10.2026) list no hybrid exception. Only two official hybrid rules exist, both for declaration on a ДТ
  (goods declaration), not the ПТД/ETS route: (1) **serial hybrids EREV, codes 8703 80 000 3/4/5/8 — 0% duty under the KZ WTO exemption list
  from 22.01.2026** (EEC Council decision of 23.12.2025; kolesa.kz) + VAT 16%, recycling fee and registration still due; (2) **parallel hybrids
  where the ICE is stronger than the 30-minute electric-motor power go under a code with 15% duty** — KGD back-charged 421 importers for
  563 BYD Destroyer 05 cars declared at 0% (newtimes.kz, 01.07.2026). Korean 1.6T HEVs (180 hp ICE, ~44–54 kW motor) are parallel hybrids
  with the stronger ICE, so neither 0% nor anything below the normal ETS applies on the ETS route. New youcar cards (19.11 Seoul, 443.32 ₸/$):
  Grand Koleos 1.5 E-Tech 2024 ($25 755) — ETS $6 080 (≈24%), Staria HEV 2025 ($24 543) — $7 006 (≈29%); no VAT line, so this is not a
  "15% + VAT 16%" ДТ calculation either; registration again at EV rates (250 / 25 MRP). Per cm³ the youcar hybrid lines are ≈3.4–4.0 €/cm³,
  i.e. they look like a per-cm³ rate rather than 48% of price, with no legal basis found [VERIFY with a broker]. **Quote hybrids with normal
  ETS (as the calculator does) and warn about back-charge risk if a competitor quotes lower.** Same day, a 3–5-year car beats a young one on
  ETS: X5 30d 2022 ($54 539) pays $10 153 (3 €/cm³) vs GLB 200d 2025 ($39 389) $17 631 (48%) — consistent with our calculator's age brackets.
- **2026-11-20, Kazakhstan (youcar cards created 20.11 Seoul, rate 448.87 ₸/$; findings only, code not changed):**
  (1) **Same year, same body, 13 M ₸ apart because of the ETS base.** Mercedes E 250 W213 2023 ($31 014) shows ETS **$36 788** labelled
  "до 3 лет · 48%" — more than the car's price (48% of the invoice would be ≈$14 900), so the base must be ≈$76.6k, i.e. the reference
  customs value, not the purchase price (same pattern as 630i GT 2023 on 15.11) [VERIFY with youcar/broker]. Total 35.88 M ₸ vs
  E 350 4MATIC 2023 ($25 395, ETS $12 911) at 22.64 M ₸. Our calculator uses the purchase price (ТК ЕАЭС art. 267); before quoting a young
  Mercedes/BMW, warn the client that KGD may apply a higher reference value. (2) **Registration by year confirmed again:** 530i G60 2024
  ($37 914) pays 2 162 500 ₸ (500 MRP), 530i G60 2025 ($45 117) 216 250 ₸ (50 MRP); ETS identical ($12 415, 5.5 €/cm³). Turnkey gap
  only 1.29 M ₸ for a $7.2k price gap. (3) **Hybrids again at half registration:** Sorento 1.6T HEV 2023 — 1 081 250 ₸ vs 2 162 500 ₸ for
  petrol E 350 2023; ETS $4 618 "по возрасту и объёму" (≈16% of price). No legal basis found (see 19.11) [VERIFY]. (4) **>3.0 L pays twice:**
  Palisade 3.8 2022 ($18 115): ETS $15 352 (3.6 €/cm³) + recycling 2 486 875 ₸ + registration 2 162 500 ₸ → 22.2 M ₸ (×2.73);
  Carnival 3.5 2024 ($26 919): ETS $13 715 (labelled "до 3 лет, не менее 3.5 €/cm³") → 26.09 M ₸. Palisade 2.5T HEV 2025 ($40 568):
  ETS $11 130, registration 108 125 ₸ → 26.93 M ₸ (+48%). (5) FX: youcar moved 443.32 → 448.87 ₸/$ (+1.25%); NBK 20.11 = 448.72 ₸/$
  (+0.9% vs 12.11). EUR/USD vs 12.11: +1.1–1.45% depending on source (CBR 20.11 0.912 €/$, ECB 19.11 0.910) — under the 1.5% threshold,
  `costs.json` unchanged.
- **2026-11-21, Kazakhstan / Kyrgyzstan / Georgia / Russia (youcar cards created 20–21.11 Seoul, rate 454.27 ₸/$; findings only, code and JSON not changed):**
  (1) **2027–2029 budget law passed parliament:** Kurultai approved it in 2nd and adopted it in 3rd reading on 18.11.2026 (zakon.kz,
  forbes.kz); MZP raised to 110 000 ₸ in the 2nd reading. MRP 4 693 ₸ from 01.01.2027 is confirmed only in the Minfin draft; the
  adoption news does not quote it and no presidential signature was found [VERIFY]. When confirmed: registration >3 yrs 500 MRP =
  2 346 500 ₸, recycling fee 2–3 L 175 MRP = 821 275 ₸ — update `kazakhstan.json` for vehicles released from customs in 2027.
  (2) **Petrol vs hybrid, same model, same price in Korea:** Palisade LX3 2.5T 2026 ($40 800) — ETS $18 777 ("до 3 лет · 48%"), total
  30.71 M ₸; Palisade 2.5T HEV 2025 ($40 568, 20.11) — ETS $11 130, total 26.93 M ₸. Sorento HEV 2024 ($33 867) — ETS $5 301 (≈16%),
  registration 1 081 250 ₸ (half). Still no legal basis for the lower hybrid line (see 19.11) — keep quoting hybrids with normal ETS.
  (3) **ETS below the stated 48%:** X5 30d 2026 ($70 460) shows $28 951 "48% от стоимости" = 41% of the card price; Palisade 2026 46%.
  Base appears to differ from the card price (maybe price excl. something or a different FX) [VERIFY]. Our calculator is more conservative here.
  (4) **New car registration again 1 082 ₸ (0.25 MRP)** for 2026 cars; 2025 — 216 250 ₸; 2024 (E 450) — 2 162 500 ₸, consistent with
  20.11. **520i G30 2021 is already shown as "Таможенный платёж (ИП)" $4 956** — youcar treats a 2021 car as over 5 years for individuals.
  (5) **FX:** youcar 448.87 → 454.27 ₸/$ (+1.2% in a day, +2.5% since 19.11). No NBK figure for 21.11 found; `costs.json` untouched
  (owner updated it).
  (6) **Kyrgyzstan body-import ban:** no signed extension found by 21.11. Resolution No. 357 (20.05.2026) was published 22.05 and the
  ban starts 3 days after entry into force for 6 months (kaktus.media, 24.05), so the end could be ≈25.11, not 22.11 [VERIFY]. Affects
  only bodies (8707 10 900 0), not whole cars — `kyrgyzstan.json` unchanged.
  (7) **Georgia:** from 16.11.2026 a 450 ₾ fee per car for customs clearance of **re-export** (Minfin of Georgia, Revenue Service;
  lada.kz 18.11 citing NewsGeorgia); exempt — cars sold abroad after first registration in Georgia and after temporary import. Does not
  apply to import into Georgia (our Tbilisi quotes unchanged), but adds ≈$173 to Korea → Poti → Central Asia transit deals.
  (8) **Russia:** exporters already print two prices — TAauto BMW X4 20i 2022: 5.53 M ₽ now, 5.73 M ₽ from 01.01.2027 (+3.6%), in line
  with the +10–20% recycling-fee indexation (decree 1255). Draft rules of 10.11 unchanged.
- **2026-11-22, Kazakhstan / Kyrgyzstan / Russia (youcar cards created 20–21.11 Seoul, rate 453.83 ₸/$; findings only, code and
  country JSON not changed; `costs.json` KZT only):**
  (1) **FX:** NBK official rate 21.11 and 22.11.2026 = **455.00 ₸/$** (nationalbank.kz rss; 12.11 was 444.76, +2.3% > 1.5% threshold)
  → `costs.json` KZT set to 455.0. Other rates untouched (owner updated them 20.11).
  (2) **Budget 2027–2029:** still no presidential signature found; MRP 4 693 ₸ remains a draft figure [VERIFY]. Order No. 293
  (Euro-5, ≤5 yrs from 30.12.2026): no new text found. `kazakhstan.json` unchanged.
  (3) **youcar ETS base ≠ purchase price (strongest evidence so far):** E 200 W214 2026 ($43 529) — ETS $55 920 labelled
  "до 3 лет · 48%" (= 48% of ≈$116.5k, total 48.45 M ₸); E 450 W214 2026 ($63 792) — ETS $19 606 (48% of ≈$40.8k, 41.49 M ₸);
  X5 40i 2026 ($99 066) — $27 897 (48% of ≈$58.1k); Sorento 2.2D 2025 new ($43 454) — $8 744 (48% of ≈$18.2k); Palisade HEV 2WD
  2026 ($42 403) — $13 083. The base is clearly an internal/reference valuation, not the card price, in both directions. Under
  TC EAEU art. 267 the base is the transaction value with documents [VERIFY KGD practice]. **Our calculator keeps the purchase price.**
  When a client shows a competitor's quote, compare the implied base (ETS ÷ 0.48) first.
  (4) **Minimum €/cm³ applied instead of 48%:** X5 30d 2025 ($64 543) — $25 274 "не менее 7.5 €/см³" (= 7.5 × 2 993 cm³ at ≈1.126 $/€),
  although 48% of the card price would be ≈$31k. Same for X5 M60i 2024 (4.4 L) — $37 086 "не менее 7.5 €/см³"; recycling fee for
  >3 L 2 486 875 ₸ and registration 2 162 500 ₸.
  (5) **Over-5-year car:** X5 30d 2020 — "Оформление только на ИП", line "Таможенный платёж (ИП)" $8 749, registration 2 162 500 ₸.
  Registration pattern unchanged: 2026 — 1 082 ₸, 2025 — 216 250 ₸ (HEV 2025 — 108 125 ₸), 2023 — 2 162 500 ₸.
  (6) **Kyrgyzstan body ban:** no signed extension found on 22.11 (only the Minekonomiki draft of 20.10: new resolution would enter
  into force 10 days after publication + 3 days). Check again 24–26.11 [VERIFY]. `kyrgyzstan.json` unchanged (bodies only).
  (7) **Russia sanity check:** ASIA EXPRESS Sonata 2.0 2022 (160 hp) — 2.30 M ₽ turnkey RF; our real deal Sonata 2023 — 2.35 M ₽
  (Vladivostok). TAauto K3 1.6 2023 — 1.78 M ₽ Vladivostok (broker fee absorbed until 31.12.2026).
- **2026-11-23, all markets (findings only; code, country JSON and `costs.json` not changed):**
  (1) **FX:** NBK official rate 23.11.2026 = 455.00 ₸/$ (unchanged vs 21–22.11; KRW 33.98 ₸/100 → ≈1 339 ₩/$). CBR 21.11:
  82.19 ₽/$, KGS 87.45, GEL 2.593, EUR 0.910, KRW ≈1 331. All within 0.5% of `costs.json` → no update.
  (2) **Kazakhstan:** budget 2027–2029 still not signed in search results (last step: Kurultai 18.11); MRP 4 693 ₸ stays a draft
  [VERIFY]. Order No. 293 (Euro-5, ≤5 yrs from 30.12.2026): no new text. `kazakhstan.json` unchanged.
  (3) **Kyrgyzstan body ban (8707 10 900 0):** no signed extension found on 23.11 (Seoul). The kaktus.media "Кабмин продлил запрет…"
  hit is the old 07.10.2025 article (Resolution No. 633), not a new one. Ban under No. 357 ends 22–25.11; check 24–26.11 [VERIFY].
  Whole cars are not affected. `kyrgyzstan.json` unchanged.
  (4) **Georgia / Russia:** no new rules (Georgia excise since 02.04.2026, re-export fee 450 ₾ since 16.11; Russia: +10–20% recycling
  fee from 01.01.2027 per the 2024 schedule, Minpromtorg draft of 10–12.11 still a draft).
  (5) **Market check, Kazakhstan resale vs exporter quotes:** kolesa.kz "из Кореи" listings 22.11: Santa Fe MX5 2.5 05/2025 (24.5k km) —
  21.0 M ₸ resale vs youcar turnkey Santa Fe MX5 2024 — 22.9 M ₸ (16.11). Already-imported Korean cars are now priced near the
  turnkey level, so the import argument for Almaty is "newer/cleaner + your own documents", not "much cheaper" [VERIFY per model].
- **2026-11-24, all markets (youcar cards created 23–24.11 Seoul, rate 453.85 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX:** NBK official rate 24.11.2026 = 455.12 ₸/$ (KRW 33.81 ₸/100 → ≈1 346 ₩/$); CBR 24.11: 82.15 ₽/$, KGS 87.45, GEL 2.593,
  EUR 0.910, KRW ≈1 337. All within 1% of `costs.json` → no update.
  (2) **Kazakhstan:** budget 2027–2029 still not signed in search results (24.11; last year's was signed 08.12.2025); MRP 4 693 ₸
  stays a draft [VERIFY]. Order No. 293 (Euro-5, ≤5 yrs from 30.12.2026): nothing new. `kazakhstan.json` unchanged.
  (3) **youcar.kz is back (HTTP 200 on 24.11).** Fixed lines unchanged: Korea costs $800, freight $2 600 (sedan/SUV) or $2 800
  (minivan, X6, GLS), broker $300, SBKTS + GLONASS $400, SVH $100 + $100, import $70, transfer $100, recycling check $100, EPTS $200,
  plates 12 000 ₸, tech passport 5 000 ₸, company fee $700 (≈$2 000 local services + fee on top of duty/recycling/registration).
  (4) **ETS base again ≠ purchase price:** BMW Z4 sDrive20i 2025 ($37 586) — ETS $38 457 "до 3 лет · 48%" (= 48% of ≈$80.1k, more
  than the car itself; total 38.09 M ₸, ×2.23). Kia K8 3.5 2025 ($28 941) — $21 472 "не менее 5.5 €/см³" (= 5.5 × 3 470 cm³), plus
  recycling fee >3 L 2 486 875 ₸ (total ×2.15). GLS 580 2024 — $67 078 "не менее 15 €/см³". Meanwhile 3–5-year cars pay by volume:
  Cayenne 3.0 2023 ($69 159) — ETS $10 139, total 41.84 M ₸ (+33%); X6 40i 2022 — $10 149 (+54%). Practical rule for Almaty quotes:
  **2022–2023 cars with 2–3 L engines have the lowest markup; young cars over 3 L or with a high reference value are ×2+.**
  (5) **Registration anomalies [VERIFY]:** Audi Q3 2024 charged 500 MRP (2 162 500 ₸) although "до 3 лет" ETS was applied — possibly
  an early production date. Hybrids 2023 (Grandeur 1.6 HEV, Panamera 4 E-Hybrid) — 1 081 250 ₸ (250 MRP, half rate), same pattern as
  before; our calculator still treats hybrids as ICE.
  (6) **Over-5-year cars ("только на ИП"):** Carnival 2.2D 2021 — "Таможенный платёж (ИП)" $2 922; G80 2.5T 2020 — $6 105.
  (7) **Kyrgyzstan body ban (8707 10 900 0):** term under Resolution No. 357 ended 22.11 (economist.kg); no signed extension found on
  24.11 (24.kg, economist.kg, kaktus.media) — status "lapsed or not yet published" [VERIFY cbd.minjust.gov.kg]. Whole cars are not
  affected. `kyrgyzstan.json` unchanged.
  (8) **Georgia / Russia:** no new rules. Russia: Minpromtorg draft of 10.11 still a draft; +10–20% recycling fee from 01.01.2027 per
  the 2024 schedule.
- **2026-11-25, all markets (youcar cards created 25.11 Seoul, rate 458.35 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX:** NBK official rate 25.11.2026 = 458.28 ₸/$ (EUR 501.45, RUB 5.59, KRW 34.13 ₸/100 → ≈1 343 ₩/$, ≈0.914 €/$, ≈82.0 ₽/$).
  KZT +0.7% vs `costs.json` (455.0), KRW +0.6%, EUR +0.7% → below the 1.5% threshold, no update.
  (2) **Kazakhstan:** budget 2027–2029 still not signed in search results on 25.11 (forbes.kz, prg.kz; last stage — Kurultai 18.11);
  MRP 4 693 ₸ stays a draft [VERIFY]. Euro-5 / ≤5 yrs order (in force 30.12.2026): only old retellings (Interfax 02.11, lada.kz);
  the number 293 still not confirmed by an open source [VERIFY adilet]. `kazakhstan.json` unchanged.
  (3) **youcar: big engine vs year, same model (Carnival 3.5 V6 petrol).** 2023 Noblesse ($22 157) — ETS "3–5 лет · 3.6 €/см³"
  $14 067, recycling >3 L 2 486 875 ₸, total 23.97 M ₸ (×2.36). 2021 Signature ($20 655, "только на ИП") — customs payment (IP)
  only $4 945, total 19.10 M ₸ (×2.02). For over-3-L engines the 3–5-year ETS per cm³ is far above youcar's IP line [VERIFY the IP
  rate basis with a broker]. Hyundai Staria 3.5 LPi Cargo 2024 ($18 402): ETS "до 3 лет · не менее 5.5 €/см³" $21 461 > car price,
  total 25.64 M ₸ (×3.04); youcar treats the cargo van as M1 with the >3 L recycling fee [VERIFY N1 category].
  (4) **Over-5-year cars via IP (youcar 25.11):** GLS 400 d 2020 — IP payment $24 059 (≈63% of the $38 298 price, diesel 2.9 L);
  S 350 d 2017 — $9 225; Cayenne GTS 3.6 2017 — $11 669; A5 45 TFSI 2020 — $4 706; Tucson 1.6T 2021 — $3 112. The IP line is not a
  flat €/cm³; our calculator has no IP mode (owner decision).
  (5) **EV check:** Casper Electric 2024 ($17 651) — ETS $2 612 (≈15%), recycling 0, registration 1 081 250 ₸ (half rate), total
  13.0 M ₸ (+61%) — consistent with the EV notes of 04.11.
  (6) **Kyrgyzstan body ban (8707 10 900 0):** still no signed extension in search results on 25.11 (24.kg, economist.kg,
  kaktus.media — only the 20.10 draft). Status "lapsed or not yet published" [VERIFY cbd.minjust.gov.kg]. `kyrgyzstan.json` unchanged.
  (7) **Georgia / Russia:** no new rules (Georgia: excise since 02.04.2026, re-export fee since 16.11; Russia: draft of 10.11 still a
  draft, +10–20% from 01.01.2027 per the 2024 schedule).
- **2026-11-26, all markets (youcar cards created 26.11 Seoul, rate 455.98 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX:** NBK official rate 26.11.2026 = 458.57 ₸/$ (KRW 34.13 ₸/100); CBR 26.11: 82.31 ₽/$, 87.45 KGS/$, 2.592 GEL/$,
  ≈1 344 ₩/$, 0.912 €/$. All within 1% of `costs.json` (KZT +0.8%, KRW +0.6%, EUR +0.5%) → no update.
  (2) **Kazakhstan rules:** budget 2027–2029 still not signed in search results on 26.11 (only Kurultai 18.11); MRP 4 693 ₸ stays a
  draft [VERIFY]. Euro-5 / ≤5 yrs order: nothing new (30.12 per Interfax, 31.12 per lada.kz). `kazakhstan.json` unchanged.
  (3) **ETS check, 3–5 years per cm³ — matches:** Palisade 3.8 2021 (3 778 cm³) — youcar ETS "3–5 лет · 3.6 €/см³" $15 298
  (3 778 × 3.6 = 13 601 € → implied ≈1.125 $/€). Our table gives the same line.
  (4) **ETS lines youcar does not explain [VERIFY with a broker]:** BMW 520i G60 2026 ($41 217) — label "до 3 лет · 48%", but the
  line is $14 217 (≈34.5% of price; implied base ≈$29.6k). 520i G60 2025 ($38 969) — "не менее 5.5 €/см³" $12 371 (1 998 cm³ × 5.5 =
  10 989 € ✓). Palisade LX3 HEV 2025 ($32 599) — ETS $11 129 (≈34%; below the 5.5 €/cm³ minimum of ≈$15.5k for 2 497 cm³),
  registration 108 125 ₸ (EV/hybrid half rate). Santa Fe TM 1.6 HEV 2023 — $3 907 (≈2.2 €/cm³; table 3–5 yrs 1.5–1.8 L says
  2.5 €/cm³). Panamera 4 E-Hybrid 2021 (2 894 cm³) — $13 721 (≈4.2 €/cm³; table says 3.0 €/cm³ for 2.3–3.0 L), registration
  1 081 250 ₸ (half rate). Hybrids keep getting non-table ETS lines and half-rate registration in youcar cards; our calculator
  treats hybrids as ICE — keep it until a broker confirms.
  (5) **IP-only cars (youcar 26.11):** GLE 450 2019 — IP payment $9 521 (≈36% of $26 604); Santa Fe 2.2D 2019 — $2 593;
  G 63 2021 — $33 534 (≈28% of $118 031); Carnival 2.2D 2018 — $2 388 (but registration 2 162 500 ₸ + recycling 1 081 250 ₸ =
  $7 114 ≈ the car price $7 194). Still no IP mode in the calculator (owner decision).
  (6) **Kyrgyzstan / Georgia / Russia:** no new rules (no signed body-ban extension found on 26.11 [VERIFY cbd.minjust.gov.kg];
  Georgia excise since 02.04, re-export fee since 16.11; Russia draft of 10.11 still a draft).
- **2026-11-27, all markets (youcar cards created 27.11 Seoul 03:23–03:32, rate 456.32 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX:** NBK official rate 27.11.2026 = 458.85 ₸/$ (EUR 503.5 ₸, KRW 34.14 ₸/100 → ≈1 344 ₩/$, RUB 5.59 ₸, KGS 5.25 ₸,
  GEL 179.24 ₸). Vs `costs.json`: KZT +0.85%, KRW +0.7%, EUR +0.4%, RUB −0.4% → all under 1.5%, no update.
  (2) **Kazakhstan rules:** budget law 2027–2029 still not signed in search results on 27.11 (Kurultai 18.11; only the decree on the
  2 trn ₸ National Fund transfer is signed, kapital.kz). MRP 4 693 ₸ stays a draft [VERIFY]. Euro-5 / ≤5 yrs order: nothing new.
  `kazakhstan.json` unchanged.
  (3) **Registration 500 MRP on 2024 cars:** youcar charges 2 162 500 ₸ registration on K5 2024 and Casper 2024 (same as for 3+
  years). Our note of 13–14.11 ("by year of manufacture incl. that year, 2024 car released before 31.12.2026 pays 50 MRP") is not
  what youcar applies [VERIFY with a broker, art. 615 of the new Tax Code]. Calculator logic unchanged (owner decision).
  (4) **ETS checks:** K8 2.5 2023 (2 497 cm³) — "3–5 лет · 3 €/см³" $8 468 (2 497 × 3 = 7 491 € → ≈1.13 $/€) ✓ matches our table.
  K5 2.0 2024 — "до 3 лет · не менее 3.5 €/см³" $7 913 (1 999 × 3.5 = 6 997 € ✓). Casper 1.0 2024 — label "до 3 лет · 54%" but
  $4 188 ≈ 37% of $11 275 [VERIFY base]. Grandeur GN7 1.6 HEV 2023 (3–5 yrs) — $3 971 ≈ 2.5 $/cm³ (≈2.2 €/cm³; table 1.5–1.8 L
  says 2.5 €/cm³) + half-rate registration 1 081 250 ₸: hybrids again below the table [VERIFY]. G80 Electrified 2022 — customs
  $6 709 (≈18% of $37 508), recycling 0, half registration.
  (5) **IP-only cars (27.11):** S 580 L 2021 — IP payment $23 688 (≈39% of $60 134); X6 30d 2018 — $9 392 (≈45%); GLC 300 e 2020 —
  $6 562 (≈25%); Porsche 718 GTS 2018 — $6 562; 740Li 2018 — $9 884; Carnival 2.2D 2021 — $2 921 (≈18%); Morning 1.0 2021 —
  $1 012 (≈12%). Still no IP mode in the calculator (owner decision).
  (6) **Korea → UAE origin (MOEF/KCS, 18.11):** from 01.04.2027 customs will issue certificates of origin for used cars to the UAE
  by VIN (CEPA preference). Not relevant for EAEU/Georgia quotes.
  (7) **Kyrgyzstan / Georgia / Russia:** no new rules (no signed body-ban extension found on 27.11 [VERIFY cbd.minjust.gov.kg];
  Georgia excise since 02.04, re-export fee since 16.11 — autobridge.ge Sportage 2022 / Tucson 2021 "in Korea": excise 2 400 ₾ =
  1.5 ₾/cm³ ✓ matches `georgia.json`; Russia draft of 10.11 still a draft).
- **2026-11-28, all markets (youcar cards created 28.11 Seoul 03:16–03:26, rate 456.86 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX:** NBK official rate 28.11.2026 = 458.13 ₸/$ (EUR 502.29 ₸, KRW 34.35 ₸/100 → ≈1 334 ₩/$, RUB 5.58 ₸ → ≈82.1 ₽/$,
  KGS 5.24 ₸ → ≈87.4 сом/$, GEL 178.96 ₸ → ≈2.56 ₾/$; https://nationalbank.kz/rss/get_rates.cfm?fdate=28.11.2026). Vs `costs.json`:
  KZT +0.7%, KRW −0.1%, EUR +0.5%, RUB −0.4%, KGS 0%, GEL −1.3% (NBK cross, not NBG) → all under 1.5%, no update.
  (2) **Kazakhstan rules:** budget law 2027–2029 still not signed in search results on 28.11 (only Kurultai adoption 18.11). MRP
  4 693 ₸ stays a draft [VERIFY akorda.kz]. Euro-5 / ≤5 yrs order (from 30.12.2026): nothing new (today's results repeat 02.11 reports
  and do not name № 293 of 28.10.2026; full text on adilet still not found [VERIFY]). `kazakhstan.json` unchanged.
  (3) **ETS 3–5 years — all four checks match our table (≈1.13 $/€):** A6 45 TDI 2022 (2 967 cm³ × 3 €) $10 047 ✓; K5 2.0 2022 and
  X3 20i 2022 (1 998–1 999 cm³ × 2.7 €) $6 111–6 114 ✓; Staria 2.2D 2023 (2 199 × 2.7 €) $6 720 ✓.
  (4) **ETS "до 3 лет · 50%" on 2026 cars does NOT follow one base:** C200 2026 $22 557 = 58.6% of $38 517; G 450 d 2026 $97 117 =
  53.9% of $180 097; GV80 Coupe 2026 $30 542 = 43.4% of $70 374. E 200 2026 card shows $58 247 = 129% of $45 024 → treated as broken
  data, not added to the CSV. For new cars always quote ETS with [VERIFY base] until a broker confirms how customs value is built.
  (5) **New-car registration:** all 2026 cards charge 1 082 ₸ (0.25 MRP) vs 2 162 500 ₸ (500 MRP) on 2019–2023 cars. Recycling fee
  2 486 875 ₸ on >3.0 L petrol (GV80 3.5, G90 3.8), 1 081 250 ₸ on 3.0 L diesel (G 450 d, A6) and 2.2 diesel, 756 875 ₸ on 2.0 petrol.
  (6) **IP-only cars (28.11):** Sorento 2.2D 2020 — IP payment $3 062 (≈19% of $15 891); Sorento 2.2D 2021 — $3 513 (≈29%);
  G90 3.8 2019 — $6 349 (≈31%). Still no IP mode in the calculator (owner decision).
  (7) **Kyrgyzstan / Georgia / Russia:** no new signed rules on 28.11 (KG body ban: last signed act still № 357 of 20.05.2026
  [VERIFY]; Georgia: excise since 02.04, re-export fee 450 ₾ since 16.11; Russia: utilization draft of 10.11 still a draft, +10% from
  01.01.2027 per decree № 1713). autobridge.ge Kona 1.6 HEV 2021 "in Korea": excise 960 ₾ (hybrid −60%, vs 2 400 ₾ for 1.6 petrol)
  ✓ matches the hybrid rule already in `georgia.json`.
- **2026-11-29, all markets (youcar cards created 29.11 Seoul 03:18–03:26, rate 457.48 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX:** NBK official rate 29.11.2026 = 458.13 ₸/$ (unchanged vs 28.11; EUR 502.29 ₸, KRW 34.35 ₸/100 → ≈1 334 ₩/$, RUB 5.58 ₸,
  KGS 5.24 ₸, GEL 178.96 ₸; https://nationalbank.kz/rss/get_rates.cfm?fdate=29.11.2026). Vs `costs.json`: KZT +0.7%, KRW −0.1%,
  EUR +0.5%, RUB −0.4%, KGS 0%, GEL −1.3% (NBK cross) → all under 1.5%, no update.
  (2) **Kazakhstan rules:** budget law 2027–2029 still not signed in search results on 29.11 → MRP 4 693 ₸ stays a draft [VERIFY
  akorda.kz / adilet]. Order № 293 (Euro-5, ≤5 yrs, from 30.12.2026): nothing new. EPTS ≤5 yrs (Minpromstroy order of 23.09.2026,
  in force ≈26–28.09) is old news, already in `kazakhstan.json`. Profile unchanged.
  (3) **ETS checks — all five fixed-rate lines match our table; youcar converts € at ≈1.127 $/€** (NBK cross on 29.11 = 1.096 $/€,
  so youcar's € lines are ≈2.8% higher than an NBK-based calculation): Grandeur GN7 2.5 2024 (2 497 cm³ × 3.5 € "до 3 лет, не менее")
  $9 852 ✓; Sorento 2.2D 2024 (2 151 × 3.5 €) $8 495 ✓; K5 2.0 LPI 2025 (1 999 × 3.5 €) $7 898 ✓; AMG GT 43 2023 (2 999 × 3 €, 3–5 yrs)
  $10 140 ✓; G90 3.5T 2023 (3 470 × 3.6 €) $14 058 ✓.
  (4) **"до 3 лет · 50%" lines again follow no single base:** E 300 2024 $15 454 = 33% of $46 198; 523d 2025 $27 694 = 61% of
  $45 440; Sonata 1.6T 2025 $9 257 = 46% of $20 221. **BMW 630i GT 2024 card: $40 184 = 96% of $41 654 → treated as broken data, not
  added** (same as E 200 on 28.11). Keep quoting new-car ETS with [VERIFY base].
  (5) **Registration tiers seen on youcar 29.11 (KZT):** 2026 → 1 082; 2025 → 216 250 (50 MRP); 2024 and older → 2 162 500 (500 MRP).
  Our profile gives the same three amounts by age. **New: youcar charges hybrids half:** Kona HEV 2025 → 108 125, XM3 E-Tech HEV
  2022 → 1 081 250. Our profile halves only EV (`fuel: ev`), so for hybrids our quote may be higher by up to ≈1.08 M ₸ [VERIFY with
  the Tax Code / spec-TsON before changing `kazakhstan.json`]. Hybrid ETS lines are also low: Kona HEV 2025 $3 170 (14% of price),
  XM3 HEV 2022 $2 115 (14%) [VERIFY base].
  (6) **EV:** Ray EV 2026 ($20 070) — ETPS $2 000, recycling 0, registration 1 082 ₸ → 12.72 M ₸ (×1.39). Our profile uses the
  ETT 15% + VAT 16% route for EV (≈31% ≈ $6 200 here) → for a cheap new EV our quote may be ≈$4 000 higher than youcar's [VERIFY which
  regime youcar applies].
  (7) **Kyrgyzstan / Georgia / Russia:** no new signed rules on 29.11. KG body-ban extension still not signed (№ 357 expired 22.11
  [VERIFY]). Georgia autobridge.ge C 220 2016 "in Korea": excise 9 900 ₾ = 2 200 cm³ × 4.5 ₾ (older than 6 yrs) ✓ `georgia.json`;
  Sportage 1.6 HEV 2022: excise 960 ₾ (−60% hybrid) ✓. Russia: +10–20% recycling from 01.01.2027 (already noted), draft of 10.11 idle.
- **2026-11-30, all markets (youcar cards created 30.11 Seoul 03:12–03:19, rate 457.48 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX:** NBK official rate 30.11.2026 = 458.13 ₸/$ (EUR 502.29 ₸, KRW 34.35 ₸/100 → ≈1 334 ₩/$, RUB 5.58 ₸, KGS 5.24 ₸,
  GEL 178.96 ₸; https://nationalbank.kz/rss/get_rates.cfm?fdate=30.11.2026). CBR 28.11: 82.2732 ₽/$, 90.2948 ₽/€ (→0.911 €/$),
  61.2744 ₽/1000 ₩ (→≈1 343 ₩/$), 94.0803 ₽/100 сом (→87.45 сом/$), 31.7449 ₽/₾ (→2.592 ₾/$) (cbr-xml-daily.ru). Vs `costs.json`:
  KZT +0.7%, KRW +0.6%, EUR +0.3%, RUB −0.2%, KGS 0%, GEL −0.1% → all under 1.5%, no update.
  (2) **Kazakhstan rules:** budget law 2027–2029 still not signed in search results on 30.11 (only Kurultai adoption 18.11; last
  year's budget was signed 08.12.2025) → MRP 4 693 ₸ stays a draft [VERIFY]. Order № 293 (Euro-5, ≤5 yrs): spinform card still
  "не вступил в действие", start 30.12.2026 — nothing new. `kazakhstan.json` unchanged.
  (3) **Old cars via ИП (youcar 30.11, 2015–2018 stock):** fixed costs barely depend on car price. Passat 2.0 TSI 2018: $6 808 →
  $21 330 (×3.13): registration 2 162 500 ₸ ($4 727) > "таможня (ИП)" $2 405; recycling 756 875 ₸; Korea $800 + freight $2 600 +
  local services ≈$2 336. Grand Starex 2.5D 2018 $7 422 → $24 702 (×3.33, ИП customs $4 254). G80 3.3 2018 / G90 3.3T 2018:
  recycling 2 486 875 ₸ (>3 L), ИП customs $5 524 / $5 582. The ИП customs line is far below physical-person ETS for 3–5 yrs
  (E 220 d 2017 2.0 — $3 902 vs GV70 2022 2.2 at 2.7 €/cm³ — $6 566) [VERIFY how youcar computes the ИП line: duty+VAT on declared
  value?]. Our calculator models physical-person ETS only → for >5-yr cars (ИП route) our quote is not comparable; say so to the client.
  (4) **EV/hybrid registration:** Ioniq 6 2022 — registration 1 081 250 ₸ (half of 500 MRP), recycling 0, ETPS $4 643 (24% of
  price, base not shown [VERIFY]). Niro HEV 2017 — registration 1 081 250 ₸ (half again for a hybrid) → second day in a row youcar
  halves hybrids; our profile halves only EV [VERIFY in Tax Code before changing `kazakhstan.json`].
  (5) **Carnival 2.2D 2021** shown without "только ИП" (17.27 M ₸, ETS 3–5 yrs 2.7 €/cm³ $6 566). After 30.12.2026 a 2021 car is
  past 5 years from manufacture → check the build month before quoting it for a physical person.
  (6) **Kyrgyzstan / Georgia / Russia:** no new signed rules found on 30.11. KG body-ban extension: only the April/October drafts
  (kaktus.media 08.04, economist.kg 20.10), no signed resolution [VERIFY cbd.minjust.gov.kg]. Georgia: no change since the 16.11
  re-export fee. Russia: +10–20% recycling from 01.01.2027 already in the 2024 scale; draft rules of 10.11 still a draft.
- **2026-12-01, all markets (youcar cards created 01.12 Seoul 03:23–03:31, rate 455.57 ₸/$ (was 457.48); findings only, code,
  country JSON and `costs.json` not changed):**
  (1) **FX:** NBK official rate 01.12.2026 = 456.94 ₸/$ (−1.19), EUR 498.20 ₸ (→0.9172 €/$), KRW 34.38 ₸/100 (→≈1 329 ₩/$),
  RUB 5.55 ₸ (→≈82.3 ₽/$), KGS 5.23 ₸ (→≈87.4 сом/$), GEL 178.49 ₸ (→≈2.560 ₾/$)
  (https://nationalbank.kz/rss/get_rates.cfm?fdate=01.12.2026). Vs `costs.json`: KZT +0.4%, EUR +1.0%, KRW −0.4%, RUB −0.2%,
  KGS −0.1%, GEL −1.3% → all under 1.5%, no update. Watch GEL and EUR tomorrow.
  (2) **Kazakhstan rules:** budget law 2027–2029 still not reported as signed on the morning of 01.12 (Kurultai adoption only;
  last year's budget was signed 08–09.12.2025) → MRP 4 693 ₸ stays a draft [VERIFY]; `kazakhstan.json` `_upcoming_2027` unchanged.
  Order № 293 (Euro-5, ≤5 yrs from manufacture, from 30.12.2026): nothing new.
  (3) **"Таможня (ИП)" is not one formula.** Same age, same exporter, same day: BMW 620d GT 2021 (2.0 diesel, $20 472) → ИП customs
  **$17 682 (86% of price)**; Hyundai Grandeur IG 3.0 LPI 2021 ($16 735) → **$3 790**; GLE 400 d Coupe 2020 (2.9 D, $40 259) →
  $10 941; Cayenne 2019 (3.0, $37 291) → $13 486; G70 3.3T 2019 → $5 605; K9 3.8 2019 → $5 420. The smaller German engine pays the
  most, so neither €/cm³ nor % of purchase price explains it → most likely a reference-value (справочная стоимость) base for German
  cars [VERIFY with a broker]. Rule for quotes: never promise an ИП customs figure for a German car >5 yrs without a broker's
  calculation; mark it [VERIFY]. Note: Grandeur 2021 is already "только на ИП" at youcar, while Carnival 2021 (30.11) was not →
  youcar goes by build month; check the month on every 2021 car.
  (4) **ETPS base for cars ≤3 yrs is not the purchase price at youcar.** E 300 4MATIC W214 2024: price $49 392, ETPS "до 3 лет · 50%"
  = **$15 454** — exactly the same as the E 300 2024 priced $46 198 on 29.11 → implied base ≈$30.9 k (fixed per model). BMW 320i
  2025: price $28 539, ETPS **$12 323** = minimum 5.5 €/cm³ × 1 998 cm³ (≈10 989 €), although 48% of the purchase price would give
  ≈$13.7 k. Our calculator applies ETS to the purchase price → for young Germans our ETS line can be **higher** than youcar's by
  $1–9 k. Do not "fix" the code; tell the client the base is the customs value accepted by the post (invoice vs reference value)
  [VERIFY].
  (5) **Checks that match our profile:** Rexton Sports Khan 2.2D 2023 — ETPS 3–5 yrs 2.7 €/cm³ = $6 558 ✓; registration 216 250 ₸
  for a 2025 car and 2 162 500 ₸ for 2023–2024 ✓; recycling 2 486 875 ₸ for >3 L (G70 3.3T, K9 3.8) and 1 081 250 ₸ for 2–3 L ✓;
  freight $2 600 per car in a pair, $2 800 for GLE ✓ (our $2 800).
  (6) **Kyrgyzstan / Georgia / Russia:** no new signed rules on 01.12. KG body-ban extension still a draft (economist.kg 20.10).
  Georgia: autobridge.ge Sportage 1.6 HEV 2021 "located in Korea" — excise 960 ₾ (hybrid), duty 100 ₾, fee 150 ₾ ✓ `georgia.json`.
  Russia: 2027 recycling indexation follows decree № 1255 (2024 schedule); new rules for the personal-use rate (register within a
  month, own ≥1 year) still a draft — keep `russia.json` as is.
- **2026-12-03, all markets (youcar cards created 03.12 Seoul 03:17–03:25, rate 454.58 ₸/$ (was 452.24); findings only, code,
  country JSON and `costs.json` not changed):**
  (1) **FX (official, 03.12.2026):** NBK 454.49 ₸/$, EUR 493.30 ₸ (→0.9213 €/$), KRW 34.24 ₸/100 (→≈1 327 ₩/$)
  (https://nationalbank.kz/rss/get_rates.cfm?fdate=03.12.2026); CBR 83.0426 ₽/$, 90.5746 ₽/€ (→0.9168 €/$), 62.6879 ₽/1000 ₩
  (→≈1 325 ₩/$); NBG **2.5905 ₾/$** (nbg.gov.ge API, date 03.12). Vs `costs.json`: KZT −0.1%, KRW −0.6%, RUB +0.7%, KGS 0%,
  **GEL −0.2%** (yesterday's −1.4% was the NBK tenge cross, not the official NBG rate), EUR +1.0% (CBR cross) to +1.5% (NBK cross)
  → all at or under the ~1.5% threshold, no update. EUR is at the edge: re-check tomorrow.
  (2) **Kazakhstan rules:** budget law 2027–2029 still not reported as signed on 03.12 (Kurultai adoption 18.11, zakon.kz; no
  Akorda report found) → MRP 4 693 ₸ stays a draft [VERIFY]; `_upcoming_2027` unchanged. Order № 293 (from 30.12.2026): nothing
  new, 27 days left.
  (3) **"Таможня (ИП)" is not simply "German = expensive" (refines 01–02.12):** BMW 530i xDrive 2017 ($16 597) → **$2 858**;
  Kia Carnival 2.2D 2018 ($13 703) → $2 377; Mercedes E 300 2019 ($13 558) → $5 142; GLC 220 d 2020 ($26 469) → $5 590;
  MINI Countryman SD 2021 ($17 519) → $4 848; Hyundai Palisade 2.2D 2021 ($19 004) → $5 537; **Audi Q8 3.0 2021 ($36 942) →
  $12 546**. Neither brand nor engine size explains it (Palisade 2.2 > Mohave 3.0 of 02.12) → most likely the reference value
  of the model and age [VERIFY with a broker]. Rule stays: no ИП customs promise for a >5-yr car without a broker's calculation.
  (4) **Checks that match our profile (3–5 yrs):** Sonata 2.0 2022 → 2.7 €/cm³ = $6 057 ✓; Sorento 2.2D 2022 → $6 514 ✓;
  KGM Torres 1.5T 2022 → **1.7 €/cm³** = $2 886 ✓ (our band cc_max 1501). youcar converts EUR at ≈0.89 €/$ (≈1.12 $/€), our
  file 0.9079 → our ETPS lines are ≈2% lower on 3–5-yr cars [VERIFY which EUR rate customs applies]. Registration 2 162 500 ₸
  (500 MRP) for 2022 and older ✓; recycling 756 875 ₸ (1–2 L) and 1 081 250 ₸ (2–3 L) ✓; freight $2 600–2 800 per car ✓.
  (5) **Korea, MOTIR press release checked (01.12.2026, "2026년 11월 수출입 동향", motir.go.kr/kor/article/ATCL3f49a5a8c/172476):**
  autos $6.23 bn (−2.8%), "신차는 증가했으나, 중고차 감소 영향으로 전체적으로 감소". **The release text gives no used-car %:**
  the −49.5% stays [VERIFY] (maybe in the .hwpx attachment, not opened). Autos to the Middle East (1–25.11) $0.19 bn (−34%); CIS
  −28% is total exports, not cars → the "CIS −61%" from the garbled copy is not confirmed. `korea_side_krw` unchanged.
  (6) **Kyrgyzstan / Georgia / Russia:** no new signed rules on 03.12. KG body-ban extension: still no report [VERIFY]. Georgia:
  no change since the excise of 02.04.2026. Russia: recycling +10–20% from 01.01.2027 per schedule, ≤160 hp personal-use rate
  stays → `russia.json` as is.
- **2026-12-07, all markets (youcar /katalog page 1 open again, 24 cards created 07.12 Seoul 03:23–03:30, rate ≈455.7 ₸/$
  from the ₸/$ pair on the cards; individual card pages still behind a browser check → no Korea price or breakdown, not bypassed;
  findings only, code, country JSON and `costs.json` not changed):**
  (1) **FX (official NBK, 07.12.2026) = same as 05–06.12:** 459.10 ₸/$, EUR 495.60 ₸, KRW 34.72 ₸/100 (≈1 322 ₩/$), RUB 5.54 ₸.
  Vs `costs.json`: KZT +0.9%, EUR +0.3%, KRW −1.0%, RUB +0.5% → under 1.5%, no update. youcar's own rate (≈455.7) is 0.7% below NBK.
  (2) **Turnkey Almaty, same day, same exporter:** Palisade 3.8 2WD 2023 (103 477 km) — 21.41 млн ₸; Palisade 2.2D 2WD 2024
  (50 818 km) — 23.93 млн ₸; Sorento 1.6T HEV 4WD 2024 (18 118 km) — 23.56 млн ₸. A >3 l engine (higher recycling fee) still lands
  2.5 млн ₸ below the diesel one year newer → the cheap Korean price of big-engine SUVs (Herald 02.12: SUV prices falling) can beat
  the fee penalty. Always run both engines in `/caption` before picking the video car.
  (3) **Resale vs turnkey (Kazakhstan):** BMW 530i M Sport G30 2018 (138 670 km) — 12.55 млн ₸ turnkey (youcar 07.12) vs 530i xDrive
  G30 2018 on kolesa.kz Shymkent 17.0 млн ₸ (05.12, asking price, xDrive, mileage not stated). Gap ≈4.45 млн ₸ but cars not identical
  — show as "range", not "saving". Cars older than 5 years (2018–2021) = only via ИП already now; Euro-5 is added from 30.12.2026.
  (4) **Russia (ASIA EXPRESS, post 67615 ≈06.12):** Sportage 2.0 2024 (184 hp per post) 4.03 млн ₽, GLB 250 2022 (224 hp) 4.59 млн ₽,
  Audi A5 2.0 quattro 2021 (204 hp) 4.99 млн ₽ — all above 160 hp, consistent with commercial recycling in `russia.json`.
  (5) **Rules:** none changed. KZ Euro-5 / ≤5 yrs for individuals from 30.12.2026 (23 days; order number still not in news, ministry
  named differently — Mintrans vs Minpromstroy [VERIFY]). KG body-ban extension unconfirmed (only the 20.10 draft) [VERIFY]. Georgia: no
  change since 02.04.2026. Russia: scheduled +10–20% from 01.01.2027; Minpromtorg EAEU draft (target 12.05.2027) still a draft.
- **2026-12-06, all markets (no new youcar cards: youcar.kz returned a browser-verification screen, not bypassed; findings only,
  code, country JSON and `costs.json` not changed):**
  (1) **FX (official NBK, 06.12.2026) = same as 05.12:** 459.10 ₸/$, EUR 495.60 ₸, KRW 34.72 ₸/100, RUB 5.54 ₸, KGS 5.25 ₸,
  GEL 179.41 ₸. Vs `costs.json`: KZT +0.9%, EUR +0.3%, KRW −1.0%, RUB +0.5% → under 1.5%, no update.
  (2) **Resale vs turnkey check (Kazakhstan):** kolesa.kz 05.12 — Palisade LX3 2.5T AWD 2025 (36 000 km, "из Кореи") asks
  34.5 млн ₸ in Astana; youcar turnkey for a newer LX3 2.5T 4WD 2026 was 30.71 млн ₸ (20–21.11, ≈454 ₸/$). German resale "из Кореи":
  530i G60 2025 — 38.0 млн ₸ (Karaganda), 520i G60 2024 — 30.0 млн ₸, E 350 4MATIC 2022 — 27.0 млн ₸ (Almaty). Use these as the
  "market price" line next to our calculator result; they are asking prices, not deals. Add ≈276 тыс. ₸ (registration + recycling at
  MRP 4 693) for anything cleared after 01.01.2027.
  (3) **Korea purchase side (Herald 02.12, Q3 company reports):** K Car average auction price −15.4% y/y (4.51 млн ₩), retail −10.5%;
  Glovis AutoBiz sell-through 60% → 49%; mid/full-size SUV (Palisade, Sorento) prices falling as export demand left. Used-car exports
  Nov 2026 $460 млн (−49.5%). Do not lower `korea_side_krw` fees (they are services, not car prices); re-check real Encar/auction
  prices per car before every quote instead of reusing old Korean prices.
  (4) **Russia 160 hp cliff (exporter examples 03–05.12):** K5 2.0 2024 (160 hp) 3.21 млн ₽ vs Sorento 2.2D 2024 (194 hp) 6.326 млн ₽
  (ASIA EXPRESS); Carnival 2.2D 2022 20.7 млн ₩ → 5.6 млн ₽ Vladivostok (×4.3, Korea Auto Trade). Consistent with `russia.json`.
  (5) **Rules:** none changed. KZ Euro-5 / ≤5 yrs for individuals from 30.12.2026 (24 days; order number still not in news
  [VERIFY]). KG body-ban extension unconfirmed [VERIFY]. Georgia: no change since 02.04.2026. Russia: scheduled +10–20% from 01.01.2027.
- **2026-12-05, all markets (youcar cards created 04.12 Seoul 21:34–22:06, rate 456.99 ₸/$; findings only, code, country JSON and
  `costs.json` not changed):**
  (1) **FX (official NBK, 05.12.2026):** 459.10 ₸/$, EUR 495.60 ₸ (→0.9264 €/$), KRW 34.72 ₸/100 (→≈1 322 ₩/$), RUB 5.54 ₸ (→≈82.87
  ₽/$), GEL 179.41 ₸ (→≈2.559 ₾/$ cross; NBG official was 2.5905 on 03.12), KGS 5.25 ₸ (→≈87.4). Vs `costs.json`: KZT +0.9%, EUR
  +0.3%, KRW −1.0%, RUB +0.5%, KGS 0% → all under 1.5%, no update.
  (2) **Hybrid beats diesel in Almaty:** Santa Fe 1.6T HEV 2025 ($27 972) → 18.40 млн ₸; Sorento 2.2D 4WD 2023 ($22 761) → 20.10 млн ₸.
  HEV lines: ETPS $4 654 (≈17% of price, below 48%/min per cc for <3 yrs [VERIFY]), recycling 756 875 ₸, **registration 108 125 ₸
  (25 MRP = half of 50 MRP)**. Third youcar card where a hybrid gets the half registration rate (Tucson HEV 2023 on 04.12). Search of
  the Tax Code (05.12) found no hybrid half-rate → still [VERIFY]; our profile halves registration only for EVs. Do not promise it.
  (3) **Age band is by manufacture month, registration by year:** Sorento 2023 and Mohave 3.0D 2023 → "до 3 лет, не менее 3,5 €/см³"
  (ETPS $8 379 / $11 505), Audi A3 2023 → "3–5 лет, 2,7 €/см³" ($5 978). All three pay 2 162 500 ₸ registration (500 MRP). Always get
  the exact production month before quoting a 2023 car: the band switch is worth ≈$2–3 k on a 2.2 L.
  (4) **Recycling for 2.2 L Sorento / 3.0 L Mohave = 1 081 250 ₸ (2–3 L) ✓; K8 3.5 LPI 2023 = 2 486 875 ₸ (>3 L) ✓**, ETPS 3–5 yrs
  3.6 €/cm³ = $13 866 ✓ → K8 3.5 ($10 576 in Korea) lands at 18.44 млн ₸ (×3.82). Rule confirmed: no engines >3 L for Kazakhstan.
  (5) **EVs (youcar):** BMW i4 M50 2023 ($46 748) ETPS $12 264 (≈26%), Ioniq 6 2022 ($22 607) ETPS $8 467 (≈37%); recycling 0,
  registration 1 081 250 ₸ (half) ✓ with our EV profile. The ETPS % differs by car → youcar uses a value base, not price [VERIFY].
  (6) **Small cars:** Casper 1.0 2024 ($12 645): ETPS $4 188 = "54% от стоимости" ✓ (≈33% of price → value base again), recycling
  324 375 ₸ (≤1.0 L) ✓, registration 500 MRP for a 2024 car (their "2027 logic"). Seltos 1.6T 2023: 2.5 €/cm³ = $4 473 ✓. Both 12.8 млн ₸.
  (7) **Rules:** KZ order on Euro-5 / ≤5 yrs for individuals in force 30.12.2026 (order number still not printed in news [VERIFY]);
  MRP 2027 already stored as upcoming. KG body-ban extension still unconfirmed [VERIFY]. Georgia: no change since 02.04.2026. Russia:
  only the scheduled +10–20% from 01.01.2027 and the draft of 10.11 → `russia.json` as is.
- **2026-12-04, all markets (youcar cards created 04.12 Seoul 03:36–03:43, rate 456.98 ₸/$ (was 454.58); code not changed;
  `costs.json` EUR and `countries/kazakhstan.json` note updated):**
  (1) **Kazakhstan budget law 2027–2029 SIGNED on 30.11.2026** (Akorda; sputnik.kz 30.11, newtimes.kz 30.11), in force 01.01.2027.
  **MRP from 01.01.2027 = 4 693 ₸** (newtimes.kz 01.12; bizmedia.kz 01.12: registration ≤3 yrs 234 650 ₸, >3 yrs 2 346 500 ₸,
  minimum 1 173 ₸). Stored in `countries/kazakhstan.json` → `_mrp_2027_signed` + `_upcoming_2027` as an UPCOMING value only: item
  amounts (MRP 4 325 ₸) stay valid until 31.12.2026. On/after 01.01.2027 replace amounts in fee (6 MRP ≈ 28 158 ₸), recycling
  (1–2 L 821 275 ₸, 2–3 L 1 173 250 ₸, >3 L 2 698 475 ₸) and registration. Law text on adilet not checked [VERIFY].
  For any car released from customs after 31.12.2026 warn the client: ≈+250–300 тыс. ₸ on a 2 L car older than 3 years.
  (2) **FX (official, 04.12.2026):** NBK 457.21 ₸/$, EUR 495.25 ₸ (→**0.9232 €/$**), KRW 34.62 ₸/100 (→≈1 321 ₩/$); CBR 82.838 ₽/$,
  89.9289 ₽/€ (→0.9211 €/$), 62.4674 ₽/1000 ₩ (→≈1 326 ₩/$), KGS ≈87.45, GEL ≈2.5905. **EUR moved +1.7% (NBK) / +1.5% (CBR) vs 0.9079
  → updated `costs.json` EUR to 0.9232 (NBK, the rate KZ customs applies).** Others within threshold, unchanged.
  Note: youcar's ETPS lines imply ≈0.89–0.895 €/$ (Kona 1.6T 2023: 2.5 €/cm³ → $4 484; GV80 2.5T 2022: 3 €/cm³ → $8 359; Carnival
  2.2D 2023: 2.7 €/cm³ → $6 493). After our update our per-cc lines are ≈3% LOWER than youcar's → their EUR rate is not the NBK
  rate [VERIFY which rate/date customs uses: rate on the day of declaration].
  (3) **Checks that match our profile:** Kona 1.6T 2023 and GV80 2.5T 2022 / Carnival 2.2D 2023 per-cc bands (2.5 / 3 / 2.7 €/cm³) ✓;
  registration 2 162 500 ₸ for 2023 and older ✓, 216 250 ₸ for Sonata 2025 ✓; recycling 756 875 ₸ (1–2 L), 1 081 250 ₸ (2–3 L, also
  for exactly 3.0 L AMG GLC 43), 2 486 875 ₸ (>3 L, G 63) ✓.
  (4) **Open questions from today's cards:** (a) **Tucson HEV 2023 registration 1 081 250 ₸ (250 MRP)** — half of the 500 MRP that
  the petrol Kona 2023 pays; our profile halves registration only for EVs [VERIFY whether hybrids get the half rate]. Its ETPS
  $4 098 is below the 2.5 €/cm³ that Kona 1.6T (same 1 598 cc) pays [VERIFY]. (b) **VW Jetta 1.5 TSI 2024** (under 3 yrs, $17 373):
  ETPS $5 856 = the 3.5 €/cm³ minimum, not 48% of the price (≈$8 339) → youcar's value base is again not the purchase price
  [VERIFY]; and they charge 500 MRP registration for a 2024 car (Sonata 2025 → 50 MRP) — consistent with their "2027 logic" of 13.11.
  (c) Renault Korea Arkana 1.6 2025 ($15 996): ETPS $10 555 (66% of price) — no formula found [VERIFY, not added to CSV].
  (5) **Two identical Kona 1.6T 2023** (100 507 km vs 13 200 km): every fee and ETPS identical, the whole 2.73 млн ₸ difference is the
  Korean price → in KZ the per-cc 3–5-yr regime makes the cleaner car only +20% at turnkey level (+47% in Korea).
  (6) **Russia:** Minpromtorg draft on recycling fee (zr.ru 25.11; 24.kg 13.11): registration within 1 month, 12-month resale ban
  counted from registration, cars imported via other EAEU states pay the duty difference; proposed start **12.05.2027** (draft).
  Not law → `russia.json` unchanged. **Kyrgyzstan / Georgia:** no new signed rules found on 04.12 (KG body-ban extension still
  unconfirmed [VERIFY]; Georgia unchanged since 02.04.2026).
- **2026-12-02, all markets (youcar cards created 02.12 Seoul 03:36–03:46, rate 452.24 ₸/$ (was 455.57); findings only, code,
  country JSON and `costs.json` not changed):**
  (1) **FX:** NBK official rate 02.12.2026 = 455.58 ₸/$ (−1.36), EUR 497.45 ₸ (→0.9158 €/$), KRW 34.33 ₸/100 (→≈1 327 ₩/$),
  RUB 5.49 ₸ (→≈83.0 ₽/$), KGS 5.21 ₸ (→≈87.4 сом/$), GEL 178.03 ₸ (→≈2.559 ₾/$)
  (https://nationalbank.kz/rss/get_rates.cfm?fdate=02.12.2026). Vs `costs.json`: KZT +0.1%, EUR +0.9%, KRW −0.6%, RUB +0.7%,
  KGS 0%, GEL −1.4% → all under 1.5%, no update. GEL is close to the threshold: re-check tomorrow.
  (2) **Kazakhstan rules:** budget law 2027–2029 still not reported as signed (search 01–02.12; Kurultai adoption 18.11 only) →
  MRP 4 693 ₸ stays a draft [VERIFY]; `_upcoming_2027` unchanged. Order № 293 (from 30.12.2026): nothing new, 28 days left.
  (3) **"Таможня (ИП)" again:** KGM Korando 1.5T 2021 ($12 938) and Hyundai Avante 1.6 2020 ($10 731) both show exactly **$1 924**;
  Kia Mohave 3.0D 2021 ($21 310) → $3 877; **Audi SQ5 3.0 2021 ($30 443) → $11 076** (≈2.9× the Mohave with the same 3.0 L).
  Same pattern as 01.12 (620d vs Grandeur): German >5-yr cars pay a much higher ИП customs line → reference value base [VERIFY with a
  broker]. Keep the rule: no ИП customs promise for a German car >5 yrs without a broker's calculation.
  (4) **ETPS for ≤3 yrs is below the formula on the purchase price:** GLE 450 d Coupe 2023 ($64 312) → $25 105, label "не менее
  7,5 €/см³" (48% of price would be ≈$30.9 k; 7.5 €/cm³ × 2 989 ≈ €22.4 k ≈ $24.5–25.3 k → youcar took the minimum). Golf GTI 2024
  ($26 258) → $8 500 with label "50%" — below both 48% of price ($12.6 k) and 5.5 €/cm³ (≈$12 k) [VERIFY, may be an error on the
  card]. Morning 1.0 2025 ($9 666) → $2 845 = 2.5 €/cm³ minimum, while 54% of price would be ≈$5.2 k. Our calculator (ETS on the
  purchase price) will be higher on these lines; explain the customs-value base to the client, do not change the code.
  (5) **Checks that match our profile:** BMW 320i 2022 — 3–5 yrs 2.7 €/cm³ = $6 085 ✓; Sportage 1.6T 2022 — 2.5 €/cm³ = $4 521 ✓;
  registration 216 250 ₸ for a 2025 car (Morning) and 2 162 500 ₸ for 2024 and older (Golf 2024, GLE 2023) ✓; recycling
  324 375 ₸ up to 1.0 L, 756 875 ₸ 1.0–2.0 L, 1 081 250 ₸ 2–3 L ✓; freight $2 600 per car in a pair, $2 800 for Mohave/GLE ✓.
  (6) **Korea, MOTIR November 2026 (published 01.12):** car exports ≈$6.23 bn (−2.8% y/y); **used-car exports −49.5%** (ministry:
  import restrictions in main markets + high base); new cars up; reported by region: CIS ≈−61%, Middle East ≈−34% [VERIFY: figures
  from a garbled Nate/Josei Ilbo copy, check the MOTIR press release]. Expect cheaper used-car prices on Korean auctions for
  export-heavy models; do not change `korea_side_krw`.
  (7) **Kyrgyzstan / Georgia / Russia:** no new signed rules on 02.12. KG body ban (№ 357) expired 22.11.2026; extension still only
  the 20.10 draft (economist.kg) [VERIFY cbd.minjust.gov.kg]. Georgia: no changes since excise of 02.04.2026. Russia: recycling
  +10–20% from 01.01.2027 per decree № 1255 schedule, the ≤160 hp personal-use rate stays → keep `russia.json` as is.
- **2026-11-04, Kyrgyzstan sanity check:** an exporter's published itemized example (SH GLOBAL, 10.04.2026) — Tucson 2.0 2022,
  FOB $15 500 → ≈$25 430 landed in Bishkek (ETS €2.7/cm³ ≈ $5 830). Our calculator: $26 608 (+4.6%); the ETS line matches, the gap is
  freight ($3 000 vs $2 300) and our $800 service fee. The Kyrgyzstan profile is in the right range.
