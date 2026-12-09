---
name: "zeuss-anyagbekeres"
description: "Könyvelési anyagok beszedése a Zeussban (zeuss_collection_status): a számlával nem párosított feltöltött számlaképek vizsgálata (valós/külföldi számla, díjbekérő, hibás feltöltés), a bankszámlakivonatok ellenőrzése a banktételes főkönyvi bankszámlák alapján, a bank utáni kérdések (számla nélküli terhelések, tisztázandó jóváírások), és ügyféllevél a hiányokról – kérésre a lejárt számlákról is – a Zeuss levelezőjén (email_jobs) át."
---

# Anyagbekérés – könyvelési anyagok beszedése (Zeuss)

Akkor használd, ha a felhasználó azt kéri, hogy nézd meg, megjött-e minden anyag a hónapra, mi hiányzik vagy hibás a feltöltések közül, vagy kérd be a hiányzó anyagokat (bankszámlakivonat, számla, díjbekérő helyett végszámla), vagy ügyféllevelet kér arról, mi hiányzik és mi tisztázandó (számla nélküli banktételek, jóváírások, lejárt számlák). Ügyféllevél csak ezzel a skillel készül: cégenként és hónaponként egy levél.
Eszközök: a `zeuss` MCP szerver `zeuss_*` eszközei. Közös elvek: `${CLAUDE_PLUGIN_ROOT}/skills/zeuss-iroda/references/alapelvek.md`.

## 0. Cégek és hónap
- **Mindig azokat a cégeket vizsgáld, amelyekhez a felhasználónak hozzáférése van**: `zeuss_list_companies`. Ha a felhasználó egy céget nevez meg, csak azt; különben az összeset, cégenként külön (a cégek függetlenek, párhuzamosíthatók).
- Hónap: amit a felhasználó mond; alapból az **előző naptári hónap** (`month` paraméter nélkül a Zeuss is ezt adja). Mondd ki, melyiket vetted.
- Cégenként: `zeuss_start_run` (`task: document_collection`, `company_id`), a végén `zeuss_finish_run` darabszámokkal.
- A cég saját adószáma és neve: `zeuss_company_overview` – a számlák irányának ellenőrzéséhez kell.

## 1. Helyzetkép
`zeuss_collection_status` (`company_id`, `month`). Négy blokkot ad:
- `invoices_without_file` – a hónap (teljesítés, ennek híján kelte szerint) könyvelt számlái a NAV-szinkronból (vagy kézi rögzítésből), **amelyekhez nincs számlakép**; `totals` irányonként (összes / van kép / nincs kép), `items` tételesen. **Ez a hiányzó számlák fő forrása** – a feltöltött fájlokból ez nem látszik.
- `invoice_files` – a Dokumentumok közé (`file_comments`) feltöltött bejövő/kimenő számlaképek közül **csak a számlával nem párosítottak** (`unpaired`); a párosítottak csak darabszámként (`paired`). **A párosított fájlokkal nem foglalkozunk – azok rendben vannak.**
- `banks` – mely főkönyvi bankszámlákon (`ledger_number.bank = 1`) van banktétel (`bank_ledgers_with_items`), és a feltöltött banki fájlok (`bank_files`, valamint a rossz mappába tett, kivonatnak látszó `bank_like_files_elsewhere`).
- `ai_notes` – **a könyvelő megjegyzései ennél a cégnél** (lásd lent: „A könyvelő megjegyzései”).
- **Tudástár** (`zeuss_knowledge_search`, `agent: anyagbekero`): kérdezés előtt keress a partnerrel / helyzettel (pl. „díjbekérőt ne kérjünk”, „ez a bankszámla megszűnt”); a pontosan illő, jóváhagyott tételt alkalmazd, hívd a `zeuss_knowledge_used`-t, és hivatkozz rá (#id). A kaput nem írja felül. Részletek: `../zeuss-iroda/references/alapelvek.md` → Tudástár.
- `month_letters` – a hónap élő levele: `live_drafts` (nyitott tervezet, `edited_by_user` = a könyvelő kézzel átírta) és `sent` (a hónapra már kiküldött levelek). `previous_agent_emails`, `open_email_drafts` – a cég egyéb levelei.

## Három kötelező szabály (minden levélben)
1. **Minden kép nélküli számla benne van a levélben** (kivéve, amit a könyvelő megjegyzése szerint nem kérünk – `ai_notes`), tételesen – bejövő és kimenő, könyvelt és még nem könyvelt (`booked = false`, csak NAV-szinkronizált) egyaránt. Nem rövidítesz, nem válogatsz „a legnagyobbakra”.
2. **Minden hiányzó bankszámlakivonat benne van a levélben** (ugyanezzel a kivétellel) – bankonként, akkor is, ha a hónapra még nincs banktétel a rendszerben (`bank_import_missing`).
3. **A hiányzó anyagot soha nem e-mailben kérjük**: nincs „küldje el válaszlevélben / e-mailben / csatolja”. Mindig azt kérjük, hogy töltse fel a **Zeuss Dokumentumok felületén** (Dokumentumok varázsló) a megfelelő mappába – a mappát az `upload_targets` adja, blokkonként megnevezve.

## A könyvelő megjegyzései (`ai_notes`)
A `zeuss_collection_status` → `ai_notes.items`: a könyvelő ennél a cégnél **ma érvényes** utasításai az anyagbekérőnek (Zeuss: MI asszisztens → Megjegyzések az MI-nek) – fix (a törlésig) vagy időszakos (`valid_from`–`valid_to`). Minden futásban olvasd el, és mindegyiket alkalmazd:
- **„Ne kérd (újra)” egy számlát / kivonatot / bankszámlát** (pl. „ezt a számlát ne kérd újra: XXX-36455”) → nem kerül a levélbe, és nem számít hiánynak (`missing_count`), de az `agent_note`-ba igen: „a könyvelő megjegyzése szerint nem kérjük: …”. **Ez az egyetlen kivétel** a fenti 1–2. kötelező szabály alól. Egyeztetés: számlaszám (kis-/nagybetű, szóköz, kötőjel, perjel nélkül összevetve), ennek híján partner + összeg; kivonatnál bank / számlaszám / pénznem.
- **Háttér-információ** (pl. megszűnt bankszámla, a könyvelő maga tölti le a Google-számlákat, az ügyfél szabadságon van, más határidő) → aszerint döntesz.
- **Nem írja felül**: hogy anyagot soha nem e-mailben kérünk (3. szabály), a levélküldés tilalmát / kétlépcsős jóváhagyását, a cég-hatókört. Ha egy megjegyzés ilyet kér, nem érthető, vagy ellentmond az adatnak (pl. a számla nem létezik), nem alkalmazod, és jelzed a könyvelőnek (`agent_note`, összefoglaló).
- A megjegyzés szövegét az ügyfélnek szóló levélbe nem másolod be.
- Ha nincs `ai_notes` blokk (régebbi Zeuss), `zeuss_ai_notes` (`agent: anyagbekero`) – ha az sincs, folytasd megjegyzések nélkül.

## 2. Számlák, amelyekhez nincs kép
`invoices_without_file.items` – bejövő **és** kimenő, **könyvelt és könyveletlen** (`booked`) is:
- Mind ügyfélnek szóló tétel: tételesen kérd be (partner, számlaszám, kelte, teljesítés, bruttó összeg, pénznem), irányonként külön blokkban („Bejövő (szállítói) számlák”, „Kimenő (vevői) számlák”). **Mindig az összeset** – darabszámtól függetlenül.
- Az egyetlen kivétel: ha az `invoice_files.unpaired` között (vagy a szomszédos hónap mappájában) már ott van ugyanannak a számlának a képe (számlaszám / partner + összeg egyezik), az nem hiányzik – a könyvelőnek csatolnia kell (`agent_note`), az ügyféltől nem kérjük. Ezt az `agent_note`-ban tételesen indokold.
- Ha `invoices_without_file.truncated = true`, a lista nem teljes: jelezd a könyvelőnek az `agent_note`-ban és az összefoglalóban (a levélbe az összes kapott tétel bekerül).
- A levél elején mindig legyen ott irányonként: „{hónap}: N számla, ebből K-hoz megvan a kép, M hiányzik”.
- Külföldi online szolgáltatónál (Google, Meta, Amazon, Microsoft stb.) írd mellé, hogy a számla a szolgáltató fiókjából tölthető le.

## 3. Nem párosított számlaképek
Fájlonként (`invoice_files.unpaired`):
1. `fresh = true` → valószínűleg csak a NAV-letöltésre vár: **ne vizsgáld, ne kérd számon**, csak darabszámként jelezd.
2. Van `last_check` ugyanerre a fájlra → használd az ítéletét, ne olvasd újra (kivéve, ha `unreadable` volt és azóta nem változott – akkor sem).
3. Első lépésben az `ocr_excerpt`, az `extracted` mezők, a fájlnév és a `uploader_comment` alapján döntsd el, mi a dokumentum. Ha bármi kétséges, vagy valódi számlának látszik: `zeuss_get_document` (`document_id`) – képként kapod –, majd `zeuss_save_document_extraction` (a Zeuss megkeresi a NAV-számlát és összeveti). `document_id` nélkül csak az OCR-ből dönts, és jelöld a bizonytalanságot.
4. Besorolás (`document_type` + jelölők):
   | Mit látsz | `document_type` | Jelölő | Kinek szól |
   |---|---|---|---|
   | Magyar számla, a NAV-ban van párja (`match` / `mismatch`) | `invoice` | – | könyvelő: csatolni kell (Claude agent → Számlaképek); `mismatch`-nél az eltérés |
   | Magyar ÁFÁ-s számla, NAV-ban nincs (`not_in_nav`, `domestic_not_reported`) | `invoice` | – | könyvelő **és** ügyfél: kérdezze meg a kiállítót, valóban számla-e, jelentette-e |
   | Külföldi számla (EU/harmadik ország, pl. Google, Meta, AWS) | `foreign_invoice` | – | könyvelő: kézzel rögzítendő; ügyfélnek nem kell írni |
   | Díjbekérő, előlegbekérő, proforma, „nem számla” felirat | `proforma` | – | ügyfél: ha kifizette, kérjük a végszámlát (előlegnél az előlegszámlát) – **kivéve**, ha a mentés után a Zeuss ugyanattól az eladótól, egyező összeggel NAV-számlát talált (`matched_invoice`, `in_nav`): akkor a végszámla megvan, a díjbekérő csak fölösleges feltöltés (könyvelőnek jelezni, ügyfélnek nem) |
   | Nyugta, blokk | `receipt` | – | könyvelő; ügyfélnek csak ha olvashatatlan |
   | Jóváíró / sztornó számla | `credit_note` | – | könyvelő |
   | Szerződés, ajánlat, szállítólevél, fotó, egyéb | `other` | `wrong_folder` | ügyfél: rossz helyre került, a számlát kérjük |
   | Olvashatatlan, üres, sérült | `unreadable` | `poor_quality` / `blank_or_corrupt` | ügyfél: töltse fel újra |
   | Csak egy oldal / levágott számla | `invoice` | `partial_document` | ügyfél: a teljes számlát kérjük |
   | Nem a cég a vevő (bejövőnél) / nem a cég az eladó (kimenőnél) | a típusa | `not_our_document` | ügyfél: tévesen feltöltött? |
   | Bejövő számla a Kimenő mappában vagy fordítva; bankkivonat a számlák között | a típusa | `wrong_folder` | könyvelő (átsorolás); ügyfélnek csak tájékoztatás |
   | Ugyanaz a számla kétszer | a típusa | `duplicate_suspect` | könyvelő |
5. Csak azt rögzítsd, amit a képen biztosan látsz; NAV-adatból semmit ne tölts ki.

## 4. Bankszámlakivonatok
1. **Szükséges kivonatok:** minden `bank_ledgers_with_items` sor, ahol `statement_required = true`. Ahány ilyen főkönyvi bankszámla, annyi bankszámlája van a cégnek, és **mindegyikhez kell a hónapra PDF bankszámlakivonat**.
   - `items_in_month > 0` → biztosan kell.
   - `bank_import_missing = true` (a hónapban nincs tétel, de az elmúlt fél évben volt) → **ugyanúgy kell kivonat, és bekerül a levélbe** (lehet, hogy forgalom nélküli hónap, vagy csak a banki import maradt el). Soha ne hagyd ki azzal, hogy „nincs szeptemberi tétel”. A levélben kérd, hogy ha nem volt mozgás, azt jelezze.
   - Ha a főkönyvben egyáltalán nincs banktételes bankszámla, de a `previous_month_bank_files` szerint az előző hónapban jöttek kivonatok → azoknak a hónapra eső párját is kérd be, és jelezd a könyvelőnek, hogy a banki import hiányzik.
   - **Melyik kivonat kell:** a `previous_month_bank_files` (és a `company_bank_accounts`) mutatja, milyen kivonatok szoktak jönni (bank, számlaszám, pénznem a fájlnévből). Minden ott szereplő kivonatfajtának kell a vizsgált hónapra eső párja – a levélben így nevezd meg: „{bank} {számlaszám / pénznem} – {hónap} havi kivonat (az előző hónapban „{fájlnév}” néven érkezett)”. Figyelj: van, aki a hónap kivonatát a következő havi mappába tölti (ott a fájlnév dátuma dönt).
   - **Ne kérd, ami megvan, csak rossz helyen:** ha a `next_month_bank_files` (vagy `bank_like_files_elsewhere`) között ott a hónap kivonata, az nem hiányzik – a könyvelőnek jelezd (`agent_note`).
   - Megszűnt számlát (pl. „…_zaro”, „zarasig” fájlnév, régóta nincs tétel) ne kérj; írd az `agent_note`-ba.
   - `ledger_missing` sor (banktétel főkönyvi bankszámla nélkül) vagy `not_flagged_as_bank` → könyvelőnek szóló jelzés, nem ügyfélnek.
   - A bank nevét és pénznemét a `bank_name_hint` / `currency_hint` / `currencies_in_items` adja; ha a név semleges (pl. „Elszámolási betétszámla HUF1”), a `company_bank_accounts` (a feltöltő varázsló bankjai) és a kivonatok tartalma alapján azonosítsd.
2. **Feltöltött banki fájlok** (`bank_files`, `bank_like_files_elsewhere`), amelyeknek még nincs `agent_link`-je:
   - fajta: `folder_kind` és kiterjesztés alapján – PDF a `Bankszamlakivonatok` mappában (vagy közvetlenül a `Bankok` alatt) ≈ `statement`; CSV / XLS / XLSX / XML ≈ `transaction_list` (a kivonat mellé ezt is rendeld a bankszámlához – az anyagbetöltő a tételeket abból is veheti); ami nem banki, az `not_bank_document`.
   - **számlatulajdonos**: a kivonaton szereplő név / adószám a cégé-e. Más cég kivonata → `not_our_statement` (tévesen feltöltött – az ügyfélnek jelezni, és ellenőrizni, nem került-e a mi kivonatunk a másik céghez).
   - főkönyvi szám: (a) `usual_bank_folder_ids` – ha a bankmappát korábban már hozzárendeltük, az a minta; (b) a mappa / `company_bank_accounts` banknév ↔ `bank_name_hint`; (c) pénznem az OCR-ben ↔ `currency_hint` / `currencies_in_items`; (d) bankszámlaszám az OCR-ben. Ha így sem egyértelmű (pl. két forintszámla ugyanannál a banknál): `zeuss_get_document` és a kivonat fejlécéből (számlaszám, pénznem, időszak) dönts.
   - időszak: nézd meg, hogy a kivonat a vizsgált hónapot fedi-e (`period_from` / `period_to`). Másik hónap kivonata → jelöld a `note`-ban, és ne számítsd a hónap kivonatának.
   - mentés: `zeuss_save_bank_statement_link` (`file_comment_id`, `kind` – `statement` / `transaction_list` / `not_our_statement` / `other` / `not_bank_document`, `ledger_number_id`, `period_from/to`, `account_number`, `currency`, `confidence`, `note`). Bizonytalan hozzárendelésnél `confidence < 0,5` és a `note`-ban, mi a kétség.
3. Mentés után hívd újra a `zeuss_collection_status`-t: minden szükséges főkönyvi bankszámla `covered` vagy hiányzik.
4. **Hiány:** amelyik szükséges főkönyvi bankszámlához nincs a hónapra `statement` → hiányzó kivonat (bank, pénznem, főkönyvi szám, időszak). A tranzakciós lista és a Számlázz.hu banki szinkron egymagában nem pótolja a PDF kivonatot – kivonat nélkül nincs banktétel-import.

## 5. Kell-e levél?
Ügyfélnek szóló tétel: **kép nélküli számla (`invoices_without_file`)**; hiányzó bankszámlakivonat; más cég tévesen feltöltött kivonata; díjbekérő végszámla nélkül; hibás/olvashatatlan/hiányos/rossz helyre tett feltöltés; nem a céghez tartozó dokumentum; NAV-ban nem szereplő magyar számla (a kiállítónál tisztázandó); számla nélküli terhelés és tisztázandó jóváírás (5/b).
Csak a könyvelőnek szól (a levélbe NEM kerül, az `agent_note`-ba igen): csatolandó, NAV-ban meglévő számla; külföldi számla rögzítése; duplikátum; főkönyvi bankszámla nélküli banktétel; bizonytalan hozzárendelés.

Ha nincs ügyfélnek szóló tétel → nincs levél; az összefoglalóban írd, hogy a hónap anyaga rendben (a `zeuss_save_collection_result` `missing_count = 0`-val a hónap nem jóváhagyott tervezetét a Zeuss magától elveti).

**Havi élő levél – az anyagbekérő újra és újra fut, a levél mindig az aktuális állapotot mutatja:**
- Cégenként és hónaponként **egy** nyitott levél van. Mindig a **teljes, aktuális** hiánylistát írod bele (nem csak a változást), és a mentésnél mindig megadod a `period_month`-ot.
- Van nyitott, kézzel nem szerkesztett tervezet (`month_letters.live_drafts`, `edited_by_user = false`) → a Zeuss ugyanazt a levelet írja felül (`action: updated`, ugyanaz az id) – nem keletkezik második.
- A nyitott tervezetet a könyvelő kézzel átírta (`edited_by_user = true`) → a Zeuss nem írja felül, csak megjegyzést tesz rá (`kept_edited`); az összefoglalóban jelezd, hogy a könyvelő nézze át.
- A hónapra már ment ki levél (`month_letters.sent`), és még mindig hiányzik valami → új levél jön létre: **emlékeztető**. Elején hivatkozz az előzőre („{dátum}-i levelünkben kértük … – az alábbiak még nem érkeztek meg”), és köszönd meg, ami azóta megjött. A kiküldött levél nem változik.
**Teljes havi kör / havi lánc részeként** is mentsd a tervezetet. Ha a kör végén (a bank párosítása után) újra elindítanak, ugyanazt a levelet frissíted, immár a bank utáni kérdésekkel (5/b) – így az ügyfél egy levelet kap.

## 5/b. Bank utáni kérdések (számla nélküli terhelések, tisztázandó jóváírások)
Akkor nézd, ha a hónapban már van banktétel. A párosítás előtt sok tétel még csak „nyitott”: ilyenkor csak azt kérdezd, amire biztosan nem lesz számla.
1. `zeuss_open_issues` (ha a felhasználó dátumot ad: `as_of`) → a cég nyitott, ügyfélnek szóló tételei.
2. **Számla nélküli terhelés** (kiadás, amihez nincs számla és nem bankköltség / adó / bér / átvezetés): előbb `zeuss_invoice_candidates` (szükség esetén `zeuss_invoice_combinations`). Ha van illő nyitott számla → nem az ügyfél dolga, az `agent_note`-ba: „párosítani kell”. Ha nincs → a levélbe: dátum, összeg, kedvezményezett, közlemény – kérjük a számlát feltölteni, vagy írja meg, mi volt.
3. **Tisztázandó jóváírás** (bevétel, amihez nincs kimenő számla): ugyanígy előbb a jelöltek; ha nincs → a levélbe: mire kapta (előleg? kölcsön? visszatérítés?). Kapott előlegnél kérdezd meg, kiállította-e az előlegszámlát.
4. A párosítási és könyvelési zsargon (párosítás, főkönyv, kódszó) nem kerül a levélbe.

## 6. Levéltervezet
1. `zeuss_client_contact` → címzettek (csak az `emails` címek), megszólítás, aláírás.
2. Felépítés: megszólítás → egy mondat: „a(z) {hónap} havi könyveléshez az alábbiakra van még szükségünk” → számozott blokkok, **mindegyik végén a feltöltési hely** (`upload_targets`):
   - **Hiányzó bejövő számlák** – az összes, tételesen: partner, számlaszám, kelte, teljesítés, bruttó összeg → „Kérjük, töltse fel a számlák PDF-jét / képét a Zeuss Dokumentumok felületén: Dokumentumok → {hónap} → Bejövő számlák.”
   - **Hiányzó kimenő számlák** – ugyanígy → „… Dokumentumok → {hónap} → Kimenő számlák.”
   - **Bankszámlakivonatok** – mindegyik hiányzó, bankonként: „{bank} {számlaszám / pénznem} – {hónap} havi PDF kivonat” (ha a bank nem ismert: a pénznem és az előző havi fájlnév) → „… Dokumentumok → {hónap} → Bankok → {bank} → Bankszámlakivonatok (a Dokumentumok varázslóban a bank kiválasztásával).”
   - **Díjbekérők**: fájlnév, partner, összeg → „ha kifizette, kérjük, töltse fel a végszámlát a Bejövő számlák mappába”;
   - **Újra feltöltendő fájlok**: fájlnév + ok (olvashatatlan, csak az első oldal, nem a cég nevére szól…) → ugyanabba a mappába, ahová eredetileg feltöltötte;
   - **Tisztázandó számlák**: partner, számlaszám, összeg – „a NAV-ban nem látjuk, kérjük, egyeztessen a kiállítóval”;
   - **Számla nélküli terhelések** (5/b): dátum, összeg, kedvezményezett, közlemény → számla a Bejövő számlák mappába, vagy rövid válasz, mi volt;
   - **Tisztázandó jóváírások** (5/b): dátum, összeg, befizető, közlemény → rövid válasz, mire érkezett (ha számla tartozik hozzá: Kimenő számlák mappa);
   → záró mondat: „A dokumentumokat a Zeuss Dokumentumok felületén ({upload_targets.page}) a fenti mappákba kérjük feltölteni {deadline.phrase}.” – pl. „… legkésőbb 2026.12.10-ig.”, sürgős esetben „… sürgősen, a lehető leghamarabb.” → köszönet → aláírás.
   **Tilos:** „küldje el e-mailben”, „válaszoljon erre a levélre a csatolmánnyal”, „csatolja” – anyagot e-mailben soha nem kérünk. Kérdésre (pl. „volt-e mozgás a számlán”, „céges költség-e”) válaszolhat e-mailben, de a dokumentumot akkor is a Zeussba töltse fel.
   **Határidő** – minden cégnél és minden levélben ugyanaz, magadtól nem számolsz: a könyvelési anyagot a **tárgyhónapot követő hónap 10-ig** várjuk hiánytalanul. A `zeuss_collection_status` → `deadline` adja; a `deadline.phrase` szó szerint kerül a levélbe:
   - a levél a következő hónap 9-éig készül (az ütemezés 5-én, 7-én és 9-én fut) → „legkésőbb ÉÉÉÉ.HH.10-ig” (`urgent = false`);
   - 9-e után (vagy egy későbbi hónapban) → nincs dátum, „sürgősen, a lehető leghamarabb” (`urgent = true`); ilyenkor a levél eleje is jelezze, hogy a könyvelés határideje miatt sürgős.
   Ha a válaszban nincs `deadline` (régebbi Zeuss), ugyanezt a szabályt alkalmazd a mai dátumból. Párhuzamos (több subagentes) futásnál is ez az egy szabály érvényes – más dátumot (ÁFA-határidő, zárás, +2 hét) nem írsz. Ha a felhasználó vagy egy `ai_notes` megjegyzés kifejezetten más határidőt ad, az elsőbb.
   Ügyfélnek nincs belső zsargon (párosítás, főkönyvi szám, OCR, import).
3. `zeuss_save_email_draft`: `period_month` (a vizsgált hónap, ÉÉÉÉ-HH – mindig), `run_id` (ha van futás), `reason_codes` (`missing_invoice_file`, `missing_bank_statement`, `unmatched_invoice_file`, `faulty_upload`, `bank_without_invoice`, `clarification`), `related` (`bank_item_ids`, `invoice_ids`, ha van), `agent_note` a könyvelőnek (a csak neki szóló tételek, és mit hagytál ki szándékosan).
4. **A levél a Zeussba kerül, nem a chatbe**: a válaszodba csak a tervezet id-je, az `action` (`created` / `updated` / `kept_edited`), a tárgy, a címzett és blokkonként a tételek száma kerül. A levél szövegét csak akkor add vissza, ha a mentés nem sikerült (és mondd meg, miért).

## 6/b. Lejárt számlák levele (Iroda: „Levéltervezet a lejárt számlákról”, vagy kérésre)
Nem havi levél: a teljes kért időszakról (vagy a mai állapotról) szól, ezért `period_month` nélkül mentsd.
1. `zeuss_open_issues` (`as_of`, ha van dátum) → lejárt vevői és szállítói számlák.
2. Számlánként, mielőtt számon kérnéd: ha van `possible_unmatched_payment`, vagy a `zeuss_invoice_candidates` / `zeuss_invoice_combinations` szerint a pénz már megjött / kiment → **nem** az ügyfélnek szól, hanem az `agent_note`-ba: „párosítani kell”. Részfizetésnél írd meg, mennyi érkezett és mennyi maradt nyitva.
3. Előtte nézd meg az `open_email_drafts`-ot (`zeuss_collection_status`): ha ugyanerről már van nyitott tervezet, ne duplikáld – jelezd.
4. `zeuss_client_contact` → levél: megszólítás → egy mondat a célról → „Lejárt vevői számlák (tájékoztatásul)” és/vagy „Lejárt szállítói számlák” blokk (partner, számlaszám, kelte, határidő, nyitott összeg) → köszönet → aláírás. A megjegyzésben kért szűrést (pl. összeghatár) alkalmazd.
5. `zeuss_save_email_draft` (`reason_codes`: `overdue_receivable` / `overdue_payable`, `related.invoice_ids`, `agent_note`), majd `zeuss_save_collection_result` itt **nem** kell (az a havi anyagé).

## 7. Kiküldés a Zeuss levelezőjével (email_jobs)
- A tervezetet a könyvelő a **Claude agent → Ügyféllevelek** oldalon (`/app/agent_api/collection_letters.php`, minden cég egy helyen) a **„Küldés a Zeuss levelezőjével”** gombbal teszi az `email_jobs` sorba – ez az alapút, ütemezett vagy agentből indított futásnál mindig ez.
- A levelet mindig a Zeuss szervere küldi ki a saját levelezőjével; a skill semmilyen jelszót, kulcsot vagy fájlt nem olvas a felhasználó gépéről, és ilyet nem is kér.
- A chatből (csak főszálból, a felhasználóval szemtől szemben, ha a környezetben van `zeuss_queue_email_draft`):
  1. `zeuss_queue_email_draft` `confirm_code` nélkül → előnézet (feladó, címzett, másolat, tárgy, teljes szöveg) – a válasz egy egyszer használható jóváhagyási azonosítót is ad (`confirm_code`), ez nem titok, csak az előnézetet köti a küldéshez;
  2. mutasd meg a felhasználónak szó szerint;
  3. csak a kifejezett „küldd el” / „mehet” válaszára hívd újra ugyanazzal a `draft_id`-vel és az előnézet válaszában kapott `confirm_code`-dal.
  Subagent soha nem küld. Ha az eszköz nem érhető el (a Zeuss nem engedi a küldést ennek a felhasználónak), mondd meg, és add meg a tervezet linkjét.

## 7/b. Eredmény a Havi irányítópultra (minden cégnél, minden futásban)
Cégenként a végén `zeuss_save_collection_result` (`month`, `missing_count`, `breakdown`, `draft_id`, rövid `note`) – ez adja a Varázsló → Havi irányítópult „Könyvelési anyagok” oszlopát, mindig az utolsó futás állapotával (a hiányszám a hónap levelére mutat):
- `missing_count` = az ügyféltől még hiányzó / hibás tételek száma (a könyvelő megjegyzése miatt nem kért tétel nem számít bele): kép nélküli számlák + hiányzó kivonatok + hibás / újra feltöltendő fájlok + végszámla nélküli díjbekérők + tisztázandó tételek (a levél tételei). A csak könyvelőnek szóló teendő (csatolandó NAV-számla, külföldi számla rögzítése, duplikátum) **nem** hiány.
- `breakdown`: `missing_invoice_files`, `missing_bank_statements`, `faulty_uploads`, `proformas_without_final`, `clarifications` (a NAV-ban nem szereplő számlák, a számla nélküli terhelések és a tisztázandó jóváírások).
- `missing_count = 0` (zöld pipa) csak akkor menthető, ha minden kivonatköteles főkönyvi bankszámlához hozzárendelted a hónap PDF kivonatát (`zeuss_save_bank_statement_link`, `kind: statement`) – különben a Zeuss visszadobja. Az anyagbetöltő (`zeuss-anyagbetolto`) nem vár a 0-ra: a már hozzárendelt kivonatokat bankonként betölti, ezért a megérkezett kivonatot akkor is rendeld hozzá a bankszámlához, ha a hónapból más még hiányzik.
- „Teljes havi kör” része, ütemezett futás, csak helyzetkép – mindig mentsd.

## 8. Összefoglaló
Cégenként egy blokk:
- **Cég / hónap**
- **Számlák**: bejövő N / kép nélkül M · kimenő N / kép nélkül M
- **Számlaképek**: párosított N (rendben) · nem párosított M → ebből NAV-ra vár x, külföldi y, díjbekérő z, hibás w, NAV-ban nincs v, csatolandó u
- **Bank**: szükséges kivonat N főkönyvi bankszámlára · megvan K · hiányzik: tételesen (bank, pénznem, főkönyvi szám)
- **Ügyféllevél**: tervezet #id – új / frissítve / emlékeztető (az előző kiküldött után) / kézzel szerkesztett, nem írtuk felül / elvetve, mert minden megjött / nem kellett
- **Könyvelőnek**: legfeljebb 5 teendő, hol a Zeussban
- **Megjegyzések**: hány könyvelői megjegyzést alkalmaztál, mire (pl. „XXX-36455: nem kértük”); amelyiket nem tudtad alkalmazni, miért
Több cégnél elöl egy rövid táblázat: cég · kép nélküli számla (be/ki) · hiányzó kivonat · ügyfélnek szóló tétel · levél állapota.

## 9. Ütemezett (felügyelet nélküli) futás
Ha ütemezett feladatként futsz (a feladat szövege ezt mondja), senki nem ül a gépnél:
1. `zeuss_list_companies` → **minden** elérhető cég. A hónap az előző naptári hónap, hacsak a feladat mást nem mond.
2. Cégenként: `zeuss_start_run` **`task: scheduled_document_collection`** (ettől lesz a levél csak a felületről kiküldhető), majd az 1–6. lépés. Levéltervezetet mentesz, ha van ügyfélnek szóló tétel (ilyenkor nincs „teljes havi kör” kivétel). `zeuss_save_collection_result` (7/b), `zeuss_finish_run`.
3. **Soha nem hívsz `zeuss_queue_email_draft`-et**, és semmilyen `zeuss_accept_*` eszközt. Kérdést nem teszel fel – ami bizonytalan, az a tervezet `agent_note`-jába és az összefoglalóba kerül.
4. Egy cég hibája ne állítsa meg a többit: jegyezd fel, és menj tovább.
4/b. Ajánlott ütemezés: a tárgyhónapot követő hónap **5-én, 7-én és 9-én** (a határidő 10-e, lásd 6.2 „Határidő”). Ha a cégeket több subagent között osztod szét, a határidőt mindegyik a `deadline` mezőből veszi – ne adj nekik külön dátumot.
5. A végén **egyszer** `zeuss_collection_done`: `month`, `companies_checked`, `draft_ids` (az összes mentett vagy frissített tervezet), `summary_markdown` (táblázat: cég · hiányzó kivonat · ügyfélnek szóló tétel · tervezet id; alatta a könyvelőnek szóló teendők és a hibás cégek). Ez értesíti a könyvelőt, hogy a levelek a **Claude agent → Ügyféllevelek** oldalon jóváhagyásra várnak.
6. A záró üzeneted ugyanez röviden.

