# zeuss-konyvelo

Claude könyvelő-asszisztens a **Zeuss** könyvelő rendszerhez. Szakterületenként egy-egy agent dolgozik a `zeuss` MCP szerver `zeuss_*` eszközeivel. **Mindig csak javaslatot és tervezetet mentenek**, a véglegesítés a könyvelőé a Zeuss felületén.

## Telepítés
```
/plugin install zeuss-konyvelo --marketplace ibookr/zeuss-claude-plugins
```
Régebbi Claude Code-on: `/plugin marketplace add ibookr/zeuss-claude-plugins`, majd `/plugin install zeuss-konyvelo@zeuss`. A Zeuss-kapcsolatot a plugin hozza magával, első használatkor a Zeuss-fiókoddal kell belépni (lásd lent: MCP kapcsolat).

## Összetevők

| Típus | Név | Feladat |
|---|---|---|
| Skill (irányító) | `zeuss-iroda` | Kiválasztja és sorba fűzi az agenteket; teljes havi kör, több cég |
| Skill | `zeuss-feladatsor` | A Zeuss Iroda oldalán (MI asszisztens → Iroda) kiadott feladatok felvétele, elvégeztetése és lezárása; ütemezve is futtatható |
| Skill | `zeuss-fokonyvelo` | A Főkönyvelő (az Iroda vezető kollégája, főszálban fut): a havi lánc (anyagbekérő → betöltő → könyvelő → bankkönyvelő) összefoglalója és tudástár-javaslatai; a kollégák nyitott kérdéseinek megválaszolása az iroda tudástárából, ha az irodában be van kapcsolva; reggeli irodai összefoglaló |
| Skill | `zeuss-kabala` | Az Iroda kabalája (főszálban fut, csak olvas): reggeli hangulatjelentés, a nyitott tételek „kiszimatolása” és a lejárt kintlévőségek az összes cégről; a Zeussba nem ír |
| Skill | `zeuss-bankparositas` | Bank–számla párosítás, számla nélküli tételek könyvelési javaslata |
| Skill | `zeuss-kontirozas` | Bejövő számlák kontírozása, tanuló banki szabályok |
| Skill | `zeuss-szamlakep` | Számlaképek kiolvasása, NAV-egyeztetés, csalásgyanú |
| Skill | `zeuss-nav-ellenor` | 34 pontos NAV-szemű átvilágítás és értékelés |
| Skill | `zeuss-havi-zaras` | Havi zárás jegyzőkönyv |
| Skill | `zeuss-anyagbekeres` | Havi anyagok beszedése: nem párosított számlaképek besorolása, bankszámlakivonatok a főkönyvi bankszámlák szerint; ügyféllevél a hiányokról, a számla nélküli banktételekről és (kérésre) a lejárt számlákról, kiküldés a Zeuss levelezőjével |
| Skill | `zeuss-anyagbetoltes` | Hiánytalan havi anyag betöltése: kivonatok a főkönyvi bankszámlákra, külföldi számlák rögzítése, bankegyeztetés (kivonat nyitó / záró ↔ főkönyv) |
| Skill | `zeuss-nyitas` | Nyitás: nyitott vevő–szállító számlák + nyitó napló, majd tárgyi eszközök importja a Nyitas mappából a feltöltött fájl szerint (Zeuss sablon, Kulcs-Soft és más programok fájljai átalakítás nélkül), csak ha főkönyvi számonként egyeznek; a könyvelő döntéseit az MI chatben kéri |
| Skill | `zeuss-kimutatas` | Kimutatások, riportok |
| Skill | `zeuss-konyveles` | Önálló könyvelés: részleges ÁFA bontás (split_items) és nem könyvelt tételek (unbooked_items) – predikció, majd végrehajtás a Forrás = Saját, ≥ 60%-os tételeken |
| Skill | `zeuss-bank-konyveles` | Önálló bank: bank_matching (kódszó + számlajavaslat) → megbízható párosítás (general_bank_pairing) → banki főkönyvi számonként ellenőrzött, javított könyvelés (unbooked_bank) |
| Agent | `zeuss-bankparosito` | → zeuss-bankparositas |
| Agent | `zeuss-kontirozo` | → zeuss-kontirozas |
| Agent | `zeuss-szamlakep-olvaso` | → zeuss-szamlakep |
| Agent | `zeuss-nav-ellenor` | → zeuss-nav-ellenor |
| Agent | `zeuss-zaras-elokeszito` | → zeuss-havi-zaras |
| Agent | `zeuss-anyagbekero` | → zeuss-anyagbekeres |
| Agent | `zeuss-anyagbetolto` | → zeuss-anyagbetoltes |
| Agent | `zeuss-nyito` | → zeuss-nyitas |
| Agent | `zeuss-kimutatas-keszito` | → zeuss-kimutatas |
| Agent | `zeuss-konyvelo` | → zeuss-konyveles |
| Agent | `zeuss-bankparosito-konyvelo` | → zeuss-bank-konyveles |

## Teljes havi kör („csináld meg a szeptembert”)
1. anyagok + számlaképek → 1/b. anyagbetöltés (bankonként, ami megjött)
2. bankpárosítás ∥ 3. kontírozás – párhuzamosan
4. NAV-ellenőrzés
5. zárás-előkészítés (az előzőek összefoglalójára építve)
6. ügyféllevél: az anyagbekérő újra lefut, és frissíti a hónap levelét, ha maradt kérnivaló

## Biztonsági elvek
- Nincs könyvelés, levélküldés, lépés-kipipálás, szabály-bekapcsolás vagy számlamódosítás agentből.
- Egyetlen kivétel az anyagbetöltő (`zeuss_load_bank_statement`, `zeuss_create_foreign_invoice`): jóváhagyás nélkül tölt be, bankonként azt, ami már megjött (az anyagbekérő által a bankszámlához rendelt kivonat), duplikálás nélkül, és csak ha a Zeuss beépített ellenőrzése hibátlan (kivonat nyitó + tételek = záró, főkönyvi nyitó / záró = kivonat, számlaadatok = számlakép). Külön „anyagbetöltés” (`load`) jogosultság kell hozzá, amelyet a Zeuss felületén (MI kapcsolat) a könyvelőiroda ad meg.
- Ugyanígy a nyitás agent (`zeuss_opening_import`, `zeuss_opening_assets_import`, `zeuss_opening_upload_file`): jóváhagyás nélkül importál, de csak ha a vevő–szállító nyitott tételek (bruttó − rendezett, a számla nélküli tételekkel – pl. túlfizetés – együtt) főkönyvi számonként (31x / 454x) egyeznek a nyitó naplóval és minden ellenőrzés sikeres; előbb a vevő–szállító számlák, majd a nyitó napló, végül a tárgyi eszközök a nyilvántartásba, ha a bruttó érték és a halmozott écs főkönyvi számonként egyezik a nyitó naplóval; újrafuttatva nem duplikál. A feltöltött fájl az irányadó: a NAV-ból letöltött számla nem írja felül az árfolyamot, az összeget, az előjelet; a fordulónap utáni teljesítésű számlákról és a fájl ↔ NAV ellentmondásról a könyvelő dönt (MI chat). A betöltött nyitást az agent nem tudja visszavonni – azt a könyvelő teszi meg a Zeussban (Nyitás → Nyitás visszavonása). Külön „nyitás” (`open`) jogosultság kell hozzá, amelyet a Zeuss felületén (MI kapcsolat) a könyvelőiroda ad meg.
- Ugyanígy a könyvelő és a bankpárosító-könyvelő agent (`zeuss_auto_booking_split` / `_book`, `zeuss_bank_auto_pair` / `_book`): jóváhagyás nélkül bont, könyvel és párosít, de csak a megbízható tételeken – számlatételnél a predikció Forrása **Saját** és a megbízhatóság **≥ 60%**, párosításnál a general_bank_pairing.php **Párosítható / Biztos** sora (a Zeuss párosítás előtt újraellenőrzi), banki könyvelésnél banki főkönyvi számonként az agent által tételesen ellenőrzött tétel (javított ellenoldalnál indoklással; minden ilyen könyvelés naplózva a számla nélküli könyvelési javaslatok közé). A végrehajtás a felület meglévő kódjával megy (partial_vat_split.php, book_data.php, general_bank_pairing_worker.php, process_bank_items.php). Külön „önálló könyvelés” (`auto`) jogosultság kell hozzá, amelyet a Zeuss felületén (MI kapcsolat) a könyvelőiroda ad meg.
- Az állapot a Zeuss Varázsló → **Havi irányítópult** oldalán cégenként látszik (Könyvelési anyagok, Anyagok betöltése).
- `zeuss_accept_*` és `zeuss_queue_email_draft` (ügyféllevél → `email_jobs`) csak a főszálból, kétlépcsősen (előnézet → kifejezett „könyveld le” / „küldd el” → confirm_code).
- A levéltervezetet a könyvelő a felületről is kiküldheti: **Claude agent → Ügyféllevelek** (`agent_api/collection_letters.php`, minden cég egy helyen) → „Küldés a Zeuss levelezőjével”. Cégenként és hónaponként egy havi élő levél van, ezt az anyagbekérő minden futáskor frissíti.
- Minden szám a Zeussból jön; amit nem lát biztosan, azt az agent kihagyja.

## MCP kapcsolat
A plugin egyetlen MCP szervert deklarál ([`.mcp.json`](.mcp.json)): a Zeuss saját, távoli szerverét, a `zeuss`-t (`https://zeuss.hu/app/agent_api/mcp`). Külön telepíteni vagy beállítani nem kell semmit, és a plugin nem kér és nem tárol jelszót vagy tokent.

- **Belépés:** első használatkor a Claude megnyitja a Zeuss belépő oldalát a böngészőben (OAuth). Ott a saját Zeuss-fiókoddal lépsz be, és jóváhagyod a kapcsolatot.
- **Jogosultság:** a kapcsolat csak azokat a cégeket látja, amelyeket a Zeuss-fiókod, és csak azt írhatja, amit a könyvelőiroda a Zeussban (MI kapcsolat) engedélyezett. Ha egy jog hiányzik, az eszköz nem látszik, és az agent a javaslatot szövegben adja vissza.
- **Visszavonás:** a Zeussban az MI kapcsolat oldalon bármikor.

### A szerver eszközei (89)

| Jogosultság | Eszközök |
|---|---|
| olvasás (`read`) | `zeuss_list_companies`, `zeuss_task_queue`, `zeuss_company_overview`, `zeuss_work_queue`, `zeuss_list_bank_items`, `zeuss_get_bank_item`, `zeuss_invoice_candidates`, `zeuss_invoice_combinations`, `zeuss_posting_context`, `zeuss_list_posting_suggestions`, `zeuss_list_match_suggestions`, `zeuss_list_invoices`, `zeuss_get_invoice`, `zeuss_list_partners`, `zeuss_partner_history`, `zeuss_ledger_accounts`, `zeuss_client_contact`, `zeuss_open_issues`, `zeuss_list_email_drafts`, `zeuss_ai_notes`, `zeuss_knowledge_search`, `zeuss_chat_list`, `zeuss_office_chat`, `zeuss_collection_status`, `zeuss_analytics_invoices`, `zeuss_analytics_cashflow`, `zeuss_analytics_aging`, `zeuss_analytics_ledger_balances`, `zeuss_list_reports`, `zeuss_closing_status`, `zeuss_office_overview`, `zeuss_booking_queue`, `zeuss_list_booking_suggestions`, `zeuss_rule_candidates`, `zeuss_list_rule_suggestions`, `zeuss_list_documents`, `zeuss_get_document`, `zeuss_processing_queue`, `zeuss_processing_status`, `zeuss_bank_file_preview`, `zeuss_bank_reconciliation`, `zeuss_list_foreign_invoices`, `zeuss_opening_status`, `zeuss_opening_file_preview`, `zeuss_auto_booking_status`, `zeuss_bank_auto_pairing`, `zeuss_bank_auto_unbooked`, `zeuss_audit_checks`, `zeuss_audit_runs`, `zeuss_audit_get_run` |
| javaslat és tervezet mentése, ellenőrzés futtatása (`suggest`) | `zeuss_start_run`, `zeuss_run_progress`, `zeuss_finish_run`, `zeuss_task_claim`, `zeuss_task_finish`, `zeuss_save_match_suggestion`, `zeuss_save_posting_suggestion`, `zeuss_save_email_draft`, `zeuss_chat_post`, `zeuss_chat_reply`, `zeuss_knowledge_used`, `zeuss_knowledge_propose`, `zeuss_knowledge_answer`, `zeuss_collection_done`, `zeuss_save_bank_statement_link`, `zeuss_save_report`, `zeuss_closing_save`, `zeuss_save_office_brief`, `zeuss_save_booking_suggestions`, `zeuss_save_rule_suggestions`, `zeuss_save_document_extraction`, `zeuss_save_collection_result`, `zeuss_bank_statement_check`, `zeuss_processing_finish`, `zeuss_opening_check`, `zeuss_opening_assets_check`, `zeuss_auto_booking_predict`, `zeuss_bank_auto_match`, `zeuss_audit_run`, `zeuss_audit_assess` |
| számla nélküli banktétel könyvelése (`post`) | `zeuss_accept_posting_suggestions` |
| párosítás véglegesítése (`pair`) | `zeuss_accept_match_suggestions` |
| ügyféllevél kiküldése (`send`) | `zeuss_queue_email_draft` |
| kontírozás véglegesítése, számlatétel módosítása (`book`) | `zeuss_accept_booking_suggestions`, `zeuss_update_invoice_items` |
| anyagbetöltés (`load`) | `zeuss_load_bank_statement`, `zeuss_create_foreign_invoice` |
| nyitás (`open`) | `zeuss_opening_upload_file`, `zeuss_opening_import`, `zeuss_opening_assets_import` |
| önálló könyvelés (`auto`) | `zeuss_auto_booking_split`, `zeuss_auto_booking_book`, `zeuss_bank_auto_pair`, `zeuss_bank_auto_book` |

## Data handling (English)

**What the plugin is.** Markdown skills and subagents only. It contains no scripts, hooks or binaries. It declares one remote MCP server, `zeuss` (`https://zeuss.hu/app/agent_api/mcp`), operated by IBOOKR, the maker of Zeuss; its tools are listed above.

**Which service it talks to.** All data access goes through the `zeuss` MCP server declared in `.mcp.json` (tools `zeuss_*`). The user signs in with their own Zeuss account on Zeuss's sign-in page (OAuth); Claude manages that connection, and the plugin never reads, stores or passes any credential. It contains no code that touches files, environment variables or keychains on the user's machine. What the agents may write is limited by the permissions the accounting office grants to that connection in Zeuss. Zeuss is a Hungarian accounting-office system operated by IBOOKR; the server only exposes the companies that user's Zeuss account can see.

**What it reads** (from Zeuss, via `zeuss_*` tools): client companies, bank statement items, invoices and invoice images, ledger accounts, partners, open tasks and reports. This includes personal data of the accounting firm's clients and their business partners: names, e-mail addresses, postal addresses, tax numbers, bank transaction details.

**What it writes** (back into the same Zeuss account): matching, posting and booking *suggestions*, document extraction results, audit and month-end closing notes, reports, office briefs and client e-mail *drafts*. With the separate `load` permission, the material-loading agent also writes bank statement items and foreign (non-NAV) supplier invoices with their partners – bank by bank, only for statements the collection step has assigned, and only after Zeuss's built-in checks pass (statement balances equal the ledger balances, invoice data equal the invoice image). With the separate `open` permission, the opening agent imports a company's opening data from files in that company's Zeuss document folder: open customer/supplier invoices (with NAV lookup, partners and their opening bookings) and the opening journal entries, creating missing partners or ledger sub-accounts when needed; it may also upload a converted copy of a source file to the same folder. It writes only after Zeuss's built-in checks pass, above all that, per ledger account, the open invoice totals equal the opening journal balances; otherwise nothing is written. Re-running it does not duplicate data. With the separate `auto` permission, the booking agent and the bank pairing-and-booking agent run Zeuss's own prediction pages and then split partially deductible VAT, book invoice items, pair bank items with invoices and book invoice-less bank items – only where Zeuss's built-in reliability rule passes (the prediction comes from the company's own history with at least 60% confidence; the pairing row is "ready / certain"; bank postings are checked item by item by the agent, per bank ledger account), using Zeuss's existing booking code. Suggestions are not final: an accountant reviews them in the Zeuss UI. The `zeuss_accept_*` tools (final booking/matching) and `zeuss_queue_email_draft` (hands a client e-mail to Zeuss's own mailer) are only used after an explicit two-step confirmation from the user in the main conversation, never by a subagent.

**Where data goes.** Only to Claude (for processing the conversation) and to the user's Zeuss account. No third-party services. Client e-mails, when the user approves sending, are delivered by the Zeuss mail system, not by the plugin.

**Retention.** The plugin itself stores nothing. Data written to Zeuss is kept in the user's Zeuss account as part of the accounting records, subject to the Zeuss privacy policy and statutory record-keeping periods (8 years for accounting documents in Hungary).

**Privacy policy:** https://zeuss.hu/adatkezelesi-es-adatvedelmi-szabalyzat/
**Contact:** IBOOKR, via https://zeuss.hu
