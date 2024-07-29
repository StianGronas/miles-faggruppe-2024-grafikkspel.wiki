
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

powerpoint (TODO):
- https://docs.google.com/presentation/d/1KPwbmzWjm0LkSyMGOVLHgzx2gnukiTufn0lu8J1BVDA/edit?usp=sharing

## 0: Setup:
1. Installer [Node LTS](https://nodejs.org/en/download)
2. Installer [GDAL](https://gdal.org/download.html)
   1. Windows Binary (velg `gdal-3.9.1-1930-x64-core.msi`) https://www.gisinternals.com/query.html?content=filelist&file=release-1930-x64-gdal-3-9-1-mapserver-8-2-0.zip
3. Installer [QGIS](https://qgis.org/download/) (eller anna program som kan opne GeoTIFF)
   1. Kun for å sjå koordinatane frå området ein vil ha ut
4. Installer [MeshLab](https://www.meshlab.net/) eller noko liknande (Windows har innebygd 3D viewer)
   1. For å opne .OBJ/.GLB filer
5. Opprette Community konto her: https://onegeo.co/maps/signup/community/
   1. For å laste ned bygningar (og evt. anna data)

## 1: Hente datasett
1. https://hoydedata.no/LaserInnsyn2/
2. Meny -> Eksport
3. Velg desse vala:
 - Nasjonal Høydemodell
 - Område (velg etter behov men f. eks. kartutsnitt / rektangel / koordinater)
 - Produkt: DTM
 - Oppløsning: 1m
 - Koordinatsystem: UTM 33
 - Avansert:
   - Filformat: GeoTIFF
   - Filoppdeling: Ingen oppdeling
   - Klipt til bestillingspolygon: Nei
4. Klargjør eksport
5. Skriv inn epost og eksporter
6. Du får epost etter ei stund med lenke (det står estimert tid i epost, men tar vanlegvis kun nokon minutt - sjekk søppelpost)
   
Eksempel:
  ![Hoydedata](/bilder/hoydedata.jpeg)

### Alternativt:
1. Alt. 1 Høgdedata:
   1. Eksport -> Landsdekkende -> DTM10 18GB
2. Alt. 2 Terrengmodell kartkatalog:
   1. https://kartkatalog.geonorge.no/metadata/dtm-10-terrengmodell-utm33/dddbb667-1303-4ac5-8640-7ec04c0e3918
   2. Til nedlastning
   3. Velg område + UTM 33 + TIFF format
   4. Last ned / send på epost

## 2: Konvertere datasett til OBJ
1. Crop til det du er interessert i: `gdal_translate -projwin x1 y1 x2 y2 input.tif landscape.tif`
   1. Koordinater: x1 y1 = øverst til venstre, x2 y2 = nedst til høgre
   2. Kan opne tif-fila i f. eks. QGIS for å sjå koordinatene
   3. For meg: (1700 6630000 11700 6620000)
   4. 10000 x 10000 kan vere ok startpunkt?
2. Kjør `git clone git@github.com:kristoffer-dyrkorn/landscapes.git` i ei mappe
3. Kjør desse:
  ```
  cd landscapes
  cd preprocessing
  npm install
  ```
1. Konverter til OBJ (+ simplify mesh) `node simplify_mesh.mjs landscape.tif landscape.obj`
   1. Rediger 0.5 verdien i `tin.run(0.5);` til ~1-2m om .OBJ fila blir meir enn 100MB / veldig treig å opne
   2. Ved out of memory: `node --max-old-space-size=x` der x = MB + bytt ut writeFileSync string concatenation med appendFileSync:
   ```
   fs.writeFileSync(
    outputFile,
    header
   );
   fs.appendFileSync(
     outputFile,
     objVertices
   );
   fs.appendFileSync(
     outputFile,
     uvCoordinates
   );
   fs.appendFileSync(
     outputFile,
     objIndices
   );
   ```
2. Opne fila og sjekke resultatet i ein viewer (eks. MeshLab)

## 3: Terrengtekstur
1. Last ned satelittfoto: eks. [Kartkatalogen](https://kartkatalog.geonorge.no/metadata/satellittdata-sentinel-2-skyfritt-opptak-norge-2023/88f9723d-ea74-4b64-8014-8b1f71bb82c8)
   1. Velg rute(r) i kartet
2. Crop til det du er interessert i: `gdal_translate -projwin x1 y1 x2 y2 input.tif texture.tif`
   1. Bruk samme koordinater som når du croppa datasettet
3. Konverter til bilde: `gdal_translate texture.tif texture.png` (må heite texture.png)
4. Du kan nå opne OBJ fila om texture.png ligg i samme mappa i ein viewer (eks. med VSCode plugin)

## 4: Bygninger
1. [Maptiler](https://www.maptiler.com/google-maps-coordinates-tile-bounds-projection/)
2. Zoom til level 15
3. Finn tile som er øverst til venstre i området du vil ha info om. Og file som er nedst til høgre. Skriv ned koordinater på desse to (google sine), eks. `x1: 16952 y1: 9606 - x2: 16957, y2: 9610` på Sand.
4. Lag mappa buildings (`mkdir buildings`)
5. Lag community account: https://onegeo.co/maps/signup/community/
6. Lagre key du får på epost
7. Rediger `get_buildings.mjs` -> erstatt `anonymous` på linje 21 med keyen du fekk på epost.
8. Kjør `node get_buildings.mjs x1 y1 x2 y2 buildings/`
9. Finn geo koordinatane til hjørnet nedst til venstre (for meg: 1700 6620000)
10. Kjør `node osm_to_obj.mjs x3 y3 bergen.obj buildings/ buildings.obj`

## 5: Pakke til GLB
1. `npx gltfpack -noq -i landscape.obj -o landscape.glb`
2. `npx gltfpack -noq -i buildings.obj -o buildings.glb`

## 6: Import og rendering

### Godot
1. Importer GLB filer (legg i undermappe på prosjektet evt. drag and drop)
2. Drag and drop meshes i scenen
3. Roter med -90 grader om x-aksen og skaler ned (eks. 0.1)

### ThreeJS
Sjekk ut [index.js](https://github.com/kristoffer-dyrkorn/landscapes/blob/main/app/index.js) under app-mappa i Kristoffer sitt prosjekt.

Eventuelt:



Mine:
øverst til venstre
x1 1700
y1 6630000

nedst til høgre
x2 11700
y2 6620000

nedst til venstre
x3 1700
y3 6620000