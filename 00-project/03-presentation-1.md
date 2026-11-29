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

<!-- 2xl -->
[prmd.atom-forge.eu/docs](https://prmd.atom-forge.eu/docs)

---

## Probléma

- **Hatalmas, de nyersen átláthatatlan adatmennyiség:** a Riot API mérkőzésenként összetett, beágyazott JSON-t ad
- **Hiányzó, adatvezérelt kép a valós kompetitív metáról** (hősök, patchek, tierek)
- **Historikus, többdimenziós elemzés igénye:** ehhez tisztított, dimenzionális adattárház kell

---

## Célfelhasználók

| Szereplő | Fő igény | Hozzáférés |
| --- | --- | --- |
| **Elemző / Játékos** | Kompetitív e-sport statisztikák vizuális böngészése | Csak olvasási jog |
| **Adatbázis-adminisztrátor** | Adattárház és ETL/ELT folyamatok menedzselése | Teljes hozzáférés |
| **Adatgyűjtő kliens (Rendszer)** | Automatizált adatgyűjtés a Riot API-ból | Staging réteg írási jog |

---

## Tervezett hatókör

**Benne van a hatókörben:**
- **Aszinkron adatgyűjtés és Staging réteg** (24 órás API ablak, Rate Limit kezelés)
- **Dimenzionális adattárház** (Csillag- vs. Hópehelyséma, hősök + régiók)
- **Adattisztítás és historizálás** (ETL/ELT, duplikációszűrés, SCD)
- **Analitikai SQL és optimalizálás** (10+ komplex lekérdezés, Execution Plan, indexelés)
- **Webes analitikai Dashboard** (reszponzív SPA, grafikonok, szűrők)

**Nincs benne a hatókörben:**
- Élő mérkőzések valós idejű feldolgozása
- Mérkőzéskimenetelt jósló gépi tanulási modellek
- Felhasználói regisztráció, asztali app, egyéb Riot játékok

---

## Kezdeti felhasználói utak

**1. Elemző / Játékos útja (webes felület):**
- Azonnali elérés regisztráció nélkül $\rightarrow$ Szűrés (Patch, Tier, Játékos) $\rightarrow$ Dinamikus diagramok és toplisták

**2. Adatbetöltési folyamat (Kliens / Adminisztrátor):**
- 24 órás aszinkron letöltés (Rate Limit figyelés) $\rightarrow$ Staging tárolás $\rightarrow$ ETL/ELT tisztítás és SCD betöltés

```mermaid
flowchart LR
  R[Riot Games API] -- "1. Nyers JSON (24h)" --> ST[(Staging réteg)]
  ST -- "2. ETL/ELT és SCD" --> DWH[(Dimenzionális Adattárház)]
  DWH -- "3. Optimalizált SQL" --> UI[Webes Dashboard]
```

---

## Következő lépések

1. **Logikai adatmodell tervezése** (tény- és dimenziótáblák)
2. **Aszinkron adatgyűjtő kliens** (rate limit kezeléssel)
3. **Adattárház és ETL/ELT prototípus** (összehasonlító mérés)
4. **Analitikai SQL és optimalizálás** (Execution Plan, indexelés)
5. **Webes Dashboard fejlesztése** (patch és tier szűrők)

---
