# Edzésösszesítő – adatbetöltő oldal

Ez az oldal a TrainingPeaks **Workout Summary** CSV-exportjaiból elkészíti a kitöltött havi elnökségi összesítő Excel-fájlt.

**Beviteli oldal címe:** https://vigyori01.github.io/edzesosszesito/

## Tartalom

| Fájl | Szerep |
|---|---|
| `index.html` | A beviteli oldal |
| `Edzesosszesito_sablon.xlsx` | Üres Excel-sablon (riport, képletek, színezés, útmutató). Ebbe kerülnek az adatok. |
| `jszip.min.js` | Az Excel-fájl írásához használt függvénytár (JSZip 3.10.1, MIT-licenc) |

A tárolóban **nincs versenyzői adat**. A CSV-ket az oldal a felhasználó böngészőjében dolgozza fel, és nem tölti fel őket sehová.

## Közzététel GitHub Pages-en (egyszeri beállítás)

1. A tároló (`vigyori01/edzesosszesito`) már létezik. Az ingyenes GitHub Pages-hez **nyilvános** tároló kell. Ez rendben van, mert csak az oldal és az üres sablon kerül bele.
2. A fájlok már fel vannak töltve a tároló gyökerébe.
3. **Settings → Pages → Build and deployment**: a Source legyen *Deploy from a branch*, a Branch *main*, a mappa */ (root)*, majd **Save**.
4. Kb. 1 perc múlva az oldal elérhető a fenti címen.

## Használat (havonta)

1. TrainingPeaks coach fiók → versenyző → **Settings → Export Data → Workout Summary** → időszak → Export. Versenyzőnként egy CSV, a fájl neve legyen a versenyző neve (pl. `Kovacs_Bence.csv`).
2. Nyisd meg a beviteli oldalt, és húzd rá az összes CSV-t.
3. Ellenőrizd a neveket és a hónapokat, nézd meg az előnézetet, majd kattints az **Excel letöltése** gombra.
4. Nyisd meg a letöltött `Edzesosszesito_ÉÉÉÉ-HH.xlsx` fájlt. A *Havi összesítő* lap a riport, a B2 cellában lehet hónapot váltani. Nyomtatáskor vagy PDF-be mentéskor egy A4-es oldalra fér.

## Sablon módosítása

Ha a sablont módosítod (pl. más színezés, új oszlop), csak a fájlt kell lecserélni a tárolóban, ugyanezen a néven. A következő feltételeknek továbbra is teljesülniük kell:
- maradjanak meg az `Adatok`, `Versenyzők` és `Havi összesítő` nevű lapok;
- az `Adatok` lapon A–E oszlop: Versenyző, WorkoutDay, WorkoutType, Title, TimeTotalInHours (a 2. sortól);
- az `Adatok` lap A–E celláinak a 2–10 001. sorban létezniük kell (formázott üres cellaként), különben az oldal nem tud beléjük írni.
