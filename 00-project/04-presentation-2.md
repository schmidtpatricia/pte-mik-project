---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- 5xl -->
# League of Legends mérkőzés-adattárház


Szerző: Schmidt Patrícia  
Neptun: VO0FT2  
Témavezető: Lénárt Anett  
Projektazonosító: 2026-LA-02

---

## A specifikáció összefoglalása

| Probléma | Felhasználók |
|---|---|
| 24 órás API ablak, rate limit (429) · nyers JSON → tiszta adattárház | Adatgyűjtő kliens · Elemző / játékos · Adatbázis-adminisztrátor |

| Hatókör |
|---|
| Aszinkron letöltés · Staging · ETL · SCD · Dashboard |

---

## Fő felhasználói utak és követelmények

**Kötelező:**
- Aszinkron letöltés · rate limit · Staging
- Idempotencia · SCD · dimenziós séma · dashboard




**Ajánlott:** 
- Patch szűrő · reszponzív felület

---

## Kezdeti technikai javaslat







```mermaid
flowchart LR
    A(("Riot API<br/>JSON, 24h")) --> B["Adatgyűjtő<br/>aszinkron"]
    B --> C[("Staging<br/>MS SQL")]
    C -->|ETL| D[("Adattárház<br/>csillag séma")]
    D --> E["Backend API<br/>csak olvasás"]
    E --> F(("Dashboard<br/>SPA"))

    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef app fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef db fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    class A,F ext
    class B,E app
    class C,D db
```

---

### Technológiai irány

| Terület | Technológia | 
|---|---|
| Adatgyűjtő + backend | TypeScript |
| Adatbázis | Microsoft SQL Server |
| Transzformáció | ETL |
| Frontend | TypeScript SPA (React, Vue vagy Angular) |
| Telepítés | Docker |

---

### Tervezési döntések

| Terület | Döntés | Indok |
|---|---|---|
| Séma | Csillag | Kevesebb join, gyorsabb lekérdezés |
| Transzformáció | ETL | Egységes, jól tesztelhető és kontrollált feldolgozás a backendben |

---

### Tesztelési stratégia

| Mit | Ellenőrzés |
|---|---|
| Rate limit | 429 → `Retry-After` kivárása |
| Idempotencia | Ugyanaz a Match ID 2x → 1 sor |
| SCD | Névváltás → régi sor lezárva |
| Konzisztencia | Hiba → Rollback |
| Teljesítmény | Execution Plan, indexelés előtt/után |
| Dashboard | Network panel, válaszidő |

---

## A 2. félév megvalósítási terve

| Időszak | Mérföldkő |
|---|---|
| 1–3. hét | Aszinkron kliens + Staging réteg
| 4–6. hét | Dimenziós modell + ETL prototípus
| 7–8. hét | 24 órás éles gyűjtés
| 9–11. hét | Backend API + dashboard
| 12–14. hét | Indexelés, mérések, reszponzív felület

---

## Nyitott kockázatok és következő lépések

### Kockázatok
- Kevés adat gyűlik össze 24 óra alatt
- ETL túlzottan leterheli a lokális gépet
- Lassú dashboard

### Következő lépések
- Egyeztetés a témavezetővel
- Visszajelzések beépítése
- Aszinkron kliens + Staging prototípus
