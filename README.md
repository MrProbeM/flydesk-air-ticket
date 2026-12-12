# FlyDesk: Air Ticket Booking MVP

A working prototype of an online travel agency (OTA) for Bangladesh, in the spirit of GoZayaan and ShareTrip: search flights, compare fares, book, pay, and receive an e-ticket with a PNR.

**Live prototype:** open `index.html` in a browser. Fares are clearly labelled demo data; no real booking or payment takes place.

## What the prototype does

- **Flight search** by route, date, and passengers
- **Fare list** with airline, timing, and price comparison
- **Booking flow** with passenger details
- **Demo checkout** with bKash, Nagad, and card payment options, the payment methods Bangladeshi travellers actually use
- **E-ticket** issued with a PNR at the end of the flow

## The business plan behind it

`docs/mvp-plan.md` is the full MVP plan: how to start an air-ticket business in Bangladesh without owning IATA accreditation on day one.

- **Start with an API consolidator** (for example Duffel: $3 per confirmed order plus 1% for Managed Content) so tickets can be sold before holding own accreditation
- **Licensing path**: travel-agency licence and ATAB membership first; IATA GoLite later (CHF 250 application, no bank guarantee to start), GoStandard when volume justifies the BDT 30 lakh bank guarantee
- **Regulatory watch**: a draft ordinance proposing a Tk 1 crore bank guarantee for online travel agencies is not final, and is a key risk to track before major investment
- **Timeline**: 8-10 week MVP, margin assumptions, and the first decisions needed (budget, first customer segment, build route)

## Tech stack

- Single-file HTML/CSS/JavaScript prototype, no build step
- Demo data embedded; payment screens are simulations

## Status

Prototype complete and demoable end to end. Real inventory, payments, and licensing are the next milestones.

---

Built by **Yeasin Ahammed**, Product Manager, Dhaka.
[yeasinahammed.com](https://yeasinahammed.com) · [LinkedIn](https://www.linkedin.com/in/yeasin-ahammed)
