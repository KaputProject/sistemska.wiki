### 1. Vzpostavitev Docker infrastrukture

Vzpostavili smo razvojno in produkcijsko okolje z uporabo Docker tehnologije na navidezni napravi v oblaku Azure.

**Način implementacije in uporaba:**
- Na Azure smo ustvarili virtualno napravo z Linux OS in nameščenim Dockerjem.
- Aplikacija se nahaja v Docker kontejnerju, definiranem znotraj `Dockerfile`, ki vključuje:
  - Namestitev vseh potrebnih odvisnosti (Node.js, npm, MongoDB odjemalec).
  - Gradnjo aplikacije z `npm install` in `npm run build` (za frontend).
- Prenos kode poteka preko `git clone` ali `git pull` z GitHub repozitorija.
- Omogočen je dostop do aplikacije preko javnega IP naslova in nastavljenih vrat (port mapping).

**Uporaba:**
- Vsak član ekipe lahko požene aplikacijo v identičnem okolju z uporabo ukaza `docker-compose up`.
- V produkciji teče aplikacija kot ozadje (`-d` flag).

---

### 2. Neprekinjena integracija in dostava (CI/CD)

Omogoča avtomatsko gradnjo in posodabljanje aplikacije ob vsaki spremembi na GitHub repozitoriju.

**Način implementacije:**
- Uporabljen je GitHub Actions workflow (`deploy.yml`), ki ob `push` dogodku na `main` ali `develop` vejo:
  - Izgradi novo Docker sliko aplikacije.
  - Prijavi se v Docker Hub z osebnim dostopnim žetonom.
  - Push-a novo sliko na Docker Hub z ustrezno oznako (`latest` ali `develop`).

- Po uspešni objavi slike se sproži webhook, ki pokliče skripto na strežniku (Azure), kjer:
  - Se ustavi in izbriše obstoječ container.
  - Prenese nova verzija slike iz Docker Huba.
  - Zažene nova verzija aplikacije z `docker run` ukazom.

**Uporaba:**
- Avtomatski CI/CD proces zmanjša napake ob ročnem prenosu in posodabljanju kode.
- Vsak commit na glavni veji zagotovi posodobljeno verzijo v nekaj sekundah.

---

### 3. Dokumentacija projekta

Končna dokumentacija zajema vse ključne komponente razvoja in arhitekture sistema.

**Način implementacije:**
- Zapis v Markdown obliki (README, DOCS/...), ki vključuje:
  - Prvo stran z osnovnimi podatki, diagramom Gantt.
  - Sekvenčne diagrame in primere uporabe.
  - Arhitekturo sistema (komponente, baze, API-ji).
  - CI/CD potek z diagramom akcij.
  - Varnostne prakse in zaščita aplikacije.

**Uporaba:**
- Dokumentacija služi za tehnični in netehnični pregled sistema.
- Omogoča hitro razumevanje projekta tudi novim članom ekipe ali zunanjim revizorjem.

---

### 4. Varnost aplikacije

Zagotavlja zaščito podatkov in omejevanje dostopa z uporabo več tehnik.

**Način implementacije:**
- JWT avtentikacija na vseh zaščitenih API končnih točkah.
- Uporaba HTTPS v produkciji (samo preverjeni certifikati).
- Dostop do strežnika omejen z `ufw` požarnim zidom (samo SSH in HTTP/HTTPS).
- Ločevanje vlog uporabnikov (admin, navaden uporabnik).
- Validacija vhodnih podatkov na backendu (input sanitization, preverjanje podatkov).

**Uporaba:**
- Samo prijavljeni uporabniki lahko dostopajo do svojih podatkov.
- Admin lahko vidi dodatne informacije, dostopne le njemu.
- Strežnik ni dostopen preko nezaščitenih vrat.

---

### 5. Avtomatizirano obnavljanje in zagon

Zagotavlja neprekinjeno delovanje aplikacije brez ročnega posredovanja.

**Način implementacije:**
- Ob vsakem push-u na `main`, GitHub Actions sproži webhook.
- Skripta na strežniku:
  - Ustavi obstoječi container.
  - Prenese novo sliko.
  - Zažene aplikacijo na sveži sliki.

**Uporaba:**
- Aplikacija vedno vsebuje zadnjo stabilno verzijo brez posredovanja.
- Odpravi potrebo po ročnem nadgrajevanju na strežniku.

---

### 6. Testno okolje

Podpira lokalno in CI testiranje.

**Način implementacije:**
- Uporaba Jest testov znotraj CI pipeline.
- Pri uporabi Windows sistema, se mora `NODE_ENV=test` nastaviti s pomočjo `cross-env` (ker `NODE_ENV=...` ne deluje nativno v CMD).

**Uporaba:**
- Preverjanje funkcionalnosti ob vsaki spremembi kode.
- Testi se lahko poganjajo lokalno ali ob vsakem push-u.

---