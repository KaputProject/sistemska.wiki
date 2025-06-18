## 1. Registracija in prijava v aplikacijo

Uporabnik se mora registrirati in prijaviti, da lahko dostopa do vseh funkcionalnosti aplikacije.

### 1.1 Koraki izvedbe
* Obišči naslov aplikacije [http://localhost:3000](http://localhost:3000)
* Klikni na `Register`, izpolni podatke (ime, priimek, email, uporabniško ime, geslo ...)
* Klikni `Register`
* Nato se lahko prijaviš s klikom na `Login`, kjer vneseš uporabniško ime in geslo

### 1.2 Rezultat

Po uspešni registraciji in prijavi imaš dostop do vseh funkcij aplikacije: pregled računov, nalaganje izpiskov, pregled transakcij, statistike, zemljevida z lokacijami in drugo.

---

## 2. Ustvarjanje novega računa

Uporabnik lahko ustvari poljubno število računov za različne namene (osebni, službeni ...).

### 2.1 Koraki izvedbe
* Po prijavi klikni na `Accounts` v navigaciji
* Klikni na gumb `+ Add Account`
* Izpolni ime in opis računa, nato klikni `Create`

### 2.2 Rezultat

Račun se prikaže na seznamu, in nanj lahko dodaš izpiske in transakcije.

---

## 3. Dodajanje bančnega izpiska z avtomatsko obdelavo

Uporabnik lahko naloži PDF izpisek, ki se samodejno obdela.

### 3.1 Koraki izvedbe
* Klikni na `Accounts`, nato izberi določen račun
* Klikni `Upload PDF`
* Izberi datoteko in klikni `Upload`

### 3.2 Rezultat

Prepoznane transakcije so prikazane v dveh stolpcih: z znanimi in neznanimi lokacijami.

---

## 4. Dodajanje nove lokacije za neznano transakcijo

Transakciji, ki nima pripete lokacije, lahko uporabnik sam določi novo lokacijo.

### 4.1 Koraki izvedbe
* Klikni `Transactions` v navigaciji
* Izberi transakcijo z neznano lokacijo (označeno kot `Location unknown`)
* Klikni `Create a new Location from "identifier"`
* Vnesi ime lokacije, naslov, izberi točko na zemljevidu in klikni `Create Location`

### 4.2 Rezultat

Nova lokacija se shrani in avtomatsko poveže z vsemi transakcijami, ki imajo isti identifikator.

---

## 5. Prikaz porabe z "Heatmap" vizualizacijo

Aplikacija omogoča prikaz lokacij porabe na zemljevidu z barvami.

### 5.1 Koraki izvedbe
* Klikni `Locations` v navigaciji
* Klikni `Show Heatmap`
* Po potrebi nastavi časovno obdobje z drsniki

### 5.2 Rezultat

Zemljevid se prilagodi in prikazuje kraje z največjo porabo.
Rdeča označuje lokacije z največjo vsoto.

---

## 6. Iskanje lokacij znotraj večkotnika

Uporabnik lahko omeji iskanje lokacij na določen poligon.

### 6.1 Koraki izvedbe
* Klikni `Locations` v navigaciji
* Klikni `Polygon Filter`
* Na zemljevidu klikni 3 ali več točk, nato `Search in Polygon`

### 6.2 Rezultat

Prikazane bodo le lokacije znotraj izbranega območja.

---

## 7. Pridobitev uporabniške statistike

Uporabnik lahko pregleda statistiko porabe po računih, mesecih, lokacijah.

### 7.1 Koraki izvedbe
* Klikni `Dashboard` v navigaciji
* Uporabi filter za račun in obdobje

### 7.2 Rezultat

Grafi se prilagodijo in prikažejo le podatke, ki ustrezajo izbranemu filtru.

