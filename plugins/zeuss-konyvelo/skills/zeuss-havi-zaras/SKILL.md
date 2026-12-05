---
name: "zeuss-havi-zaras"
description: "Havi zárás átnézése a Zeuss Varázsló lépései szerint és zárási jegyzőkönyv (zeuss_closing_*). A reggeli irodai összefoglaló a zeuss-fokonyvelo skillben van."
---

# Havi zárás (Zeuss)

**Futás (kötelező, ettől látszik a munka a Zeuss Irodában):** az elején `zeuss_start_run` (`task: month_closing`, `agent: zeuss-zaras-elokeszito`, `company_id`), nagyobb lépésenként `zeuss_run_progress`, a végén `zeuss_finish_run` darabszámokkal és 1–3 mondatos `result`-tal – hibánál is (`status: failed`).

## Havi zárás egy cégre
Használd, ha a felhasználó egy cég adott havi zárásának átnézését vagy zárási jegyzőkönyvet kér.
1. `zeuss_closing_status` (year, month) – a Varázsló lépései az adatokból: `ok` / `todo` / `warning` / `manual` / `not_examined`, tényszámokkal, a NAV-ellenőr kapcsolódó találataival, a könyvelő pipáival.
2. A `todo` és `warning` lépéseknek nézz utána a meglévő eszközökkel: `zeuss_work_queue`, `zeuss_list_bank_items`, `zeuss_open_issues`, `zeuss_list_match_suggestions`, `zeuss_booking_queue`, `zeuss_list_documents`.
3. `zeuss_closing_save`:
   - `steps`: lépésenként státusz és rövid, konkrét megjegyzés (mi hiányzik, hány tétel, mi a teendő). A `manual` lépéseknél írd le, mit kell kézzel ellenőrizni.
   - `summary`: zárási jegyzőkönyv a könyvelőnek (kész / hiányzik / teendő, sorrendben).
   - `accountant_note_draft` és `client_report_draft`: tervezetek; az ügyfélnek szóló közérthető, belső adat nélkül.
4. A lépéseket NEM pipálod ki – ezt a könyvelő teszi a Varázslóban. Ha anyag kell az ügyféltől, ajánld fel a zeuss-anyagbekeres skillt (ügyféllevél).
