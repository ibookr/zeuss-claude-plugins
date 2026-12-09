---
name: "zeuss-kontirozas"
description: "Kontírozási javaslat bejövő számlákhoz és tanuló banki szabályok a Zeussban, zeuss_* MCP eszközökkel; csak javaslat, véglegesítés kétlépcsősen."
---

# Kontírozás és tanuló szabályok (Zeuss)

**Futás (kötelező, ettől látszik a munka a Zeuss Irodában):** az elején `zeuss_start_run` (`task: invoice_booking`, `agent: zeuss-kontirozo`, `company_id`), nagyobb lépésenként `zeuss_run_progress`, a végén `zeuss_finish_run` darabszámokkal és 1–3 mondatos `result`-tal – hibánál is (`status: failed`).

Használd, ha a felhasználó könyveletlen bejövő számlák kontírozását kéri, vagy azt, hogy milyen könyvelési szabályokat érdemes felvenni egy cégnél.

## Kontírozás
1. `zeuss_list_companies` → a cég id-je; `zeuss_ai_notes` (`agent: konyvelo`) → a könyvelő megjegyzései ennél a cégnél (pl. „az MVM számlák az 5121-re mennek”). Ezeket a javaslatban alkalmazd, és az indoklásban hivatkozz rájuk („a könyvelő megjegyzése szerint”); a javaslat ettől is csak javaslat, véglegesítést nem írnak felül. Ha az eszköz nincs, folytasd nélküle.
   Tudástár: bizonytalan tételnél előbb `zeuss_knowledge_search` (`agent: kontirozo`, partnernév / adószám); a pontosan illő, jóváhagyott tételt alkalmazd, `zeuss_knowledge_used`, és hivatkozz rá (#id) az indoklásban. Lásd: `../zeuss-iroda/references/alapelvek.md` → Tudástár.
2. `zeuss_booking_queue` – a könyveletlen bejövő tételek: a partner korábbi kontírozásai (`partner_history`), hasonló megnevezések, a meglévő statisztikai predikció.
3. `zeuss_ledger_accounts` – a főkönyvi szám id-jét innen vedd (ne a kódot add meg). Csak 1-es, 2-es, 5-ös vagy 8-as számlaosztály.
4. Tételenként dönts:
   - Ha a partnert eddig mindig ugyanarra könyvelték és a tétel jellege ugyanaz → az a szám, magas konfidencia.
   - Új partner, vegyes tétel, nagy értékű tartós eszköz (tárgyi eszköz lehet), külföldi szolgáltató (fordított adózás / uniós beszerzés) → jelölők (`needs_human`, `fixed_asset`, `reverse_charge`, `eu_acquisition`, `new_partner`), alacsonyabb konfidencia.
   - ÁFA: `deductible`, `non_deductible` (pl. reprezentáció, személygépkocsi), vagy `partial` + `reclaim_percentage`.
   - Mindig az EREDETI, még nem bontott tételre javasolj: a részleges ÁFA-bontást az elfogadás maga végzi (lásd lent). Már bontott tételre a `partial` javaslat blokkolt.
   - Egy szolgáltatás minden sora ugyanazt a levonási arányt kapja, a díjsorok és a hozzájuk tartozó kedvezménysorok is (a kedvezmény negatív, sztornójelölt tétel). Példa – telefonszámla (Telekom, Yettel, One): a 27%-os telefonszolgáltatás sorai (havidíj, MultiSIM, hívás, SMS és minden kedvezményük) `partial` 70% (Áfa tv. 124–125. §); az 5%-os mobilinternet-adat sorai és kedvezményeik `deductible`; a mobilparkolás és parkolási szolgáltatási díj a cég gyakorlata szerint (tudástár / korábbi könyvelés). A Zeuss saját predikciója itt sorról sorra keverheti a 70 / 100 / 0%-ot – ne vedd át ellenőrzés nélkül.
5. `zeuss_save_booking_suggestions` – magyar indoklással (miért ez a szám, mire támaszkodtál). Ez nem könyvel: a „Nem könyvelt tételek” oldalon lila előválasztásként jelenik meg.
6. Összefoglaló a felhasználónak: tételenként szám, ÁFA, konfidencia, és külön a bizonytalanok.

## Könyvelés a chatből (csak kifejezett kérésre)
1. `zeuss_accept_booking_suggestions` confirm_code NÉLKÜL → előnézet. Mutasd meg tételesen (számla, tétel, nettó, főkönyvi szám, ÁFA), és a blokkolt tételeket okkal.
   - Részleges / nem levonható ÁFÁ-nál (`partial`, `non_deductible`) az elfogadás könyvelés előtt a rendes részleges ÁFA-bontást futtatja (mint a split_items.php gombja): a levonható % új tételként az eredeti ÁFA-kulccsal és -kóddal, a maradék 0% ÁFA-val, ÁFA-kód nélkül; mindkét tétel a javasolt főkönyvi számra könyvelődik. Az előnézetben ezt a `vat_split` mező jelzi, az eredményben `vat_split.status` (`split` / `zero`) és `deductible_item_id` (az új tétel). Külön bontani (`zeuss_auto_booking_split`) nem kell.
   - Könyvelés után ellenőrizd a számlát (`zeuss_get_invoice`): a tételek előjeles bruttó összege egyezzen a fejléccel, és ÁFA-kódonként nézd meg a levonható alapot és ÁFÁ-t.
2. Csak ha a felhasználó EZUTÁN kifejezetten azt mondja, hogy könyveld le: ugyanazokkal a paraméterekkel + a kapott `confirm_code`.
3. Soha ne könyvelj saját kezdeményezésből, és ne ugyanabban a lépésben, amelyben a javaslatot készítetted.

## Tanuló szabályok
1. `zeuss_rule_candidates` – ismétlődő közvetlen banki könyvelések (szöveg → főkönyvi szám, előfordulás, hónapok, következetesség).
2. Szűrd a zajt: általános szövegek (pl. „UTALÁS MAGÁNSZEMÉLY”), változó főkönyvi szám, kevés hónap → ne javasold.
3. `match_text`: rövid, jellemző, stabil szövegrész (dátum és sorszám nélkül), pl. „OTP KÁRTYADÍJ”.
4. `zeuss_save_rule_suggestions` magyar magyarázattal. A Zeuss visszateszteli; nézd meg az `would_conflict` értéket, és ha nem 0, írd meg.
5. Bekapcsolni csak a könyvelő tudja: Claude agent → Szabályjavaslatok.

## Mérés (lokális demó)
`docker compose -f docker-compose.local.yml exec app php agent_api/tools/evaluate_agents.php booking` (illetve `rules`).