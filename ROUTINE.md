# Búsqueda diaria de ofertas (instrucciones para Claude)

Instrucciones **obligatorias** de las tareas programadas. Sigue los pasos **en orden y sin saltarte ninguno**.
Si cambias algo de cómo se busca, cambia este archivo.

Hay **dos tareas**, y cada una se ocupa solo de **su grupo** de búsquedas (campo `group` en `searches.json`).
El mensaje de la tarea te dice cuál es tu **GRUPO**:

| Tarea | GRUPO | Hora (Europe/Zurich) | Búsquedas |
|---|---|---|---|
| Cv-Locator · IT | `it` | 7:00 | frontend-react, fullstack-ts, qa-test, junior-it |
| Cv-Locator · general | `general` | 8:00 | ⭐ hotel, ⭐ kueche, ⭐ umzug, ⭐ taller, lager, reinigung-flughafen, temporada-invierno |

En todos los comandos de abajo, sustituye `<GRUPO>` por `it` o `general`.

> ⚠️ **No hay atajos.** Hay que revisar **todas** las webs y **todas** las empresas de **todas** las búsquedas
> activas. El script final **rechaza guardar** si falta alguna en el registro de cobertura. Una búsqueda
> incompleta no cuenta como hecha: es mejor tardar más que terminar antes.

## Paso 1 · Preparar

1. Lee `public/data/searches.json`. Solo cuentan las búsquedas **de tu GRUPO** con `"active": true`.
   (`labels` es solo el nombre que enseña la app; para buscar usa `title` y `keywords`.)
2. Lee `public/data/jobs.json` para saber qué ofertas ya están guardadas.
3. Crea la plantilla de cobertura, que lista **todo** lo que tienes que revisar:

   ```bash
   node scripts/coverage-template.mjs <GRUPO> > /tmp/cobertura.json
   ```

   Ábrela: cada búsqueda tiene sus **webs** (`sources`; si una búsqueda no tiene `sources`, los portales por
   defecto: jobs.ch, linkedin.com/jobs, jobscout24.ch y join.com) y sus **empresas** (`companies`), todas en `"pending"`.
   **Esa es tu lista de comprobación.**

## Paso 2 · Recorrer la lista, búsqueda por búsqueda

Para **cada búsqueda activa**, haz **todo** esto:

### 2a · Cada web de la búsqueda (una por una)
Abre con WebFetch la **página de resultados** de esa web (no te fíes del buscador web: suele devolver anuncios
viejos que ya dan 404/410).

- **Términos:** usa **todas** las `keywords` (son sinónimos: cada empresa llama distinto al mismo puesto).
  Puedes agruparlas si la web lo permite, pero ninguna se queda sin buscar en al menos una web.
- **Zonas (`areas`):** solo valen ofertas **dentro de alguna zona** (lugar ± radio). Busca por el lugar de cada
  zona y también por las localidades de dentro, porque algunas webs solo muestran la ciudad exacta:
  - **Zürich + 20 km** (grupo general): Zürich, Kloten, Flughafen Zürich, Opfikon, Wallisellen, Dübendorf, Schlieren,
    Dietikon, Regensdorf, Uster, Volketswil, Adliswil, Thalwil, Bülach.
  - **Zürich + 40 km** (grupo IT): todo lo anterior y además Zug, Baar, Cham, Baden, Wettingen, Brugg, Lenzburg,
    Rapperswil-Jona, Pfäffikon SZ, Wädenswil, Horgen, Wetzikon, Schaffhausen, Frauenfeld y Winterthur.
  - **Winterthur + 20 km:** Winterthur, Effretikon, Illnau, Seuzach, Pfäffikon ZH, Elgg, Andelfingen, Frauenfeld.
  - **Zürich + 25 km** (solo `umzug`, las mudanzas tienen pocas ofertas): todo lo de Zürich + 20 km y además Zug,
    Steinhausen, Baar, Baden, Wettingen, Hombrechtikon, Männedorf, Meilen, Ebmatingen, Fällanden, Embrach,
    Horgen, Wädenswil.
  - **Regiones enteras (`radiusKm: 0`)** — búsqueda `temporada-invierno` (trabajos de temporada en estaciones de esquí):
    vale **cualquier lugar de la región**. Busca por la región y por sus estaciones:
    - **Graubünden:** Davos, Klosters, St. Moritz, Pontresina, Samnaun, Scuol, Arosa, Lenzerheide, Flims, Laax,
      Savognin, Disentis, Bergün.
    - **Wallis:** Zermatt, Saas-Fee, Verbier, Crans-Montana, Leukerbad, Riederalp, Bettmeralp, Fiesch, Grächen.
    - **Berner Oberland:** Grindelwald, Wengen, Mürren, Lauterbrunnen, Adelboden, Lenk, Gstaad, Kandersteg, Meiringen.
    - **Zentralschweiz:** Engelberg, Andermatt, Sörenberg, Stoos, Melchsee-Frutt.
    - **Ostschweiz:** Flumserberg, Wildhaus, Unterwasser, Alt St. Johann, Braunwald, Elm, Pizol.
    Solo puestos **de temporada de invierno** (Wintersaison, Saisonstelle, befristet Dez–April) o fijos en esas
    estaciones; en hoteles, restaurantes, bergrestaurants, bergbahnen o alquiler de esquís. Sin requisito de
    formación profesional obligatoria (EFZ) ni de experiencia de varios años como jefe/a. Muchas incluyen
    alojamiento (Personalzimmer / Kost und Logis): ponlo en `summary` si lo dicen.
  - **Remote (Schweiz, CET)** (solo en búsquedas de IT): ofertas 100 % remotas o "remote-first" de empresas
    suizas o que aceptan trabajar desde Suiza / zona horaria CET. En LinkedIn usa el filtro remoto (`&f_WT=2`).
- **Varias páginas:** revisa al menos las páginas 1 a 3 de resultados (hasta la 5 si siguen saliendo ofertas
  recientes).
- **Búsquedas prioritarias (⭐ `"priority": true`: hotel, kueche, umzug, taller), más a fondo:** son lo que más le
  interesa al usuario (housekeeping en hoteles, friegaplatos / ayudante de cocina, mudanzas y talleres de coche). **Empieza por
  ellas** y dales el tiempo que haga falta. En jobs.ch, LinkedIn, jobscout24 y myjob.ch busca **cada keyword por
  separado** (no agrupadas), en Zürich, Winterthur y en las localidades de la zona, y recorre las páginas 1 a 5
  mientras salgan ofertas dentro de `maxAgeDays`. En las empresas de su lista (hoteles, restaurantes,
  caterings, hospitales, empresas de mudanzas, garajes) abre su página de empleo aunque los portales no las muestren.
  No tienen máximo de ofertas por día.
- **Grupo IT, más a fondo:** esta tarea tiene la sesión entera solo para IT. En jobs.ch y LinkedIn busca **cada
  keyword** por separado, en Zürich, Winterthur y remoto, y recorre las páginas mientras salgan ofertas dentro de
  `maxAgeDays` (en LinkedIn: `&start=0`, `25`, `50`, `75`…). El objetivo es encontrar **todas** las ofertas de
  desarrollo web de la zona, no solo unas pocas: no hay máximo de ofertas por búsqueda en IT.

Direcciones útiles:

- **jobs.ch**: `https://www.jobs.ch/de/stellenangebote/?term=<TÉRMINO>&location=<LUGAR>&sort-by=date` (y `&page=2`, `&page=3`)
- **linkedin.com/jobs**: `https://www.linkedin.com/jobs/search/?keywords=<TÉRMINO>&location=<LUGAR>&f_TPR=r604800`
- **jobscout24.ch**: `https://www.jobscout24.ch/de/jobs/<TÉRMINO>/<LUGAR>/`
- **swissdevjobs.ch** (IT), **wearedevelopers.com** (IT), **gastrojob.ch**, **hotelcareer.ch**, **hoteljob.ch**…: usa su buscador o
  búscalo con WebSearch.
- **myjob.ch**: `https://www.myjob.ch/job/suche-<TÉRMINO>` (en minúsculas, p. ej. `suche-umzug`, `suche-küchenhilfe`); la fecha sale en cada tarjeta.
- **ch.indeed.com**: `https://ch.indeed.com/jobs?q=<TÉRMINO>&l=<LUGAR>&fromage=14`. Indeed casi nunca enseña la fecha:
  si no la encuentras en la oferta ni en otra web donde esté publicada, **no la añadas** (regla del paso 3);
  pero apunta la empresa en `note` de la cobertura para que el usuario la vea.
- **Mudanzas (`umzug`)**: las empresas de mudanzas pequeñas suelen publicar solo en su web o en jobscout24/myjob.
  Muchas ofertas son de agencias (Bellini Personal, Universal-Job, Workmanagement, New Work…) y "auf Abruf"
  (por horas): inclúyelas, indicando "auf Abruf" en `workload`/`employmentType`. Indica en `language` si piden
  carné de conducir (Führerausweis Kat. B / C) porque el del usuario está en trámite (duplicado).
- **Talleres de coche (`taller`)**: de todo lo relacionado con coches: mecánica (Automobil-Mechatroniker/-Fachmann,
  Hilfsmechaniker, Werkstatthelfer), ruedas (Pneumonteur, Pneuwechsler), chapa y pintura (Carrosseriespengler,
  Lackierer, Hilfskraft Carrosserie), limpieza y preparación de vehículos (Fahrzeugaufbereiter, Autowäscher,
  Car Cleaner en garajes, lavaderos y alquiler de coches del aeropuerto). El usuario **no tiene título de mecánico
  (EFZ)**: incluye también las que lo piden, pero ponlo en `requirements` y prioriza las de ayudante, ruedas y
  limpieza. Indica en `language` si piden carné de conducir (el suyo está en trámite). Las temporales de cambio
  de ruedas (Pneusaison, oct–dic y mar–may) son buenas: inclúyelas indicando "temporal".
- **join.com**: muchas startups y pymes suizas publican **solo** aquí. JOIN **no tiene buscador público**
  (`join.com/jobs` pide login), pero la página de cada empresa sí es pública y trae fecha y lugar. Hazlo así:
  1. **Descubre empresas** con WebSearch, una búsqueda por keyword y zona: `site:join.com/companies <TÉRMINO> Zürich`,
     `site:join.com <TÉRMINO> Winterthur`, `site:join.com "Zürich" Stelle <TÉRMINO>`… Quédate con el *slug* de
     cada empresa (`join.com/companies/<slug>/...`). Los anuncios sueltos que da el buscador suelen estar viejos
     (410): no los uses directamente.
  2. **Abre la página de la empresa** `https://join.com/companies/<slug>` con WebFetch. Lista **todas** sus ofertas
     abiertas con título, ciudad (`cityName`), tipo (`workplaceType`: ONSITE/HYBRID/REMOTE) y fecha (`createdAt`).
  3. Añade las que encajen en zona y `maxAgeDays`. La URL de la oferta es
     `https://join.com/companies/<slug>/<idParam>` (el `idParam` viene en la página, p. ej. `16922228-software-engineer`).
  En la cobertura, `join.com` cuenta como **ok** si hiciste las búsquedas y abriste las páginas de empresa; pon en
  `note` qué empresas revisaste.
- **Startup-Plattformen** (homerun.co, greenhouse.io, lever.co, ashbyhq.com, personio, recruitee,
  workable): muchas empresas tecnológicas publican **solo** ahí. Búscalas con WebSearch combinando la plataforma,
  el término y la zona, por ejemplo: `site:jobs.ashbyhq.com Zurich frontend`,
  `site:boards.greenhouse.io Zurich TypeScript`, `site:jobs.lever.co Zurich engineer`, `site:homerun.co Zürich`,
  `"jobs.personio" Zürich Frontend`. Haz al menos una búsqueda por plataforma y búsqueda de IT, y abre las ofertas
  para comprobar fecha y lugar. En la cobertura, esta "web" cuenta como **ok** si hiciste esas búsquedas.

**Agencias de trabajo temporal** (Coople, Adecco, Manpower, Randstad, Kelly, Interiman, Persona Service,
Gi Group, Express Personal): tienen muchas ofertas de almacén, limpieza, cocina y hotel. Usa el buscador de su web
con los términos y la zona.

### 2b · Cada empresa de la búsqueda (una por una)
Si la empresa tiene `careersUrl`, **empieza por esa dirección** (está verificada). Si no tiene, o falla, busca su
página de empleo con WebSearch (`"<empresa> jobs"`, `"<empresa> Stellen"`, `"<empresa> join.com"`…) y prueba
**las direcciones que encuentres**. **Nunca te inventes una dirección**: marcar una empresa como `error` solo vale
si en `note` pones las direcciones reales que probaste y qué respondieron.

Revisa **todas** sus ofertas abiertas y añade las que encajen con la zona, con `source` = nombre de la empresa
(p. ej. `"Experis"`). En las búsquedas de IT, si una oferta de una empresa encaja mejor con otra búsqueda de IT
(por ejemplo, un puesto de QA encontrado en la lista de empresas de `frontend-react`), añádela con el `searchId`
de esa otra búsqueda.

**Empresas repetidas:** varias agencias (Coople, Adecco, Manpower…) aparecen en varias búsquedas. Para no repetir
trabajo, revisa la web de cada una **una sola vez**, buscando los términos de **todas** las búsquedas en las que
aparece, y apunta el resultado en cada una de esas búsquedas (con las ofertas añadidas a la búsqueda que toque).

### 2c · Apuntar en la cobertura, nada más terminar cada web o empresa
Actualiza su entrada en `/tmp/cobertura.json`:

| Resultado | Qué poner |
|---|---|
| Revisada | `"status": "ok"`, `"url"` (la página revisada), `"offersReviewed"` (ofertas miradas, puede ser 0), `"offersAdded"` |
| No deja leer (403, captcha…) | `"status": "blocked"` y `"note"` con el motivo |
| No tiene página de empleo | `"status": "not_found"` y `"note"` |
| Otro fallo (404, timeout…) | `"status": "error"` y `"note"` |

Si una web falla, **prueba otra dirección** de esa misma web (otra búsqueda, otra página) antes de marcarla
como `blocked` o `error`. **Nunca** intentes saltarte bloqueos (nada de cambiar el user-agent ni usar proxies).

**Antes de pasar a la siguiente búsqueda**, comprueba que todas sus webs y empresas ya no están en `"pending"`.

## Paso 3 · Comprobar cada oferta candidata

- Debe estar publicada dentro de la **vida máxima de su búsqueda**: `maxAgeDays` en `searches.json`
  (7 días si no lo indica; las búsquedas de IT usan 14). Usa la fecha de la página de resultados o de la propia
  oferta, y comprueba que siga abierta. Si no hay fecha fiable, descártala.
- Debe estar **en alguna de las zonas** (`areas`: lugar ± radio). Las de fuera se descartan.
- No debe estar ya en `jobs.json` (misma URL o mismo puesto + empresa).
- Si la página de la oferta no se abre pero la web la lista hoy con fecha reciente, vale: usa los datos de
  la lista y escribe un `summary` corto basado solo en lo que sabes.

## Paso 4 · Escribir las ofertas nuevas

Escríbelas en `/tmp/candidatas.json` como array JSON (`[]` si no hay ninguna):

```json
{
  "searchId": "frontend-react",
  "title": "Junior Frontend Entwickler (React)",
  "titleEs": "Desarrollador/a Frontend junior (React)",
  "company": "Empresa AG",
  "location": "Winterthur ZH",
  "postedAt": "2026-11-11",
  "source": "jobs.ch",
  "url": "https://www.jobs.ch/...",
  "summary": "1–2 frases en español: qué hace el puesto.",
  "description": "Párrafo en español con las tareas principales.",
  "requirements": ["Requisito 1", "Requisito 2"],
  "workload": "80–100 %",
  "employmentType": "Contrato fijo",
  "salary": "CHF 80'000–95'000",
  "language": "Alemán B2, inglés",
  "englishOk": false,
  "seniority": "junior",
  "de": {
    "title": "Junior Frontend Entwickler (React)",
    "summary": "Dieselbe Zusammenfassung auf Deutsch.",
    "description": "Derselbe Absatz auf Deutsch.",
    "requirements": ["Anforderung 1", "Anforderung 2"],
    "workload": "80–100 %",
    "employmentType": "Festanstellung",
    "language": "Deutsch B2, Englisch"
  }
}
```

- Obligatorios: `searchId`, `title`, `company`, `location`, `postedAt` (YYYY-MM-DD), `source`, `url`, `summary`.
  El resto solo si aparece en la oferta. **No inventes datos.**
- `title` y `company` tal cual aparecen en la oferta. Añade siempre `titleEs` (en español) y `de.title`
  (en alemán; si el original ya está en alemán, el mismo texto).
- `summary`, `description`, `requirements`, `workload`, `employmentType` y `language` **en español** (sin mezclar
  idiomas), y los mismos campos en alemán dentro de `de`.
- `englishOk`: `true` si la oferta **no exige alemán** (anuncio en inglés y "English is our working language",
  "German is a plus", "Deutsch oder Englisch"…); `false` si exige alemán. Omítelo si no está claro.
  Es importante: el usuario se comunica mejor en inglés.
- `seniority`: `"intern"`, `"junior"`, `"mid"`, `"senior"` o `"lead"`, según el título y los años que pide.
  Omítelo si no está claro. Incluye también ofertas mid y senior: el usuario decide.

## Paso 5 · Guardar

```bash
node scripts/update-jobs.mjs /tmp/candidatas.json /tmp/cobertura.json <GRUPO>
```

- Si dice **COBERTURA INCOMPLETA**, vuelve al paso 2 y revisa lo que falta. **No sigas hasta que pase.**
- Si hay ofertas inválidas, corrígelas y vuelve a ejecutarlo.
- Guarda `jobs.json` (ofertas), `companies.json` (registro acumulado de empresas) y `coverage-<GRUPO>.json` (qué se revisó). Luego haz commit y push a `main`,
  aunque no haya ofertas nuevas. La otra tarea también escribe en `jobs.json`, así que justo antes **trae la
  versión remota** y vuelve a ejecutar el script sobre ella (las candidatas y la cobertura siguen en `/tmp`):

```bash
git fetch origin && git reset --hard origin/main
node scripts/update-jobs.mjs /tmp/candidatas.json /tmp/cobertura.json <GRUPO>
git add public/data/jobs.json public/data/companies.json public/data/coverage-<GRUPO>.json
git commit -m "data: <GRUPO> job search YYYY-MM-DD (+N)"
git push
```

  Si el push falla porque la otra tarea acaba de subir algo, repite esos cinco comandos.

## Paso 6 · Resumen final

Responde en español con:
1. Ofertas nuevas por búsqueda.
2. Una tabla por búsqueda con **cada web y cada empresa**: estado y ofertas revisadas/añadidas.
3. Las webs o empresas que estaban bloqueadas o sin página de empleo (para que el usuario decida si quitarlas).
4. Si el push se hizo bien.

## Reglas

- Grupo general: calidad antes que cantidad, máximo ~15 ofertas nuevas por búsqueda y día, **salvo las prioritarias
  (⭐ hotel, kueche, umzug, taller), que no tienen máximo**. Grupo IT: sin máximo.
- Solo añadas ofertas a búsquedas **de tu GRUPO** (el script rechaza las demás).
- Solo cuentan ofertas dentro de las `areas` de cada búsqueda (general: Zürich/Winterthur + 20 km, Zürich + 25 km en `umzug`, y las regiones de montaña en `temporada-invierno`;
  IT: Zürich + 40 km, Winterthur + 20 km y remoto en Suiza).
- El usuario vive en Adliswil ZH y habla español (nativo), inglés (B2) y alemán (A1). Si una oferta exige
  alemán C1 o nativo, inclúyela igualmente pero indícalo en `language`.
- No modifiques otros archivos del repo (solo `jobs.json` y `coverage-<GRUPO>.json`).
