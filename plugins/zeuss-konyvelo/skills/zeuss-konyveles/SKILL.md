---
name: "zeuss-konyveles"
description: "Önálló könyvelés a Zeussban a predikciós oldalak szerint, jóváhagyás nélkül: 1. részleges ÁFA bontás (predikt/split_items.php) – predikció, majd bontás a Forrás = Saját, legalább 60%-os megbízhatóságú tételeken; 2. nem könyvelt tételek (predikt/unbooked_items.php) – predikció, majd könyvelés a Saját ≥ 60%-os, hiánytalan tételeken. A kapu a Zeuss beépített megbízhatósági szabálya; ami nem megy át, az a könyvelőé."
---

# Könyvelés – részleges ÁFA bontás és nem könyvelt tételek (Zeuss)

Akkor használd, ha a felhasználó azt kéri, hogy egy vagy több cégnél könyveld le a hónap számláit („könyveld le a szeptembert”, „csináld meg a bontást és a könyvelést”). Két lépés, ebben a sorrendben – pontosan úgy, ahogy a könyvelő a felületen dolgozik:
1. **Részleges ÁFA bontás** – `predikt/split_items.php`: predikció, majd a bontás a megbízható tételeken.
2. **Nem könyvelt tételek** – `predikt/unbooked_items.php`: predikció, majd a könyvelés a megbízható tételeken.

Eszközök: a `zeuss` MCP szerver `zeuss_*` eszközei. Közös elvek: `${CLAUDE_PLUGIN_ROOT}/skills/zeuss-iroda/references/alapelvek.md` – ez a skill az ott leírt „nem könyvelünk” elv **kifejezett kivétele**: a felhasználó döntése szerint a megbízható tételekhez nem kell jóváhagyás.

## Alapszabály: csak az megy, amit a cég MI könyvelési korlátai engednek
- A könyvelő cégenként állítja be a Zeussban (Auto könyvelés → AI beállítások → MI könyvelési korlátok), és az eszközök `limits` mezője mutatja: milyen **forrású** (Saját / Adatbázis / AI) és legalább **hány százalékos** javaslat könyvelhető önállóan, és milyen **számlatípus** (előleg, végszámla, időszakonkénti, pénzforgalmi, EU-s, harmadik országbeli). Beállítás nélkül: **Saját, legalább 60%**, különleges számlatípus nélkül.
- **Megbízható** = a predikció fő oldalának (költség / árbevétel) forrása és megbízhatósága megfelel a `limits`-nek – ugyanaz, amit a felületen a Forrás oszlop jelvénye mutat („Saját 87%”). Más forrású, Szabály vagy Nincs adat tételt **soha** nem bontasz és nem könyvelsz. A korlátokat nem te állítod: ha a könyvelő lazítana, a fenti oldalra irányítod.
- A szabályt a Zeuss tételenként maga ellenőrzi (`zeuss_auto_booking_split`, `zeuss_auto_booking_book`): ami nem felel meg, az `blocked`, okkal – nem kerülöd meg, nem próbálod más úton (pl. `zeuss_accept_booking_suggestions`) lekönyvelni.
- A bontásnál a levonható ÁFA % is engedélyezett forrásból (a `limits` küszöbével) vagy szabályból kell jöjjön.
- A könyvelésnél mind a négy főkönyvi szám (nettó T/K, ÁFA T/K) kitöltött, nem gyűjtőszámla, és az időszak nyitott. A predikció szerint csak részben levonható ÁFÁ-jú, még nem bontott tétel nem könyvelődik (előbb a bontás) – ez a sorrend oka.
- A predikciót nem írod felül, főkönyvi számot nem választasz helyette: a könyvelés pontosan a predikált számokkal megy, ahogy a felület előválasztja.
- `zeuss_accept_*`, `zeuss_queue_email_draft` – soha.

## 0. Cég, hónap, futás
- Cég és hónap: amit a felhasználó mond. Ha nincs hónap: az előző naptári hónap – mondd ki. A predikciós oldalak egyszerre egy naptári hónapot kezelnek (teljesítési dátum szerint).
- Több cégnél cégenként külön (párhuzamosítható).
- `zeuss_start_run` (`task: auto_booking`, `company_id`), a végén `zeuss_finish_run` darabszámokkal.
- `zeuss_ai_notes` (`agent: konyvelo`) – a könyvelő megjegyzései ennél a cégnél. Kötelező alkalmazni (pl. „a XY Kft. számláit ne könyveld, kézzel megy” → azokat kihagyod: `item_ids`-szel csak a többit adod át). A megbízhatósági kaput nem írják felül: amit a Zeuss blokkol, azt egy megjegyzés miatt sem könyveled. Ha az eszköz nincs, folytasd nélküle.
- **Tudástár** (`zeuss_knowledge_search`, `agent: konyvelo`): kérdezés előtt keress a partnerrel / helyzettel (pl. partner főkönyvi száma, ÁFA-levonás aránya); a pontosan illő, jóváhagyott tételt alkalmazd, hívd a `zeuss_knowledge_used`-t, és hivatkozz rá (#id). A kaput nem írja felül. Részletek: `../zeuss-iroda/references/alapelvek.md` → Tudástár.
- `zeuss_chat_list` (`agent: konyvelo`, `status: answered`) – a könyvelő válaszai a korábbi kérdéseidre: a futás elején dolgozd fel (amit a válasz alapján megtehetsz – pl. „jó, könyveld” egy blokkolt tételre –, azt **csak akkor** teszed meg, ha a Zeuss kapuja is átengedi; különben a könyvelőé marad), majd `zeuss_chat_reply` (`close` / `ask`).

## 1. Részleges ÁFA bontás (split_items.php)
1. **Predikció**: `zeuss_auto_booking_predict` (`stage: split`, `month`, `direction: incoming`) since nélkül → a válasz `since` értékével hívd újra, amíg `remaining` > 0. Az AI-szintet (`use_ai`) ne add meg: a Zeuss magától futtatja, ha a cégnél az AI forrás engedélyezett. A tiltott számlatípusokra nem fut predikció (`skipped_denied_types`).
2. **Próba**: `zeuss_auto_booking_split` (`month`, `dry_run: true`) → `will_split` (tétel, levonható %, forrás, megbízhatóság), `blocked` (okkal), `skipped` (100%-ban levonható / nincs predikció).
3. Nézd át a `will_split` listát: ha egy tétel nyilvánvalóan hibás (pl. a levonható % ellentmond a könyvelő megjegyzésének), hagyd ki (`item_ids` nélküle), és kérdezd meg a könyvelőt (MI chat).
4. **Bontás**: `zeuss_auto_booking_split` ugyanazokkal a paraméterekkel, `dry_run` nélkül. Eredmény tételenként: `split` (bontva) / `unchanged` / `failed` (okkal).

## 2. Nem könyvelt tételek (unbooked_items.php)
1. **Predikció**: `zeuss_auto_booking_predict` (`stage: unbooked`, `month`, `direction: all`) since nélkül, majd a kapott `since`-szel, amíg `remaining` > 0. A bontás után kötelező – a bontással új tételek keletkeztek, és a régiek összege is változott.
2. **Próba**: `zeuss_auto_booking_book` (`month`, `predicted_since: <a since>`, `dry_run: true`) → `will_book` (számla, partner, nettó, a négy főkönyvi szám, forrás, megbízhatóság), `blocked` okkal.
3. Szúrópróba a `will_book` listán: a partner és a megnevezés illik-e a főkönyvi számhoz (pl. üzemanyag ≠ bérleti díj). Ami nyilvánvalóan rossz, azt hagyd ki, és MI chat-kérdés a könyvelőnek (`topic_key: konyveles:item:<item_id>`), javaslattal.
4. **Könyvelés**: `zeuss_auto_booking_book` ugyanazokkal a paraméterekkel, `dry_run` nélkül. Eredmény tételenként: `booked` / `failed` (okkal).

## 3. MI chat és lezárás
- **Beszámoló**: a sikeres futásról egy `zeuss_chat_post` (`agent: konyvelo`, `outcome: done`, `topic_key: konyveles:<ÉÉÉÉ-HH>`): hány tétel bontva, hány könyvelve, összesen mennyi nettó – a könyvelő az MI chat „Sikeresen elvégzett” fülén látja.
- **Blokkolt tételek**: nem kérdezel meg mindegyikről külön. Ha sok a blokkolt, egy összefoglaló kérdés (`outcome: blocked` csak ha valamit emiatt nem tudtál megtenni) – különben a visszatérési összefoglalóban sorold fel a jellemző okokat (pl. „12 tétel Adatbázis forrású, 5 tétel AI”), és hogy a felületen hol rendezhetők.
- `zeuss_finish_run` (`stats`: split, booked, blocked, failed).

## Ha egy eszköz nem érhető el
Ha a `zeuss_auto_booking_split` / `zeuss_auto_booking_book` hiányzik a környezetből (a Zeuss-kapcsolat nem kapta meg az „önálló könyvelés” – `auto` – jogot), a predikciót és a próbát (`dry_run`) lefuttatod, az eredményt visszaadod, és megírod, hogy a végrehajtáshoz az MI kapcsolat oldalon az „önálló könyvelés” jogot kell megadni. A könyvelő ilyenkor a felületen, a predikciós oldalakon végzi el.
