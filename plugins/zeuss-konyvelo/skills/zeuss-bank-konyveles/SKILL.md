---
name: "zeuss-bank-konyveles"
description: "Önálló bankpárosítás és banki könyvelés a Zeussban, jóváhagyás nélkül: 1. predikt/bank_matching.php futtatása kódszóval és számlajavaslattal; 2. bank/general_bank_pairing.php – a megbízható (Párosítható / Biztos) sorok párosítása; 3. predikt/unbooked_bank.php – banki főkönyvi számonként a felismert tételek ellenőrzése, a hibás ellenoldal javítása, majd könyvelés. Ami bizonytalan, az a könyvelőé (MI chat)."
---

# Bankpárosítás és banki könyvelés (Zeuss)

Akkor használd, ha a felhasználó azt kéri, hogy egy vagy több cégnél párosítsd és könyveld le a hónap banktételeit („párosítsd és könyveld a bankot”, „csináld meg a bankot szeptemberre”). Három lépés, ebben a sorrendben – ahogy a könyvelő a felületen dolgozik:
1. **Bankpárosítás futtatása** – `predikt/bank_matching.php`, „Kódszó-szabályok” + „Számlajavaslat”.
2. **Általános bankpárosítás** – `bank/general_bank_pairing.php`: a megbízható sorok párosítása.
3. **Nem könyvelt banki tételek** – `predikt/unbooked_bank.php`: banki főkönyvi számonként szűrve ellenőrzés, javítás, könyvelés.

Eszközök: a `zeuss` MCP szerver `zeuss_*` eszközei. Közös elvek: a szomszédos `zeuss-iroda` skill mappájában a `references/alapelvek.md` – ez a skill az ott leírt „nem könyvelünk” elv **kifejezett kivétele**: a felhasználó döntése szerint a megbízható párosításhoz és az ellenőrzött banki könyveléshez nem kell jóváhagyás.

## Alapszabályok
- **Párosítani csak a megbízható sort** szabad: a general_bank_pairing.php „Párosítható” sora, a számlajavaslat-forrásnál „Biztos” jelzéssel (számlaszám a közleményben + pontos összeg, egyetlen nyitott számla, nincs ütközés). A Zeuss ezt maga ellenőrzi, és párosítás előtt újraépíti a listát (`zeuss_bank_auto_pair`). Az **Ellenőrizendő** sort soha nem párosítod – azt sem `zeuss_accept_match_suggestions`-szel, sem más úton.
- **Banki könyvelés** (`zeuss_bank_auto_book`) csak az általad tételesen ellenőrzött tételekre, banki főkönyvi számonként. Amit nem tudsz biztosan eldönteni, azt **kihagyod** és megkérdezed a könyvelőt – nem tippelsz.
- Ellenoldalt csak a cég számlatükréből választasz (`zeuss_ledger_accounts` id), gyűjtőszámlát soha. Javításnál mindig írsz rövid indoklást (`explanation`).
- Banktételt, összeget, dátumot nem módosítasz; a párosítást / könyvelést nem vonod vissza (azt a könyvelő teszi a felületen).
- `zeuss_queue_email_draft` – soha.

## 0. Cég, hónap, futás
- Cég és hónap: amit a felhasználó mond; ha nincs hónap, az előző naptári hónap – mondd ki. Több cégnél cégenként külön (párhuzamosítható).
- `zeuss_start_run` (`task: auto_bank`, `company_id`), a végén `zeuss_finish_run` darabszámokkal.
- `zeuss_ai_notes` (`agent: konyvelo`) – a könyvelő megjegyzései (pl. „a tulajdonosi kölcsön utalásai a 4621-re”). Az ellenőrzésnél kötelező alkalmazni; a párosítási kaput nem írják felül.
- **Tudástár** (`zeuss_knowledge_search`, `agent: bankparosito_konyvelo`): kérdezés előtt keress a partnerrel / helyzettel (pl. tulajdonosi kölcsön, adóutalás, partner főkönyvi száma); a pontosan illő, jóváhagyott tételt alkalmazd, hívd a `zeuss_knowledge_used`-t, és hivatkozz rá (#id). A kaput nem írja felül. Részletek: a szomszédos `zeuss-iroda` skill mappájában a `references/alapelvek.md` → Tudástár.
- `zeuss_chat_list` (`agent: bankparosito`, `status: answered`) – a könyvelő válaszai a korábbi kérdéseidre: a 3. lépésben a válasz szerinti ellenoldallal könyveled a tételt (ha a tétel még nem könyvelt), majd `zeuss_chat_reply` (`close`, mit csináltál / `ask`).

## 1. Bankpárosítás futtatása (bank_matching.php)
`zeuss_bank_auto_match` (`month`) → amíg a `status` `pending` / `running`, hívd újra a kapott `run_id`-val. Ez csak predikciót ír: a kódszó-szabályok felismerik a számla nélküli tételeket (bankköltség, adó, bér…), a számlajavaslat pedig nyitott számlát keres a többihez. A végén `codewords_changed` és `suggestions_with` – írd fel az összefoglalóhoz.

## 2. Megbízható párosítások (general_bank_pairing.php)
1. `zeuss_bank_auto_pairing` (`month`) → `reliable` (Párosítható) és `review` (Ellenőrizendő, okkal).
2. `zeuss_bank_auto_pair` (`month`, `dry_run: true`) → `will_pair`. Szúrópróbát tegyél: a partner neve illik-e a számla partneréhez, az irány (bevétel ↔ vevői, kiadás ↔ szállítói) stimmel-e. Ami gyanús, azt hagyd ki (`bank_item_ids` nélküle) és jelezd.
3. `zeuss_bank_auto_pair` `dry_run` nélkül (hívásonként legfeljebb 50; ha több maradt, hívd újra). Eredmény banktételenként: `paired` / `skipped` (a Zeuss újraellenőrzésén már nem ment át – nem hiba, a felületen marad).
4. A `review` sorokhoz nem nyúlsz: a visszatérési összefoglalóban darabszám és a jellemző okok.

## 3. Nem könyvelt banki tételek (unbooked_bank.php) – banki főkönyvi számonként
1. `zeuss_bank_auto_unbooked` (`month`) → `bank_ledgers`: a banki főkönyvi számok (pl. 3841 OTP, 3842 Wise) tételszámmal. **Egyenként** dolgozod fel őket.
2. Banki főkönyvi számonként `zeuss_bank_auto_unbooked` (`month`, `ledger_bank_id`) → tételenként: dátum, összeg, partner, közlemény, a felismerés (`predicted_code` / saját szabály), a javasolt ellenoldal (`counter_ledger`), tartozik / követel.
3. **Ellenőrzés tételenként** – illik-e az ellenoldal a tételhez:
   - a közlemény és a partner szerint (pl. „NAV SZJA” → adó, „KÁRTYADÍJ” / „ZÁRLATI DÍJ” → bankköltség, „BÉR” → bérfizetés kötelezettség, „ÁTVEZETÉS” → pénzeszközök közötti átvezetés);
   - az irány szerint (bevételt nem könyvelsz költségre, kiadást nem árbevételre, ha a tétel nem visszatérítés);
   - a hasonló korábbi könyvelések szerint: bizonytalan tételnél `zeuss_posting_context` (kódszó-beállítások, szabályok, hasonló korábbi könyvelések);
   - a könyvelő megjegyzései szerint.
   Ha a javaslat **jó** → a tétel megy a javaslattal. Ha **rossz, de biztosan tudod a helyeset** (a hasonló korábbi könyvelések egyértelműek, vagy a könyvelő megjegyzése megmondja) → `ledger_number_id`-vel javítod, `explanation`-nel. Ha **nincs ellenoldal** (`counter_ledger: null`, gyűjtőszámla), vagy **nem egyértelmű** → kihagyod, és MI chat-kérdés.
4. **Próba**: `zeuss_bank_auto_book` (`month`, `ledger_bank_id`, `items`: [{`bank_item_id`, `ledger_number_id`?, `explanation`?, `confidence`?}], `dry_run: true`) → `will_book` (tartozik / követel, `corrected` jelzés), `blocked` okkal.
5. **Könyvelés**: ugyanaz `dry_run` nélkül (hívásonként legfeljebb 100 tétel). Eredmény: `booked` / `failed` okkal. Minden könyvelés naplózódik a számla nélküli könyvelési javaslatok közé.
6. Ha egy javítás többször is előfordul (ugyanaz a szöveg, ugyanaz a helyes szám), javasolj tanuló szabályt a kontírozó skill szerint (`zeuss_save_rule_suggestions`) – bekapcsolni a könyvelő tudja.

## 4. MI chat és lezárás
- **Kérdés** a kihagyott tételekről: `zeuss_chat_post` (`agent: bankparosito`, `topic_key: bank:item:<bank_item_id>`, a tétel adatai, a javaslatod, `ref_type: bank_item`). Sok hasonló tételnél egy összevont kérdés. Ügyfélnek soha.
- **Beszámoló**: `zeuss_chat_post` (`agent: bankparosito`, `outcome: done`, `topic_key: bank:<ÉÉÉÉ-HH>`): párosítva n tétel, könyvelve banki főkönyvi számonként n tétel (ebből javított k), kihagyva m.
- `zeuss_finish_run` (`stats`: codewords, paired, booked, corrected, skipped, failed).

## Ha egy eszköz nem érhető el
Ha a `zeuss_bank_auto_pair` / `zeuss_bank_auto_book` hiányzik (a Zeuss-kapcsolat nem kapta meg az „önálló könyvelés” – `auto` – jogot), az 1. lépést és a próbákat (`dry_run`) lefuttatod, az ellenőrzés eredményét visszaadod, és megírod, hogy a végrehajtáshoz az MI kapcsolat oldalon az „önálló könyvelés” jogot kell megadni.
