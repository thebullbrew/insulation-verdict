# The Insulation Verdict

![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/insulation-verdict/

## What it does
Is attic insulation worth it? This judge prices the heat literally leaking through your ceiling — area × heating degree days × 24 ÷ R-value — converts it to real fuel at each fuel's heat content and efficiency, and prices three roads in NPV over your hold: attic-only to R-49, air-sealing plus attic, and a full envelope job. It gives payback per road, a break-even fuel price solved by search, and a −40% to +60% fuel-price sensitivity sweep.

The seal can say INSULATE NOW, SEAL & INSULATE, GO FULL ENVELOPE, or CLOSE CALL — and SKIP IT / COMFORT TAX when the math says you would be buying comfort, not savings, especially above R-38.

## The method
Ceiling physics first, whole-house percentages second, and no comfort or resale credit unless you type it in. Air sealing is priced on the whole heating bill because most drafts are not in the attic floor; the full envelope is likewise priced on its whole-bill saving. Fuel savings are escalated at your fuel-rise rate and discounted over your hold. No road gets free heat, and no road gets a free pass.

## Who it's for
Owners of older houses — the grandmother-house profile especially — landlords heating drafty rentals, and anyone holding an insulation quote in January wondering if it pays before spring.

## Run it
Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Works offline as a PWA. Everything is client-side; saved cases stay in your browser's local storage.

Design: Variation 2 — Oxblood Study (dark old-money: oxblood, gold, ivory serif, double gold rules).
