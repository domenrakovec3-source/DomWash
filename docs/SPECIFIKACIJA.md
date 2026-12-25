# ‹Ime aplikacije›: funkcionalna specifikacija

> **Kako uporabiti predlogo** (ta okvir pred oddajo pobrišite)
>
> - Datoteko skopirajte v svoj repozitorij kot **`docs/SPECIFIKACIJA.md`**, slike zaslonov pa v mapo **`docs/img/`**. V `README.md` dodajte povezavo nanjo.
> - Vse besedilo v znakih ‹ › zamenjajte s svojim. Diagrame pišete v Mermaidu, GitHub jih sam nariše. Urejevalnik v brskalniku: mermaid.live.
> - Dokument dopolnjujete sproti. **Rok za oddajo: dan pred vašim zagovorom.** V e-učilnico oddate PDF (npr. VS Code z razširitvijo *Markdown PDF*) in povezavo na repozitorij.
> - Opisujte **svojo** aplikacijo. Besedila, ki bi ga lahko prilepili v katerokoli specifikacijo, naj ne bo.
> - Besede, kot so *hitro, enostavno, intuitivno, uporabniku prijazno, po potrebi, itd.*, zamenjajte s številko ali primerom. Zahteva, ki je ni mogoče preveriti, ni zahteva.
> - Dokumentacija naj opisuje vašo dejansko aplikacijo. Razdelki, označeni s **(če velja)**, so obvezni le, če jih vaša aplikacija ima. Če ga nima, napišite en stavek, zakaj ne.
>
> | Razdelek | Obvezen |
> |---|---|
> | 1 Uvod, 2 Funkcionalne zahteve, 3 Nefunkcionalne zahteve, 4 Uporabniški vmesnik | da |
> | 5.1 Kontekst, 5.3 Plasti aplikacije | da |
> | 5.2 Vsebniki | če velja: aplikacija ima strežnik ali zunanje storitve |
> | 6 Podatkovni model | da, za vse podatke, ki jih aplikacija hrani |
> | 7 Zunanji vmesniki | če velja: aplikacija uporablja zunanji API ali API naprave |
> | 8.1 Sekvenčni diagram | da, vsaj en; z oddaljenimi podatki vsaj dva |
> | 8.3 Stanja, 8.4 Algoritem | če velja |
> | 9 Sledljivost, 10 Zgodovina sprememb | da |

| | |
|---|---|
| **Člani** | ‹Ime Priimek›, ‹Ime Priimek› |
| **Repozitorij** | ‹https://github.com/…› |
| **Platforma in orodja** | ‹npr. Android, Kotlin + Jetpack Compose / Android in iOS, Flutter› |
| **Različica dokumenta** | ‹0.1›, ‹datum› |

---

# SPECIFIKACIJA – DomWash

## 1. Uvod


### 1.1 Namen

DomWash je mobilna aplikacija, namenjena rezervaciji pralnih in sušilnih strojev v študentskem domu. Uporabnikom omogoča pregled razpoložljivosti naprav, rezervacijo prostih terminov in prijavo morebitnih okvar. Vzdrževalcu omogoča upravljanje naprav, pregled rezervacij ter obravnavo in reševanje prijavljenih okvar.
### 1.2 Uporabniki

- **Uporabnik:** pregleduje razpoložljivost pralnih in sušilnih strojev, rezervira proste termine, upravlja svoje rezervacije in prijavlja okvare.
- **Vzdrževalec:** ima administratorske pravice, upravlja naprave in njihove rezervacije ter pregleduje in obravnava prijavljene okvare.
### 1.3 Obseg

Aplikacija bo namenjena uporabi v enem študentskem domu.

V obseg aplikacije spadajo:
- registracija in prijava uporabnikov,
- pregled pralnih in sušilnih strojev,
- pregled razpoložljivih terminov,
- ustvarjanje in preklic rezervacij,
- preprečevanje prekrivanja rezervacij,
- prijava okvar naprav,
- pregled in obravnava prijavljenih okvar,
- upravljanje razpoložljivosti naprav.

Aplikacija ne bo namenjena upravljanju več študentskih domov.

### 1.4 Slovar

| Pojem | Razlaga |
|---|---|
| DomWash | Mobilna aplikacija za rezervacijo pralnih in sušilnih strojev. |
| Stanovalec | Uporabnik, ki uporablja naprave v študentskem domu. |
| Naprava | Pralni ali sušilni stroj, ki ga je mogoče rezervirati. |
| Rezervacija | Rezerviran časovni termin za uporabo naprave. |
| Okvara | Prijavljena težava oziroma nepravilno delovanje naprave. |
| Administrator | Uporabnik z dovoljenji za upravljanje aplikacije. |
| Vzdrževalec | Uporabnik, ki obravnava in odpravlja prijavljene okvare. |

## 2. Funkcionalne zahteve

### US-01: Prijava v aplikacijo

**Kot** uporabnik **želim** imeti možnost prijave v aplikacijo, **da** lahko dostopam do funkcionalnosti DomWash.

**Prioriteta:** Must

**Scenario: Uspešna prijava**
- Given uporabnik ima ustvarjen račun
- When vnese pravilne prijavne podatke
- Then se uspešno prijavi v aplikacijo.

**Scenario: Napačni prijavni podatki**
- Given uporabnik se nahaja na zaslonu za prijavo
- When vnese napačne prijavne podatke
- Then aplikacija prikaže obvestilo o neuspešni prijavi.

### US-02: Pregled naprav

**Kot** uporabnik **želim** videti seznam pralnih in sušilnih strojev, **da** lahko izberem napravo, ki jo želim uporabiti.

**Prioriteta:** Must

**Scenario: Prikaz naprav**
- Given uporabnik je prijavljen v aplikacijo
- When odpre seznam naprav
- Then aplikacija prikaže seznam pralnih in sušilnih strojev.

**Scenario: Naprava ni na voljo**
- Given je naprava v okvari ali vzdrževanju
- When uporabnik odpre seznam naprav
- Then aplikacija prikaže, da naprava trenutno ni na voljo.

### US-03: Pregled prostih terminov

**Kot** uporabnik **želim** pregledati proste termine izbrane naprave, **da** lahko izberem ustrezen čas uporabe.

**Prioriteta:** Must

**Scenario: Prikaz prostih terminov**
- Given je uporabnik izbral napravo
- When odpre pregled terminov
- Then aplikacija prikaže proste in zasedene termine.

**Scenario: Ni prostih terminov**
- Given so vsi termini naprave zasedeni
- When uporabnik odpre pregled terminov
- Then aplikacija prikaže obvestilo, da prostih terminov ni.

### US-04: Rezervacija termina

**Kot** uporabnik **želim** rezervirati prost termin za izbrano napravo, **da** si zagotovim njeno uporabo.

**Prioriteta:** Must

**Scenario: Uspešna rezervacija**
- Given je izbrani termin prost
- When uporabnik potrdi rezervacijo
- Then aplikacija ustvari rezervacijo in termin označi kot zaseden.

**Scenario: Termin je medtem zaseden**
- Given je uporabnik izbral prost termin
- When drug uporabnik pred potrditvijo rezervira isti termin
- Then aplikacija zavrne novo rezervacijo in uporabnika obvesti, da termin ni več prost.

### US-05: Preklic rezervacije

**Kot** uporabnik **želim** preklicati svojo rezervacijo, **da** lahko sprostim termin, če naprave ne potrebujem več.

**Prioriteta:** Should

**Scenario: Uspešen preklic**
- Given ima uporabnik aktivno rezervacijo
- When izbere možnost preklica rezervacije
- Then aplikacija prekliče rezervacijo in termin postane prost.

**Scenario: Rezervacija ni več aktivna**
- Given je bila rezervacija že preklicana
- When jo uporabnik poskuša ponovno preklicati
- Then aplikacija prikaže obvestilo, da rezervacija ni več aktivna.

### US-06: Pregled lastnih rezervacij

**Kot** uporabnik **želim** pregledati svoje rezervacije, **da** imam pregled nad načrtovano uporabo naprav.

**Prioriteta:** Must

**Scenario: Prikaz rezervacij**
- Given ima uporabnik ustvarjene rezervacije
- When odpre seznam svojih rezervacij
- Then aplikacija prikaže njegove rezervacije.

**Scenario: Uporabnik nima rezervacij**
- Given uporabnik nima ustvarjenih rezervacij
- When odpre seznam svojih rezervacij
- Then aplikacija prikaže obvestilo, da nima rezervacij.

### US-07: Prijava okvare

**Kot** uporabnik **želim** prijaviti okvaro naprave, **da** lahko vzdrževalec čim prej odpravi težavo.

**Prioriteta:** Must

**Scenario: Uspešna prijava okvare**
- Given je uporabnik izbral napravo
- When vnese opis težave in odda prijavo
- Then aplikacija shrani prijavljeno okvaro.

**Scenario: Prazen opis okvare**
- Given uporabnik prijavlja okvaro
- When poskuša oddati prijavo brez opisa
- Then aplikacija ga opozori, da mora vnesti opis težave.

### US-08: Pregled prijavljenih okvar

**Kot** vzdrževalec **želim** pregledati prijavljene okvare, **da** lahko ugotovim, katere naprave potrebujejo popravilo.

**Prioriteta:** Must

**Scenario: Prikaz prijavljenih okvar**
- Given so v aplikaciji prijavljene okvare
- When vzdrževalec odpre seznam okvar
- Then aplikacija prikaže prijavljene okvare in njihove podatke.

**Scenario: Ni prijavljenih okvar**
- Given ni prijavljenih okvar
- When vzdrževalec odpre seznam okvar
- Then aplikacija prikaže obvestilo, da trenutno ni prijavljenih okvar.

### US-09: Upravljanje stanja okvar

**Kot** vzdrževalec **želim** spreminjati stanje prijavljene okvare, **da** lahko uporabniki spremljajo potek odpravljanja težave.

**Prioriteta:** Should

**Scenario: Posodobitev stanja**
- Given obstaja prijavljena okvara
- When vzdrževalec spremeni njeno stanje
- Then aplikacija shrani novo stanje okvare.

**Scenario: Okvara ne obstaja**
- Given prijavljena okvara ne obstaja več
- When jo vzdrževalec poskuša posodobiti
- Then aplikacija prikaže obvestilo, da okvare ni mogoče najti.

### US-10: Upravljanje naprav

**Kot** vzdrževalec **želim** spreminjati razpoložljivost naprav, **da** lahko preprečim rezervacije naprav, ki so v okvari ali vzdrževanju.

**Prioriteta:** Must

**Scenario: Naprava postane nedostopna**
- Given je naprava trenutno na voljo
- When jo vzdrževalec označi kot nedostopno
- Then aplikacija spremeni njeno stanje in prepreči nove rezervacije.

**Scenario: Naprava je ponovno na voljo**
- Given je bila naprava označena kot nedostopna
- When jo vzdrževalec označi kot ponovno razpoložljivo
- Then aplikacija omogoči nove rezervacije te naprave.

### US-11: Dodajanje fotografije okvare

**Kot** uporabnik **želim** ob prijavi okvare dodati fotografijo, **da** lahko vzdrževalcu lažje pokažem težavo.

**Prioriteta:** Could

**Scenario: Uspešno dodana fotografija**
- Given uporabnik prijavlja okvaro
- When izbere fotografijo iz galerije in odda prijavo
- Then aplikacija shrani fotografijo skupaj s prijavo okvare.

**Scenario: Fotografija ni izbrana**
- Given uporabnik prijavlja okvaro
- When ne izbere fotografije
- Then aplikacija omogoči oddajo prijave brez fotografije.

### US-12: Obvestila o rezervacijah

**Kot** uporabnik **želim** prejemati obvestila o svojih rezervacijah, **da** ne pozabim na rezerviran termin.

**Prioriteta:** Could

**Scenario: Prejem obvestila**
- Given ima uporabnik ustvarjeno rezervacijo
- When se približa čas rezervacije
- Then aplikacija uporabniku pošlje obvestilo.

**Scenario: Obvestila so onemogočena**
- Given je uporabnik onemogočil obvestila aplikacije
- When se približa čas rezervacije
- Then aplikacija ne pošlje obvestila.

### Won't (zavestno izpuščeno)

- **Plačevanje uporabe naprav:** uporaba pralnih in sušilnih strojev prek aplikacije ne bo vključevala spletnega plačevanja, saj to ni del predvidenega načina uporabe v študentskem domu.

## 3. Nefunkcionalne zahteve

| Oznaka | Kategorija | Zahteva | Kako preverimo |
|---|---|---|---|
| NFR-01 | Zmogljivost | Seznam naprav se mora prikazati v največ 3 sekundah ob delujoči internetni povezavi. | Izmerimo čas prikaza seznama naprav. |
| NFR-02 | Varnost | Dostop do funkcionalnosti aplikacije je omogočen samo prijavljenim uporabnikom. | Preverimo dostop brez prijave. |
| NFR-03 | Avtorizacija | Samo uporabnik z vlogo vzdrževalca lahko upravlja naprave in pregleduje prijavljene okvare. | Preverimo dostop z obema uporabniškima vlogama. |
| NFR-04 | Zanesljivost | Če internetna povezava ni na voljo, aplikacija uporabnika obvesti, da podatkov ni mogoče naložiti ali shraniti. | Preizkusimo delovanje brez internetne povezave. |
| NFR-05 | Združljivost | Aplikacija mora delovati na napravah z operacijskim sistemom Android 8.0 (API 26) ali novejšim. | Preizkusimo aplikacijo na podprti različici Androida. |
| NFR-06 | Uporabnost | Aplikacija mora omogočati uporabo na običajnih velikostih zaslonov Android telefonov. | Preizkusimo prikaz na različnih velikostih zaslonov. |

### 3.1 Osebni podatki in dovoljenja

Aplikacija bo hranila podatke o uporabnikih, kot so ime, elektronski naslov in uporabniška vloga. Podatki bodo shranjeni v Firebase Authentication in Cloud Firestore. Za osnovno uporabo aplikacije posebna dovoljenja za kamero ali lokacijo niso potrebna.

## 4. Uporabniški vmesnik

### 4.1 Tok zaslonov

```mermaid
flowchart LR
    A[‹Zaslon 1›] -->|‹dejanje›| B[‹Zaslon 2›]
    B -->|‹dejanje›| A
```

### 4.2 Zasloni

‹Za vsak zaslon en podrazdelek s skico (wireframe). Ni treba, da je lepa, jasno pa mora biti, kateri elementi so na zaslonu. Orodja: Figma, Excalidraw, Penpot ali papir in fotografija. Upoštevajte Material Design (Android) oziroma Human Interface Guidelines (iOS).›

#### ‹Ime zaslona›

‹Skico shranite v `docs/img/` in to vrstico zamenjajte z: `![Ime zaslona](img/ime-datoteke.png)`›

‹Kaj uporabnik tu počne.› **Pokriva:** ‹US-01, US-02›

---

## 5. Arhitektura

### 5.1 Kontekst (C4, raven 1)

```mermaid
flowchart TB
    U([Uporabnik]) -->|Pregleduje naprave in rezervira termine| APP[DomWash]
    V([Vzdrževalec]) -->|Upravlja naprave in pregleduje okvare| APP
    APP  |Prijava in upravljanje podatkov| FB[Firebase]
```

### 5.2 Vsebniki (C4, raven 2)

Opis arhitekture ...

```mermaid
flowchart LR
    APP[DomWash] <--> AUTH[Firebase Authentication]
    APP <--> DB[(Cloud Firestore)]
```

### 5.3 Plasti aplikacije

Opis plasti ...

```mermaid
flowchart TB
    UI[Jetpack Compose] --> VM[ViewModel]
    VM --> R[Repository]
    R --> AUTH[Firebase Authentication]
    R --> DB[(Cloud Firestore)]
```

---

## 6. Podatkovni model

Aplikacija uporablja Cloud Firestore, kjer so podatki organizirani v štiri glavne zbirke: users, machines, reservations in faultReports. Zbirke so med seboj povezane z identifikatorji dokumentov.

```mermaid
erDiagram
    USERS ||--o{ RESERVATIONS : ustvarja
    USERS ||--o{ FAULT_REPORTS : prijavlja
    MACHINES ||--o{ RESERVATIONS : ima
    MACHINES ||--o{ FAULT_REPORTS : ima

    USERS {
        string id PK
        string email
        string name
        string role
    }

    MACHINES {
        string id PK
        string name
        string type
        string status
    }

    RESERVATIONS {
        string id PK
        string userId FK
        string machineId FK
        timestamp startTime
        timestamp endTime
    }

    FAULT_REPORTS {
        string id PK
        string userId FK
        string machineId FK
        string description
        timestamp createdAt
    }
```

### users

| Atribut | Tip | Obvezen | Opis |
|---|---|---|---|
| id | String | Da | Identifikator uporabnika (Firebase UID). |
| email | String | Da | Elektronski naslov uporabnika. |
| name | String | Da | Ime uporabnika. |
| role | String | Da | Vloga uporabnika (user ali maintainer). |


### machines

| Atribut | Tip | Obvezen | Opis |
|---|---|---|---|
| id | String | Da | Identifikator naprave. |
| name | String | Da | Ime oziroma oznaka naprave. |
| type | String | Da | Vrsta naprave (washer ali dryer). |
| status | String | Da | Stanje naprave (available ali maintenance). |


### reservations

| Atribut | Tip | Obvezen | Opis |
|---|---|---|---|
| id | String | Da | Identifikator rezervacije. |
| userId | String | Da | Identifikator uporabnika, ki je ustvaril rezervacijo. |
| machineId | String | Da | Identifikator rezervirane naprave. |
| startTime | Timestamp | Da | Začetek rezervacije. |


### faultReports

| Atribut | Tip | Obvezen | Opis |
|---|---|---|---|
| id | String | Da | Identifikator prijave okvare. |
| userId | String | Da | Identifikator uporabnika, ki je prijavil okvaro. |
| machineId | String | Da | Identifikator naprave, na katero se okvara nanaša. |
| description | String | Da | Opis prijavljene težave. |
| createdAt | Timestamp | Da | Datum in čas prijave okvare. |
| status | String | Da | Stanje okvare (open ali resolved). |


**Hramba:** Podatki o uporabnikih, napravah, rezervacijah in prijavljenih okvarah se hranijo v Cloud Firestore. Firebase Authentication je glavni vir podatkov za avtentikacijo uporabnikov, Cloud Firestore pa je glavni vir podatkov za ostale podatke aplikacije. Aplikacija za svoje osnovno delovanje potrebuje internetno povezavo.

### Poslovna pravila

- Vsaka rezervacija traja natanko eno uro.
- Za isto napravo ni mogoče ustvariti dveh prekrivajočih se rezervacij.
- Naprave, ki je označena kot nedostopna, ni mogoče rezervirati.
- Za posamezno napravo je lahko hkrati odprta samo ena prijava okvare.
- Ko je prijava okvare odprta, uporabniki vidijo, da je naprava v okvari, in ne morejo oddati nove prijave za isto napravo.
- Ko vzdrževalec označi okvaro kot rešeno, je mogoče za napravo ponovno prijaviti novo okvaro.
---


## 7. Zunanji vmesniki

Aplikacija DomWash uporablja storitve Firebase za prijavo uporabnikov in shranjevanje podatkov. Z aplikacijo sta povezani storitvi Firebase Authentication in Cloud Firestore.

### 7.1 Firebase Authentication

| | |
|---|---|
| **Namen** | Registracija, prijava in preverjanje identitete uporabnikov. |
| **Dokumentacija** | https://firebase.google.com/docs/auth |
| **Avtentikacija** | E-poštni naslov in geslo. |
| **Omejitve** | Za uporabo je potrebna internetna povezava. |

Aplikacija uporablja Firebase Authentication za registracijo in prijavo uporabnikov. Po uspešni prijavi pridobi identifikator uporabnika (UID), ki se uporablja za povezovanje uporabnika z njegovimi podatki v Cloud Firestore.

**Napake:** Ob napačnih prijavnih podatkih ali nedosegljivi storitvi aplikacija prikaže ustrezno sporočilo o napaki.

### 7.2 Cloud Firestore

| | |
|---|---|
| **Namen** | Shranjevanje in pridobivanje podatkov o uporabnikih, napravah, rezervacijah in okvarah. |
| **Dokumentacija** | https://firebase.google.com/docs/firestore |
| **Avtentikacija** | Dostop se preverja s pravili Firestore Security Rules. |
| **Omejitve** | Za sinhronizacijo podatkov je potrebna internetna povezava. |

Cloud Firestore je glavna podatkovna baza aplikacije. Aplikacija uporablja zbirke users, machines, reservations in faultReports za shranjevanje podatkov.

**Napake:** Ob neuspešnem branju ali zapisovanju podatkov aplikacija prikaže obvestilo o napaki in uporabniku omogoči ponovni poskus.

### API-ji naprave

Aplikacija v trenutni različici ne uporablja posebnih API-jev naprave, kot so kamera, mikrofon ali lokacija, zato dodatna dovoljenja niso potrebna.
---

## 8. Dinamika

### 8.1 Prijava uporabnika

Diagram prikazuje postopek prijave uporabnika v aplikacijo DomWash prek storitve Firebase Authentication.

```mermaid
sequenceDiagram
    actor U as Uporabnik
    participant A as DomWash
    participant F as Firebase Authentication

    U->>A: Vnese e-pošto in geslo
    A->>F: Pošlje prijavne podatke
    alt Uspešna prijava
        F-->>A: Vrne podatke uporabnika
        A-->>U: Prikaže začetni zaslon
    else Neuspešna prijava
        F-->>A: Vrne napako
        A-->>U: Prikaže sporočilo o napaki
    end
```

### 8.2 Rezervacija termina

Diagram prikazuje postopek rezervacije naprave. Aplikacija pred ustvarjanjem rezervacije preveri, ali je naprava na voljo in ali izbrani termin še ni zaseden.

```mermaid
sequenceDiagram
    actor U as Uporabnik
    participant A as DomWash
    participant DB as Cloud Firestore

    U->>A: Izbere napravo in termin
    A->>DB: Preveri stanje naprave in rezervacije
    DB-->>A: Vrne podatke o razpoložljivosti

    alt Termin je prost in naprava je na voljo
        A->>DB: Ustvari rezervacijo
        DB-->>A: Potrdi shranjevanje
        A-->>U: Prikaže uspešno rezervacijo
    else Termin ni prost ali naprava ni na voljo
        A-->>U: Prikaže obvestilo o nedostopnosti
    end
```

### 8.3 Stanja: prijava okvare

Prijavljena okvara ima dve možni stanji. Ko uporabnik prijavi okvaro, se njeno stanje nastavi na odprto. Vzdrževalec jo po odpravi težave označi kot rešeno.

```mermaid
stateDiagram-v2
    [*] --> Odprta: Uporabnik prijavi okvaro
    Odprta --> Resena: Vzdrževalec odpravi okvaro
    Resena --> [*]
```

### 8.4 Algoritem: preverjanje razpoložljivosti termina

- **Vhod:** Identifikator naprave, začetni čas rezervacije in trajanje rezervacije (60 minut).
- **Izhod:** Informacija, ali je termin mogoče rezervirati.
- **Pravilo:**
    1. Preveri, ali je naprava na voljo.
    2. Preveri, ali za izbrano napravo že obstaja rezervacija, ki se časovno prekriva z izbranim terminom.
    3. Če naprava ni na voljo ali termin ni prost, rezervacijo zavrni.
    4. Če je naprava na voljo in termin prost, ustvari rezervacijo.
    5. Preverjanje in ustvarjanje rezervacije izvedi atomsko, da preprečiš dvojne rezervacije.
- **Robni primeri:** Dva uporabnika poskušata istočasno rezervirati isti termin; naprava je medtem označena kot nedostopna.
- **Primer:** Uporabnik želi rezervirati napravo od 10:00 do 11:00. Če za to napravo ni prekrivajoče se rezervacije in je naprava na voljo, se rezervacija ustvari.
---

## 9. Sledljivost

| Zgodba | Prioriteta | Zasloni | Preverjanje | Stanje |
|---|---|---|---|---|
| US-01 | Must | Prijava | Ročni test prijave in napačnih podatkov | Načrtovano |
| US-02 | Must | Začetni zaslon, seznam naprav | Ročni test prikaza naprav | Načrtovano |
| US-03 | Must | Podrobnosti naprave, termini | Ročni test prikaza prostih terminov | Načrtovano |
| US-04 | Must | Rezervacija termina | Ročni test rezervacije in dvojne rezervacije | Načrtovano |
| US-06 | Must | Moje rezervacije | Ročni test prikaza rezervacij | Načrtovano |
| US-07 | Must | Prijava okvare | Ročni test prijave okvare | Načrtovano |
| US-08 | Must | Seznam okvar | Ročni test pregleda okvar z računom vzdrževalca | Načrtovano |
| US-10 | Must | Upravljanje naprav | Ročni test spremembe razpoložljivosti | Načrtovano |
---

## 10. Zgodovina sprememb

| Različica | Datum | Spremembe |
|---|---|---|
| 0.1 | 25. 12. 2026 | Začetna različica funkcionalne specifikacije. Opredeljeni namen, uporabniki, funkcionalne in nefunkcionalne zahteve, arhitektura, podatkovni model in dinamika aplikacije. |

---

## Kontrolni seznam pred oddajo

‹Pred oddajo preverite in nato ta razdelek pobrišite.›

- [ ] Dokument je v repozitoriju kot `docs/SPECIFIKACIJA.md`, repozitorij je javen, `README.md` kaže nanj.
- [ ] Uvod ima vloge, obseg in seznam »izven obsega«.
- [ ] Vsaka zgodba ima oznako, del »da …«, prioriteto MoSCoW in vsaj dva scenarija Given / When / Then.
- [ ] Nefunkcionalne zahteve so merljive in vključujejo varnost, zasebnost in dovoljenja.
- [ ] Vsak zaslon ima skico in seznam zgodb, ki jih pokriva.
- [ ] Diagram konteksta C4 in diagram plasti aplikacije. Diagram vsebnikov, če ima aplikacija strežnik ali zunanje storitve.
- [ ] Podatkovni model (ER diagram ali shema dokumentov) in tabela atributov za vsako entiteto. Jasno je, kje so podatki shranjeni.
- [ ] Vsak zunanji API ima primer zahteve in odgovora ter opis napak. Lasten strežnik: `docs/openapi.yaml`.
- [ ] Vsaj en sekvenčni diagram, z oddaljenimi podatki vsaj dva. Diagram stanj za objekte s statusi, algoritmi z vhodom, izhodom, pravilom in primerom.
- [ ] Razdelki »(če velja)«, ki jih aplikacija nima, imajo en stavek, zakaj ne.
- [ ] Tabela sledljivosti je posodobljena s trenutnim stanjem aplikacije.
- [ ] Diagrami se na GitHubu pravilno izrišejo.