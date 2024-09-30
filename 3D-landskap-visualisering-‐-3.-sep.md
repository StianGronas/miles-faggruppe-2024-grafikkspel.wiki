
Inspirasjon:
- https://www.youtube.com/watch?v=AYU0vw6IyUY
- https://github.com/kristoffer-dyrkorn/landscapes

bygningsdata etc:
- https://www.openstreetmap.org/
- https://wiki.openstreetmap.org/wiki/Buildings
- https://sryhandiniputeri.medium.com/how-to-download-building-footprints-from-open-street-maps-osm-6abc189574f7
- https://tudelft3d.github.io/3dfier/building_footprints_from_openstreetmap.html

høgdedata etc:
- https://www.kartverket.no/api-og-data/terrengdata
- https://hoydedata.no/LaserInnsyn2/

powerpoint (litt gammal):
- https://docs.google.com/presentation/d/1KPwbmzWjm0LkSyMGOVLHgzx2gnukiTufn0lu8J1BVDA/edit?usp=sharing

## 0: Setup:
1. Installer [Node LTS](https://nodejs.org/en/download)
2. Installer [GDAL](https://gdal.org/download.html)
   1. Windows Binary (velg `gdal-3.9.1-1930-x64-core.msi`) https://www.gisinternals.com/query.html?content=filelist&file=release-1930-x64-gdal-3-9-1-mapserver-8-2-0.zip
3. Installer [QGIS](https://qgis.org/download/) (eller anna program som kan opne GeoTIFF, guiden bruker QGIS)
   1. Kun for å sjå koordinatane frå området ein vil ha ut
4. Installer [MeshLab](https://www.meshlab.net/) eller noko liknande (Windows har innebygd 3D viewer)
   1. For å opne .OBJ/.GLB filer
5. Opprette Community konto her: https://onegeo.co/maps/signup/community/
   1. For å laste ned bygningar (og evt. anna data)

## 1: Hente datasett

- **Velg område på maks 10000 x 10000**
  - Eit større kan fungere men er vanskelegare å rendre / prosessere

### 1.1 Best oppløysing (~1m)
Dette gir deg best oppløysing i det området du vil ha.

1. Gå til [Høydedata](https://hoydedata.no/LaserInnsyn2/) frå kartverket
2. Zoom inn til området du vil visualisere (eksempel som blir brukt - Sand, Suldal)
3. Meny -> Eksport
4. Velg "Lokal eksport" og så "Nasjonal Høydemodell"

[[/images/datasett_1.png]]

5. Under område velg eit av desse:
   1. Gjeldene kartutsnitt -> tar området som er synleg i vinduet (husk å zoome inn!)
   2. Rektangel -> velg eit område
   3. Hjørnekoordinater -> velg eit 10000 x 10000 (eller mindre) område (kvadrat)
      1. |xmin - xmax| = 10000
      2. |ymin - ymax| = 10000
      3. Gjer du dette kan du hoppe over QGIS steget seinare -> husk å notere koordinatane (x1 = xmin, y1 = ymin, x2 = xmax, y2 = ymax)

[[/images/datasett_2.png]]

6. Velg desse vala:
 - Produkt: DTM
 - Oppløsning: 1m (evt. 10m / 50m)
 - Koordinatsystem: UTM 33
 - Avansert:
   - Filformat: GeoTIFF
   - **Filoppdeling: Ingen oppdeling (VIKTIG!)**
   - Klipt til bestillingspolygon: Nei
     - Prøv Ja om du får problem

[[/images/datasett_3.png]]

7. Klargjør eksport
8. Skriv inn epost og eksporter
9. Du får epost etter ei stund med lenke (det står estimert tid i epost, men tar vanlegvis kun nokon minutt for eit mindre område - sjekk søppelpost)

### 1.2 God-best oppløysing (stor download)

Her kan du laste ned data over heile norge i 10m / 50m oppløysing. Evt. mindre deler i 1m oppløysing. **Dette er veldig store filer og tar fort 1+ time sjølv med god fart!**

1. Velg Meny -> Eksport
2. Velg "Landsdekkende"
3. Velg **UTM sone: 33**
4. Last ned DTM10 / DTM50 eller eit av DTM1 datasetta (**ikkje DOM**):

[[/images/datasett_4.png]]


### 1.3 Ok oppløysing (gammal data - enkel download)

Enkel download men lågare oppløysing og dette er data frå 2013 mens alternativa over er oppdatert ~juli 2024.

1. Gå til [Geonorge DTM10 Terrengmodell](https://kartkatalog.geonorge.no/metadata/dtm-10-terrengmodell-utm33/dddbb667-1303-4ac5-8640-7ec04c0e3918)
2. Trykk "Last ned"

[[/images/datasett_5.png]]

3. Trykk på "download-skya" og så "Til nedlastning"

[[/images/datasett_6.png]]

4. Under "Geografisk område" velg "Velg fra kartblad"

[[/images/datasett_7.png]]

5. Velg ei rute i kartet

[[/images/datasett_8.png]]

6. Velg TIFF format og fyll ut brukergruppe/formål og trykk "Last ned"

[[/images/datasett_9.png]]

## 2: Laste ned terreng/satelittfoto
**Om satelittfoto ikkje matcher datasettet du har lasta ned, velg eit nytt område som matcher ein av rutene frå satelittfoto**

1. Last ned satelittfoto - [Geonorge Satelittdata 2023](https://kartkatalog.geonorge.no/metadata/satellittdata-sentinel-2-skyfritt-opptak-norge-2023/88f9723d-ea74-4b64-8014-8b1f71bb82c8)
2. Sjå 1.3 over for korleis ein laster ned frå Geonorge

## 3: Finne bygninginfo
1. Opprette Community konto hjå ONEGEO om du ikkje har gjort det: https://onegeo.co/maps/signup/community/
2. Gå til [Maptiler](https://www.maptiler.com/google-maps-coordinates-tile-bounds-projection/) og naviger til området du har lasta ned
3. Zoom til level 15
4. Finn tile som er øverst til venstre i området du vil ha info om og skriv ned Google-verdiane (b_x1, b_y1).

[[/images/bygninger_1.png]]

5. Finn tile som er nedst til høgre og skriv ned Google-verdiane (b_x2, b_y2). Eks. `b_x1: 16952, b_y1: 9606 | b_x2: 16957, b_y2: 9610` på Sand.
   1. NB! Ikkje velg for stort område. Prøv ca. 5x5 til 10x10 (og evt. utvid ved behov)
   2. Tar det for lang tid å laste ned kan du prøve å redusere `await sleep(500);` i `osm_to_obj.mjs` fila.

[[/images/bygninger_2.png]]

## 4: Finne koordinater i QGIS
Om du allereie har koordinatane dine frå 1.1 og satelittfoto er i samme område kan du hoppe over dette.
- xmin = x1
- ymin = y1
- xmax = x2
- ymax = y2
---

1. Opne QGIS
2. Opne .tif fila du lasta ned i 1

[[/images/qgis_2.png]]

3. Du kan også opne opp satelittfoto og sjå om dei overlapper

[[/images/qgis_3.png]]

4. Ta musepeikaren over punktet øverst til venstre og skriv ned koordinatane (x1 y1)

[[/images/qgis_4.png]]

5. Ta musepeikaren over punktet nedst til høgre og skriv ned koordinatane (x2 y2)
6. Gjerne "runde av" til nærmaste 100/1000/10000 og prøv å få koordinatane til å danne eit kvadrat/rektangel på ca. 10000 x 10000

## 5: Kjør script
1. Last ned **Landscapes** mappa frå repoet: https://github.com/StianGronas/miles-faggruppe-2024-grafikkspel/tree/main/Landscapes
2. Kjør powershell-scriptet `process.ps1`
   1. Kjør fila frå mappa den ligg i
   2. Det burde fungere for Linux/Mac men du må kanskje redigere litt manuelt i den (fikse paths)
3. Følg instrukser og svar "y" på bygninger/glb spørsmål

## 6: Manuell prosess
Om script ikkje fungerer / du vil kun gjere deler av stega

### 6.1: Konvertere datasett til OBJ
1. Crop til det du er interessert i: `gdal_translate -projwin x1 y1 x2 y2 heightmap.tif heightmap_cropped.tif`
   1. Koordinater: x1 y1 = øverst til venstre, x2 y2 = nedst til høgre
   2. For meg: (1700 6630000 11700 6620000)
2. Kjør desse:
  ```
  cd landscapes
  cd preprocessing
  npm install
  ```
3. Konverter til OBJ (+ simplify mesh) `node simplify_mesh.mjs heightmap_cropped.tif mesh_deviation heightmap.obj`
   1. Endre `mesh_deviation` til kor nøye du vil at output skal vere. 0.5 er default, ved nøyaktig data er 1-2 lurt for å ikkje få for stor fil (prøv maks 100MB)
   2. Ved out of memory: `node --max-old-space-size=x` der x = MB
4. Opne fila og sjekke resultatet i ein viewer (eks. MeshLab)

### 6.2: Croppe og konvertere tekstur
1. Crop terreng til det du er interessert i: `gdal_translate -projwin x1 y1 x2 y2 image.tif image_cropped.tif`
   1. Bruk samme koordinater som når du croppa datasettet
2. Konverter til bilde: `gdal_translate image_cropped.tif texture.png` (må heite texture.png)
3. Du kan nå opne OBJ fila om texture.png ligg i samme mappa i ein viewer

### 5.3: Laste ned bygninger
1. Lag mappa **buildings** (`mkdir buildings`) inne i mappa **preprocessing**
2. Kjør `node get_buildings.mjs x1 y1 x2 y2 buildings/ osm_key`
   1. Bytt ut `osm_key` med ONEGEO key du fekk på epost
3. Finn geo koordinatane til hjørnet nedst til venstre (for meg: 1700 6620000)
   1. **x3 = x1**
   2. **y3 = y2**
4.  Kjør `node osm_to_obj.mjs x3 y3 heightmap.obj buildings/ buildings.obj`
    1.  Du kan redigere `await sleep(500)` om det tar for lang tid (til eks. 100-200ms?)

### 5.4: Pakke til GLB
1. `npx gltfpack -noq -i landscape.obj -o landscape.glb`
2. `npx gltfpack -noq -i buildings.obj -o buildings.glb`

## 7: Import og rendering

### Godot
1. Importer GLB filer (legg i undermappe på prosjektet evt. drag and drop)
2. Drag and drop meshes i scenen
3. Roter med -90 grader om x-aksen og skaler ned (eks. 0.1)

### ThreeJS
Sjekk ut [index.js](https://github.com/StianGronas/miles-faggruppe-2024-grafikkspel/blob/main/Landscapes/app/index.js) under app-mappa.


## 8: Ekstra

### Vegar

Sjå f. eks. [osm2streets](https://a-b-street.github.io/osm2streets/#1/0/0) der ein kan laste ned geojson (som ein må konvertere til polygon).

"3D kits":
- https://kenney.nl/assets/city-kit-roads
- https://kenney.nl/assets/3d-road-tiles
- https://kenney.nl/assets/racing-kit
  - CC0
- https://sketchfab.com/3d-models/roadsbridges-tileset-pack-558f2ea2ae7b4861b18eea228085674b
  - CC BY-SA 4.0

### Tre

3D modeller/billboards:
- https://sketchfab.com/3d-models/billboard-tree-pack-5636201ec3a241efbb33a67670a67340
- https://sketchfab.com/3d-models/trees-and-bush-pack-lowpoly-f2a25ee70df440c9ab03d57aba2dc3f2
- https://sketchfab.com/3d-models/lodbillboard-summer-trees-pack-d88d67f701c1438cbf5098ff27d4e1f2

Kan f. eks. gå igjennom teksturen og sjekke fargeverdi på eit lite område (eks. 10x10 px) og sjå om gjennomsnittet er "korrekt" farge og plassere ut eit tre der.

### Tekstur på bygninger
???

---

Mine koordinater:
øverst til venstre
x1 1700
y1 6630000

nedst til høgre
x2 11700
y2 6620000

nedst til venstre
x3 1700
y3 6620000


# Koordinater andre byar (10k^2):
Brukte DTM10 settet over heile Noreg.

## Haugesund (ikkje sentrum men meir aust så raglamyr++)
x1: -50250
y1: 6630000

x2: -40250
y2: 6620000

## Oslo (kutter av ein del av sentrum)
x1: 259000
y1: 6659750

x2: 269000
y2: 6649750

## Stavanger - TODO

## Rennesøy? - TODO