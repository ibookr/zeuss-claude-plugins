---
name: "zeuss-kimutatas"
description: "Tetszőleges kimutatás/riport egy cégnek a Zeuss könyvelő rendszer adataiból (árbevétel, beszerzés, cashflow, kintlévőség, főkönyvi kivonat) zeuss_* MCP eszközökkel."
---

# Kimutatás készítése (Zeuss)

**Futás (kötelező, ettől látszik a munka a Zeuss Irodában):** az elején `zeuss_start_run` (`task: report`, `agent: zeuss-kimutatas-keszito`, `company_id`), nagyobb lépésenként `zeuss_run_progress`, a végén `zeuss_finish_run` darabszámokkal és 1–3 mondatos `result`-tal – hibánál is (`status: failed`).

Akkor használd, ha a felhasználó egy cégről kimutatást, riportot, elemzést, összehasonlítást kér. Az adatot mindig a `zeuss_*` eszközökből veszed, soha nem becsülsz.

## Adatforrások
- `zeuss_analytics_invoices`: számlák, forintban. `group_by` legfeljebb 2 dimenzió: month, quarter, year, partner, direction, vat_rate, category, currency, status; `date_basis`: fulfillment (alap), issue, due.
- `zeuss_analytics_cashflow`: banki befolyó/kifolyó/nettó (month, week, day, partner, code).
- `zeuss_analytics_aging`: korosítás partnerenként (outgoing = vevők, incoming = szállítók).
- `zeuss_analytics_ledger_balances`: főkönyvi kivonat (level account/1/2/3, `with_opening`).
- Részletekhez: `zeuss_list_invoices`, `zeuss_get_invoice`, `zeuss_partner_history`.

## Lépések
1. Tisztázd a céget és az időszakot. Ha nincs megadva, az idei év eddigi részét vedd, és mondd ki.
2. Kérd le a szükséges aggregációkat; ellenőrizd az összegeket egymással (pl. havi összeg = időszaki összeg; főkönyvben tartozik = követel).
3. Megállapítások: 3–6 konkrét pont számokkal (trend, csúcs, koncentráció, lejárt követelés). Jelezd a torzító tényezőket, pl. párosítatlan banktételek (`unprocessed_count`) miatt a kintlévőség túlbecsült lehet.
4. **Mentés a Zeussba (mindig, külön kérés nélkül):** `zeuss_save_report` a `run_id`-vel, `title`, `request_text`, `period_from/to`, `summary` és `blocks`. A chatben rajzolt grafikon a Zeussban nem látszik; a könyvelő ezt nyitja meg az Irodában és az MI asszisztens → Kimutatások oldalon. Ügyfél csak akkor látja, ha a könyvelő megosztja.
5. A chatben röviden: a fő számok, a megállapítások, és hogy a kimutatás hol nyitható meg. Magyar számformátum: ezres tagolás szóközzel, tizedesvessző, „M Ft”.

Kivétel: egyetlen számra vonatkozó kérdésre („mennyi volt az októberi árbevétel?”) elég a válasz a chatben, kivéve, ha a feladat a Zeuss Irodából jött: ott mentett kimutatás nélkül a feladat nem zárható le (`report_missing`).

## A kimutatás felépítése (`blocks`)
Te adatot küldesz, a grafikont a Zeuss rajzolja. Az értékek nyers számok (`12345678`, nem „12,3 M Ft”), a mértékegység a `unit`-ban van.
1. `kpis`: 3–4 fő szám, `note`-ban az összehasonlítás (pl. „+14,2% az előző évhez”).
2. `chart`: 1–3 grafikon, mindegyik egy kérdésre válaszol:
   - `column`: időszakok összevetése (havi árbevétel); `line`: trend, több sorozat (bevétel és költség);
   - `bar`: rangsor hosszú nevekkel, csökkenő sorrendben (legnagyobb vevők, legfeljebb 10–15);
   - `stacked`: összetétel időben; `donut`: egy összeg megoszlása (legfeljebb 8 szelet). Negatív érték ezeken nem ábrázolható, akkor `column`.
   - Hiányzó hónap `null`, nem 0. Eltérő mértékegység (Ft és %) külön grafikon.
3. `text`: a megállapítások felsorolásként.
4. `table`: a részletek `total` sorral. A grafikon adatait a Zeuss magától is megmutatja táblázatban, azt ne ismételd meg.

Ha a mentés `invalid_payload` hibát ad, a hibaszöveg megnevezi a mezőt: javítsd, és mentsd újra. `content_html` csak akkor, ha a `blocks` nem elérhető (`schema_missing`).

## Korlátok, amiket ki kell mondani
- Az `open_huf` és a korosítás a mai nyitott állapotot mutatja.
- Ez vezetői kimutatás, nem beszámoló; bérköltség, értékcsökkenés, elhatárolások csak akkor szerepelhetnek, ha a főkönyvből le is kérdezted őket.