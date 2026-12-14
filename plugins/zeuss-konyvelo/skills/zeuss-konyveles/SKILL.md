---
name: "zeuss-konyveles"
description: "Önálló könyvelés a Zeussban a predikciós oldalak szerint, jóváhagyás nélkül: 1. részleges ÁFA bontás (predikt/split_items.php) – predikció, majd bontás a Forrás = Saját, legalább 60%-os megbízhatóságú tételeken; 2. nem könyvelt tételek (predikt/unbooked_items.php) – predikció, majd könyvelés a Saját ≥ 60%-os, hiánytalan tételeken. A cégnél bekapcsolt különleges számlákat (előleg, végszámla, fordított adózás: EU / harmadik ország / belföldi, eltérő időszak) a Zeuss a cég beállításai szerint könyveli; egy konkrét számla számlaszám alapján is könyvelhető. A kapu a Zeuss beépített megbízhatósági szabálya; ami nem megy át, az a könyvelőé."
---

# Könyvelés – részleges ÁFA bontás és nem könyvelt tételek (Zeuss)

Akkor használd, ha a felhasználó azt kéri, hogy egy vagy több cégnél könyveld le a hónap számláit („könyveld le a szeptembert”, „csináld meg a bontást és a könyvelést”). Két lépés, ebben a sorrendben – pontosan úgy, ahogy a könyvelő a felületen dolgozik:
1. **Részleges ÁFA bontás** – `predikt/split_items.php`: predikció, majd a bontás a megbízható tételeken.
2. **Nem könyvelt tételek** – `predikt/unbooked_items.php`: predikció, majd a könyvelés a megbízható tételeken.

Eszközök: a `zeuss` MCP szerver `zeuss_*` eszközei. Közös elvek: a szomszédos `zeuss-iroda` skill mappájában a `references/alapelvek.md` – ez a skill az ott leírt „nem könyvelünk” elv **kifejezett kivétele**: a felhasználó döntése szerint a megbízható tételekhez nem kell jóváhagyás.

## Alapszabály: csak az megy, amit a cég MI könyvelési korlátai engednek
- A könyvelő cégenként állítja be a Zeussban (MI asszisztens → AI beállítások; az Irodából és az Auto könyvelésről is nyílik), és az eszközök `limits` mezője mutatja. **MI könyvelési korlátok** fül: milyen **forrású** (Saját / Adatbázis / AI) és legalább **hány százalékos** javaslat könyvelhető önállóan, mekkora összegig, csak számlaképes számla-e. **Különleges számlák** fül: mely **számlatípusok** könyvelhetők (előleg, végszámla, előleghez kapcsolódó, időszakonkénti, pénzforgalmi, EU-s, harmadik országbeli, belföldi fordított adózás, eltérő időszak: a tételnév vagy a számlakép szerint a számla nem a teljesítés hónapjára vagy évére szól), és hogyan. Beállítás nélkül: **Saját, legalább 60%**, különleges számlatípus nélkül.
- **Megbízható** = a predikció fő oldalának (költség / árbevétel) forrása és megbízhatósága megfelel a `limits`-nek – ugyanaz, amit a felületen a Forrás oszlop jelvénye mutat („Saját 87%”). Más forrású, Szabály vagy Nincs adat tételt **soha** nem bontasz és nem könyvelsz. A korlátokat nem te állítod: ha a könyvelő lazítana, a fenti oldalra irányítod.
- A szabályt a Zeuss tételenként maga ellenőrzi (`zeuss_auto_booking_split`, `zeuss_auto_booking_book`): ami nem felel meg, az `blocked`, okkal – nem kerülöd meg, nem próbálod más úton (pl. `zeuss_accept_booking_suggestions`) lekönyvelni.
- A bontásnál a levonható ÁFA % is engedélyezett forrásból (a `limits` küszöbével) vagy szabályból kell jöjjön.
- A könyvelésnél mind a négy főkönyvi szám (nettó T/K, ÁFA T/K) kitöltött, nem gyűjtőszámla, és az időszak nyitott. A predikció szerint csak részben levonható ÁFÁ-jú, még nem bontott tétel nem könyvelődik (előbb a bontás) – ez a sorrend oka.
- A predikciót nem írod felül, főkönyvi számot nem választasz helyette: a könyvelés pontosan a predikált számokkal megy, ahogy a felület előválasztja.
- Különleges könyvelésű tételt (előleg, előleglevonás, fordított adózás) kontírozási javaslattal nem lehet könyvelni, chatbeli jóváhagyással sem: ezeket csak az önálló könyvelés viszi, a cég beállításai szerint (lásd: Különleges számlák).
- `zeuss_accept_*`, `zeuss_queue_email_draft` – soha (kivétel a lent leírt chatbeli jóváhagyás).

## 0. Cég, hónap, futás
- Cég és hónap: amit a felhasználó mond. Ha nincs hónap: az előző naptári hónap – mondd ki. A predikciós oldalak egyszerre egy naptári hónapot kezelnek (teljesítési dátum szerint).
- Több cégnél cégenként külön (párhuzamosítható).
- `zeuss_start_run` (`task: auto_booking`, `company_id`), a végén `zeuss_finish_run` darabszámokkal.
- `zeuss_ai_notes` (`agent: konyvelo`) – a könyvelő megjegyzései ennél a cégnél. Kötelező alkalmazni (pl. „a XY Kft. számláit ne könyveld, kézzel megy” → azokat kihagyod: `item_ids`-szel csak a többit adod át). A megbízhatósági kaput nem írják felül: amit a Zeuss blokkol, azt egy megjegyzés miatt sem könyveled. Ha az eszköz nincs, folytasd nélküle.
- **Tudástár** (`zeuss_knowledge_search`, `agent: konyvelo`): kérdezés előtt keress a partnerrel / helyzettel (pl. partner főkönyvi száma, ÁFA-levonás aránya); a pontosan illő, jóváhagyott tételt alkalmazd, hívd a `zeuss_knowledge_used`-t, és hivatkozz rá (#id). A kaput nem írja felül. Részletek: a szomszédos `zeuss-iroda` skill mappájában a `references/alapelvek.md` → Tudástár.
- `zeuss_chat_list` (`agent: konyvelo`, `status: answered`) – a könyvelő válaszai a korábbi kérdéseidre: a futás elején dolgozd fel, majd `zeuss_chat_reply` (`close` / `ask`).
  - **`accept` („Jó a javaslat, csináld”) = jóváhagyás: most hajtsd végre, ne a következő futásban.** Kontírozási javaslatnál: `zeuss_accept_booking_suggestions` (`suggestion_ids`, `chat_approved: true`, `run_id`) – `confirm_code` nem kell, és a cég MI-korlátai (forrás %, számlatípus) nem akadályozzák, mert a könyvelő döntött. Részleges / nem levonható ÁFÁ-s javaslatnál az elfogadás előbb maga bontja a tételt (rendes részleges ÁFA-bontás, `vat_split` az eredményben), utána könyvel – külön bontás nem kell. Utána `zeuss_chat_reply` (`close`, `outcome: done`): mit könyveltél (számla, főkönyvi számok, levonható %).
  - Ha a Zeuss mégis blokkolja (deviza, külföldi eladó, lezárt hónap, vagy a javaslat a válasz után készült), írd meg a szálban pontosan az okot és a teendőt (`outcome: blocked`) – ne ígérd, hogy „legközelebb megcsinálod”.
  - Más válasz (megjegyzés, eltérő főkönyv): a megjegyzés felülírja a javaslatodat; mentsd az új javaslatot, és ha a könyvelő egyértelműen utasított („könyveld 512-re”), kérdezz vissza egy `accept` opcióval – a jóváhagyás után azonnal könyveled.

## 1. Részleges ÁFA bontás (split_items.php)
1. **Predikció**: `zeuss_auto_booking_predict` (`stage: split`, `month`, `direction: incoming`) since nélkül → a válasz `since` értékével hívd újra, amíg `remaining` > 0. Az AI-szintet (`use_ai`) ne add meg: a Zeuss magától futtatja, ha a cégnél az AI forrás engedélyezett. A tiltott számlatípusokra nem fut predikció (`skipped_denied_types`).
2. **Próba**: `zeuss_auto_booking_split` (`month`, `dry_run: true`) → `will_split` (tétel, levonható %, forrás, megbízhatóság), `blocked` (okkal), `skipped` (100%-ban levonható / nincs predikció).
3. Nézd át a `will_split` listát: ha egy tétel nyilvánvalóan hibás (pl. a levonható % ellentmond a könyvelő megjegyzésének), hagyd ki (`item_ids` nélküle), és kérdezd meg a könyvelőt (MI chat).
4. **Bontás**: `zeuss_auto_booking_split` ugyanazokkal a paraméterekkel, `dry_run` nélkül. Eredmény tételenként: `split` (bontva) / `unchanged` / `failed` (okkal).

## 2. Nem könyvelt tételek (unbooked_items.php)
1. **Predikció**: `zeuss_auto_booking_predict` (`stage: unbooked`, `month`, `direction: all`) since nélkül, majd a kapott `since`-szel, amíg `remaining` > 0. A bontás után kötelező – a bontással új tételek keletkeztek, és a régiek összege is változott.
2. **Próba**: `zeuss_auto_booking_book` (`month`, `predicted_since: <a since>`, `dry_run: true`) → `will_book` (számla, partner, nettó, a négy főkönyvi szám, forrás, megbízhatóság), `blocked` okkal.
3. Szúrópróba a `will_book` listán: a partner és a megnevezés illik-e a főkönyvi számhoz (pl. üzemanyag ≠ bérleti díj). Ami nyilvánvalóan rossz, azt hagyd ki, és MI chat-kérdés a könyvelőnek (`topic_key: konyveles:item:<item_id>`), javaslattal.
4. **Könyvelés**: `zeuss_auto_booking_book` ugyanazokkal a paraméterekkel, `dry_run` nélkül. Eredmény tételenként: `booked` / `failed` (okkal). Egy hívás legfeljebb 500 tételt könyvel: amíg `remaining_bookable` > 0, hívd újra. Készpénzes számlánál a Zeuss a pénztári kiegyenlítést is lekönyveli (`cash_payment: booked`); ha a válaszban `cash_payments_failed` nem üres, azok a számlák könyveltek, de nyitottak maradtak – ezeket számlaszámmal sorold fel a beszámolóban, és kérd a könyvelőt, hogy a kiegyenlítést rögzítse kézzel. Sikeresnek ne írd.
5. **Ne maradjon tétel predikció nélkül**: ha a válaszban `not_predicted` > 0, futtasd újra a predikciót (1. lépés, új since-szel, amíg `remaining` > 0), majd a próbát és a könyvelést. Predikció nélküli tételt soha ne jelents „előzmény nélkülinek” vagy „nincs főkönyvi száma”-nak – azt csak a predikció után tudod.

## 3. Különleges számlák
A cégnél bekapcsolt különleges típusokat nem te kontírozod: a Zeuss a cég beállításai szerint, a felület saját könyvelő kódjával könyveli őket, a `zeuss_auto_booking_book` ugyanazon hívásában. A próba (`dry_run`) `will_book` sorain a `special` mező mutatja, mi megy különleges módon és hogyan (`how`), a `limits.special_booking` a cég beállításait.
- **Előlegszámla**: nem költség és nem árbevétel. Bejövő: adott előleg (35x) / szállító; kimenő: vevő / kapott előleg (453), a cég beállítása szerint nettó vagy bruttó módon. Predikció nem kell hozzá.
- **Végszámla előleglevonó sora**: oda megy, ahová az előlegszámla ment. Ha az előlegszámla még könyveletlen, a sor `blocked` – **előbb az előlegszámlát könyveld** (ugyanez a hívás viszi, ha a hónapban van), majd **hívd újra** a könyvelést: a válasz üzenete szól, ha erre szükség van. Ha az előlegszámla nincs a Zeussban, a könyvelőé (MI chat).
- **Fordított adózás** (közösségi, harmadik országbeli partner ÁFA nélküli bejövő tétele; NAV szerint belföldi fordított adózású tétel): a Zeuss fordított ÁFÁ-val könyvel (fizetendő és levonható sor, technikai átvezetés). Az ÁFA-sorokat a tétel ÁFA sorából vagy a partner előzményéből veszi; a költség főkönyvi számhoz a partner fordított ÁFÁ-s előzménye vagy megengedett forrású predikció kell. Vegyes számlán a fordított tétel a számla többi tétele után megy: ha `blocked` ezzel az okkal, előbb a többit kell könyvelni.
- **Eltérő időszak, másik év**: a könyvelés után a Zeuss időszakos elhatárolást készít, ha a következő év(ek)re jutó rész eléri a cég összeghatárát. Az eredmény az `accruals` listában: `created` (elkészült), `skipped` (okkal – pl. összeghatár alatt, nem ismert az időszak vége), `failed`.
- **Időszakonkénti, pénzforgalmi, eltérő időszak (azonos év)**: a szokásos predikciós könyvelés.
- **Amit a Zeuss nem könyvel** (`blocked`, okkal) – ezeket ne kerüld meg, hanem kérdezd meg a könyvelőt az MI chatben, számlaszámmal:
  - nem dönthető el, termék vagy szolgáltatás (a tételen nincs ÁFA sor, a partnernek nincs fordított ÁFÁ-s előzménye) – kérdezz választható válaszokkal (szolgáltatás / termék / kézzel könyvelem). A válasz után a tétel ÁFA sorát a `zeuss_update_invoice_items` állítja be (közösségi szolgáltatás: 18, közösségi termék: 14, harmadik országbeli szolgáltatás: 27; előnézet, majd a kapott megerősítő kóddal – a könyvelő chatbeli válasza a kifejezett utasítás), utána könyveld a számlát számlaszám szerint;
  - a külföldi partner számláján ÁFA szerepel (külföldi ÁFA nem vonható le);
  - előző évre szóló számla (az időszak a teljesítés événél korábbi évet is érint);
  - a 08-as laphoz termékadatot kívánó fordított adózású termék (mezőgazdasági, vas- és acéltermék);
  - NAV-ból letöltött, 0%-os belföldi tétel mentességi ok nélkül: lehet fordított adózás, a jelölést a NAV szinkron újrafuttatása hozza – ezt írd meg a könyvelőnek (a hónapot újra kell szinkronizálnia), ne próbáld más úton könyvelni;
  - kimenő közösségi / harmadik országbeli számla ÁFA sor nélkül (kimaradna a bevallásból és az összesítő nyilatkozatból).
- A beszámolóban külön sorold fel: hány különleges tétel könyvelődött (`booked_special`) fajtánként, mely számlákon készült elhatárolás, és a különleges okból blokkolt számlákat az okukkal.
- Ha a típus a cégnél nincs bekapcsolva (`limits.denied_invoice_types`), a számla `blocked` – a kapcsolót csak a könyvelő állíthatja (AI beállítások → Különleges számlák; ott olvasható az is, hogyan könyvel a Zeuss).

## 4. Egy konkrét számla könyvelése
Ha a felhasználó egy számlát nevez meg („könyveld le a 2026/0123 számlát”), a hónap helyett a számlaszámmal dolgozol: minden lépés `invoice_number` paramétert kap (`month` nélkül).
1. Ha a számlaszám nem pontos, keresd meg: `zeuss_list_invoices` (`open: 0`, `search`). Több találatnál kérdezz vissza. Bejövő és kimenő számla azonos számmal: add meg a `direction`-t is.
2. `zeuss_get_invoice` – nézd meg a jelöléseket (`special_types`, `markers`, tételenként `markers`) és a hivatkozott számlákat (`referenced_invoices`: a megnevezett előlegszámla, a módosított / sztornózott eredeti számla – megvan-e, könyvelt-e, mely főkönyvi számokra). Ha a végszámla előlegszámlája könyveletlen, előbb azt könyveld (ugyanígy, a saját számlaszámával).
3. A szokásos sorrend, a számlára szűkítve: predikció (`stage: split`), bontás próbával, predikció (`stage: unbooked`), könyvelés próbával (`dry_run: true`), majd élesben. A különleges tételekhez nem kell predikció, a számla többi tételéhez igen.
4. Ellenőrzés: `zeuss_get_invoice` – minden tétel `booked`, a tételek összege egyezik a fejléccel; mondd el, mely főkönyvi számokra került.

## 5. MI chat és lezárás
- **Beszámoló**: a sikeres futásról egy `zeuss_chat_post` (`agent: konyvelo`, `outcome: done`, `topic_key: konyveles:<ÉÉÉÉ-HH>`): hány tétel bontva, hány könyvelve (ebből hány különleges, fajtánként), mely számlákon készült elhatárolás, összesen mennyi nettó – a könyvelő az MI chat „Sikeresen elvégzett” fülén látja.
- **Kérdés egy konkrét bejövő tételről** (pl. a kapu blokkolja, de van jó javaslatod): ELŐBB mentsd a javaslatot (`zeuss_save_booking_suggestions`: tétel, főkönyvi szám, ÁFA-kezelés, konfidencia, indoklás), és csak utána kérdezz (`zeuss_chat_post`, `ref_type: invoice`, `ref_id: <számla id>`, `topic_key: konyveles:item:<item_id>`, a `suggestion` mezőben ugyanaz a javaslat). Így a könyvelő `accept` válasza azonnal könyvelhetővé teszi (lásd fent). Ha a bontást blokkolja a kapu (pl. a levonható % forrása „Adatbázis”), a javaslatot az eredeti, nem bontott tételre mentsd `partial` + `reclaim_percentage`-dzsel – az elfogadás bont is. Ne kérd, hogy a könyvelő rögzítse kézzel, ha jóváhagyással te is meg tudod tenni.
- **Blokkolt tételek**: nem kérdezel meg mindegyikről külön. Ha sok a blokkolt, egy összefoglaló kérdés (`outcome: blocked` csak ha valamit emiatt nem tudtál megtenni) – különben a visszatérési összefoglalóban sorold fel a jellemző okokat (pl. „12 tétel Adatbázis forrású, 5 tétel AI”), és hogy a felületen hol rendezhetők.
- `zeuss_finish_run` (`stats`: split, booked, blocked, failed).

## Ha egy eszköz nem érhető el
Ha a `zeuss_auto_booking_split` / `zeuss_auto_booking_book` hiányzik a környezetből (a Zeuss-kapcsolat nem kapta meg az „önálló könyvelés” – `auto` – jogot), a predikciót és a próbát (`dry_run`) lefuttatod, az eredményt visszaadod, és megírod, hogy a végrehajtáshoz az MI kapcsolat oldalon az „önálló könyvelés” jogot kell megadni. A könyvelő ilyenkor a felületen, a predikciós oldalakon végzi el.
