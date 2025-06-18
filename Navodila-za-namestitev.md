## Zagon aplikacije z uporabo Dockerja

### Zahteve:
- Nameščen **Docker Desktop** (https://www.docker.com/products/docker-desktop)
- Git

### Koraki:

1. **Kloniranje repozitorija**:
```bash
git clone https://github.com/ime-uporabnika/ime-repozitorija.git
cd ime-repozitorija
```

2. **Zagon aplikacije**:
```bash
docker build -t ime-aplikacije .
docker run -d -p 3000:3000 ime-aplikacije
```

3. **Dostop do aplikacije**:
- Aplikacija bo dostopna na naslovu: [http://localhost:3000](http://localhost:3000)

---

## Ročni zagon brez Dockerja

### Zahteve:
- Node.js (v16 ali novejša)
- npm ali yarn
- Git

### Koraki:

1. **Kloniranje repozitorija**:
```bash
git clone https://github.com/ime-uporabnika/ime-repozitorija.git
cd ime-repozitorija
```

2. **Namestitev odvisnosti**:
```bash
npm install
```

3. **Konfiguracija okolja**:
- Ustvari datoteko `.env` v korenski mapi:
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/ime-baze
JWT_SECRET=skrivnost
```

4. **Zagon aplikacije**:
```bash
npm start
```

5. **Dostop do aplikacije**:
- Aplikacija bo dostopna na naslovu: [http://localhost:3000](http://localhost:3000)

---

## Dodatno

- Za več informacij o infrastrukturi in CI/CD glej poglavje "Dokumentacija izvedenih lastnosti".
- Če imaš težave z zagonom, preveri ali so nameščeni vsi paketi (Node.js, Docker, MongoDB itd.).

---