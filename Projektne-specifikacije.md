## 1. Namen projekta
Namen projekta je opremiti našo spletno aplikacijo z naprednimi metodami razvoja in zapisom dokumentacije:
- vzpostavitev infrastrukture za našo spletno aplikacijo v okolju Docker znotraj navideznega računalnika na Azure
- uporaba tehnologije neprekinjene integracije in neprekinjene dostave (angl. Continuous Integration/Continuous Delivery, krajše CI/CD) s pomočjo Docker Hub in Github Actions
- priprava končne dokumentacije naše programske rešitve, ki vsebuje prvo stran, primere uporabe, arhitekturo programske rešitve, DevOps (CI/CD) in varnost  programske rešitve

## 2. Opis rešitve in funkcionalosti
Vsebuje tehnologije razvoja Docker, DevOps in dokumentacijo celotne programske rešitve
#### 2.1 Okolje Docker
Vzpostavili smo infrastrukturo za našo aplikacijo v okolju Docker znotraj navideznega računalnika na Azure. Infrastruktura vsebuje oziroma omogoča:
- namestitev spletne aplikacije v okolju Docker s pomočjo Dockerfile
- brezplačni račun na Azure z Linux virtualno napravo
- Docker aplikacija na navidezni napravi s prenosom kode preko git, z ustreznimi paketi in dostopnostjo preko javnega omrežja

#### 2.2 Neprekinjena integracija in neprekinjena dostava (CI/CD)
Vzpostavili smo preprosti delovni tok CI/CD s funkcionalnostjo storitve v oblaku Azure. Ob vsakem ukazu push na repozitorij Git z uporabo več vej Git (develop, main) in proženju Github Actions Workflow smo implementirali:
- izgradnjo nove Docker slike in nalaganje na Docker Hub
- z uporabo webhook znotraj GitHub Actions workflow sporočilo strežniku na Azure o novi pripravljeni verziji naše aplikacije
- s python skripto na strežniku čiščenje trenutnega Docker containerja, prenos in zagon novega avtomatično

#### 2.3 Dokumentacija
Zapisali smo končno dokumentacijo našega projektnega dela izgradnje spletne aplikacije, ki vsebuje naslednja poglavja:
- prva stran z imenom projekta, imena članov, povezavo do repozitorija in Ganntovim diagramom
- primeri uporabe z opisom problema, tremi primeri uporabe naše aplikacije in prikaz s sekvenčnim diagramom
- arhitektura programske rešitve s prikazom arhitekture na diagramu, razrednim diagramom in opisom tehnologije, knjižnic, API-jev, komunikacijskih protokolov
- DevOps (CI/CD) z vsemi fazami DevOps metodologije razvoja naše aplikacije in diagramom poteka akcij Webhook protokola, GitHub akcij
- varnost programske rešitve z uporabo požarnega zidu, omejevanjem uporabnikov, dodeljevanjem varnostnih vlog uporabnikom, varovanjem podatkov

## 3. Sistemske zahteve
#### 3.1 Strojna oprema
- Minimalno: 2 jedrni CPU, 4 GB RAM
- Priporočeno: 4 jedrni CPU, 16 GB RAM
#### 3.2 Programska oprema
- Docker Desktop

