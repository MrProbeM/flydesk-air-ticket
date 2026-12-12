# GoZayaan / ShareTrip-er moto air ticket website — MVP Plan
Yeasin Ahammed-er jonno | 9 December 2026

## Shuru te ekta kotha
Website ta ashol product na. Asol product holo ticket bechar license, inventory, ar payment — website sudhu dokan ta. Tai plan ta oi order ei sajano: age business er rasta, tarpor website.

## Kon rasta diye shuru korba — 3 ta option

### Option A: Duffel API diye MVP (recommended)
- Nijer IATA lage na. Duffel er IATA diye ticket kata jay.
- Khoroch: proti confirmed order e **$3 + order value er 1%** (Managed Content), proti paid ancillary (bag, seat) te **$2**, ar 1,500 search er upor proti search e **$0.005**. Currency conversion hole 2% extra.
- Test mode free, card lage na — age test kore tarpor live.
- Khoroch er example: 100 ta order, ghor ticket BDT 40,000 (~$330) hole Duffel khoroch motamuti **$6.30/order, mane ~BDT 770**. Er upor payment gateway er charge asbe.
- Limitation: nijer IATA thakle jeta paita, ekhane Duffel er upor nirbhor korte hobe, ar fare majhe majhe airline er direct fare er cheye ektu beshi hote pare.

### Option B: Consolidator er under e sub-agent
- Bangladesh er kono IATA agent er theke ticket niye bechba. Eita shobcheye shohoj ar kom khoroch er shuru — beshirbhag choto OTA evabei shuru kore.
- Khoroch: consolidator er commission/margin er upor depend kore, kono fixed API fee nai.
- Limitation: inventory ar price consolidator er hate, nijer control kom.

### Option C: Nijer IATA
- **GoLite:** apply CHF 250 (~BDT 35,000), bochor e CHF 200–500, shuru te kono bank guarantee lage na. Ticket katar age IATA EasyPay wallet e taka bhore rakhte hoy.
- **GoStandard:** apply CHF 1,500, ar Bangladesh e bank guarantee lagbe **BDT 30 lakh**.
- Eita pore korar jinish. Shuru te Option A ba B diye demand test kore, tarpor IATA te jaoa tai buddhimaner kaj.

**Amar mot:** Duffel diye MVP banao, ar pashe ekta consolidator er sathe kotha bole rakho backup hishebe. Demand proman hole GoLite er jonno apply korba.

## License ar company — age eita lagbe
1. Company registration (RJSC), trade license, TIN, VAT/BIN
2. Ministry of Civil Aviation and Tourism theke travel agency license — IATA er age eita lage
3. ATAB membership
4. **Sotorko kotha:** sorkar er ekta draft ordinance ache jeta online travel agency er jonno **Tk 1 crore bank guarantee** chaitese. Eita ekhono final hoy nai, ATAB er birodhita ache, kintu boro invest korar age eita check kore nio.

## MVP te ki ki thakbe

### Phase 0 — Validation (1–2 week, taka khoroch chara)
- Kon route e bechba thik koro: Dhaka–Dubai, Dhaka–Kuala Lumpur, Dhaka–Jeddah/Riyadh, Dhaka–Bangkok, Dhaka–Singapore — ei route gula te Bangladeshi traveller ar probashi demand beshi.
- 10 jon ke jiggesh koro: ora ticket kothay kene, keno, ar koto service fee dite raji.
- Duffel er test mode e 5 ta test booking kore dekho, fare ar flow kemon.

### Phase 1 — Booking site (4–6 week)
- Search: Dhaka–Dubai, date, passenger, cabin
- Fare list: dam, somoy, stop, airline, filter (sokaler flight, direct, kom dam)
- Passenger details form (passport onujayi naam — vul naam e ticket cancel hoy)
- Hold / PNR toiri, tarpor payment
- Payment: SSLCommerz ba ShurjoPay (card, bKash, Nagad ek sathe)
- E-ticket email + WhatsApp e pathano
- Amar booking: PNR diye booking dekha, cancel/refund request
- Admin dashboard: order list, payment status, refund
- Support: WhatsApp button, phone number, refund policy page

### Phase 2 — Trust ar repeat (tarpor 2–3 week)
- Bangla + English — Bangla te search ar help thakle onek user er jonno shohoj hobe
- Price alert: pochonder route er dam komle janano
- Promo code / service fee discount prothom 100 customer er jonno
- Google review ar Facebook page — ticket business e bisshash tai shob

### Phase 3 — Boro howa (demand proman hole)
- Hotel + holiday package (Duffel Stays)
- Umrah/Hajj package — alada license ar partner lage, age theke plan koro
- GoLite IATA er jonno apply
- Corporate client: company gulor ticket ar invoice

## Taka-poyshar hisab (andaz)

| Jinish | Andaz khoroch |
|---|---|
| Company + trade license + TIN/VAT | Koyek lakh taka (lawyer/accountant er upor depend kore) |
| Travel agency license + ATAB | Alada fee, age khoj nite hobe |
| Website + booking engine (MVP) | Scope er upor depend kore — Phase 1 er kaj tai boro khoroch |
| Duffel prepaid balance (float) | Proti ticket er dam age dite hoy — 10 ta ticket er jonno ~BDT 4 lakh float lagte pare |
| Payment gateway | Setup kom, proti transaction e ~2–2.5% |
| Duffel fee | Proti order ~BDT 770 (BDT 40,000 ticket er example) |

**Margin er hisab:** proti ticket e service fee BDT 500–1,500 rakhle, Duffel + gateway khoroch bad diye motamuti BDT 300–800 thake. Tai volume chara lav hobe na — dine 5 ta ticket hole mashe ~BDT 45,000–1,20,000 gross margin er moto, khoroch bad diye aro kom. Eita mathay rekhe shuru koro.

## Kajer order — 8–10 week er timeline
1. **Week 1:** Route ar customer thik koro, license er khoj nao
2. **Week 2:** Company/license er kagoj shuru, Duffel test account kholo
3. **Week 3–6:** Website banao — search, booking, payment, e-ticket
4. **Week 7:** Test booking, refund test, support flow test
5. **Week 8:** Choto kore launch — porichito 20–30 jon ke diye ashol ticket katao
6. **Week 9–10:** Ja shikhla, thik koro, tarpor Facebook/Google e prochar

## Risk gula, age theke jana thakle bhalo
- Refund/cancel: airline er niyom jotil, customer ke age theke policy ta porishkar kore bolo
- Naam er vul: passport er naam er sathe na mille ticket batil — form e boro kore sotorko koro
- Taka age dite hoy: Duffel e ticket katar age wallet e taka thakte hobe, cash flow plan koro
- Dam er tulona: GoZayaan/ShareTrip er sathe dam miliye dekhte hobe, naile customer asbe na
- Draft ordinance (Tk 1 crore guarantee) — final hole plan bodlate hote pare

## Tomar kach theke 3 ta decision lagbe
1. **Budget:** shuru te koto taka rakhte parba — license + website + float miliye?
2. **Customer:** prothome kake bechba — porichito/probashi, naki shobai?
3. **Ke banabe:** ami prototype ta baniye dei, naki developer hire korba?

## Sources (9 Dec 2026 check)
- Duffel pricing: $3/order + 1% Managed Content + $2/ancillary, excess search $0.005 — duffel.com/pricing
- IATA GoLite: CHF 250 apply, CHF 200–500/year, no guarantee to start; GoStandard CHF 1,500 + BDT 30 lakh guarantee in Bangladesh — IATA Resolution 812, 2026 guides
