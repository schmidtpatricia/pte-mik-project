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

## Probléma

- Az elemzők és játékosok nehezen látják, mi működik az aktuális metában
- Nincs egy helyen, szabadon szűrhető statisztika
- Nehéz követni, hogyan változik a meta patchről patchre

---

## Célfelhasználók

| Szereplő | Mit szeretne | Hozzáférés |
| --- | --- | --- |
| Elemző / Játékos | Statisztikák böngészése, szűrése | Csak olvasás |
| Adatbázis-adminisztrátor | Friss, hibátlan adatok az adattárházban | Teljes hozzáférés |
| Adatgyűjtő kliens (rendszer) | Meccsadatok automatikus betöltése | Adatok írása az adatbázisba |

---

## Tervezett hatókör

Benne van
- Adat: Riot Games API, 24 órás gyűjtés (Ranked Solo/Duo)
- Statisztikák (győzelmi arány, átlagos sebzés)
- Többszempontú szűrés
- Diagramok és toplisták
- Reszponzív webes felület

Nincs benne
- Élő mérkőzések valós idejű követése
- Mérkőzéskimenetelt jósló modellek
- Regisztráció, asztali app, más Riot játékok

---

## Kezdeti felhasználói utak

Elemző / Játékos
- Megnyitja az oldalt (regisztráció nélkül) → beállítja a szűrőket → látja a toplistát és a diagramokat

Adminisztrátor
- Elindítja a gyűjtést → ellenőrzi a betöltés állapotát → az új adat megjelenik a dashboardon

```mermaid
flowchart LR
  A[Oldal megnyitása] --> B[Szűrők beállítása]
  B --> C[Toplista]
  C --> D[Részletes diagram]
```

---

## Következő lépések

1. Felhasználói felület vázlatai
2. Logikai adatmodell
3. Adatgyűjtés és adattárház prototípus
4. Dashboard fejlesztése
5. Tesztelés