# CLAUDE.md

A UK garden planner. The user looks up a postcode, imports or draws their plot, adds beds and shade-casting objects, places plants, and gets a dated job list. Stack: TanStack Start (React 19, SSR), Vite+ (`vp`), Tailwind 4, three.js via React Three Fiber, Leaflet. Deployed to Netlify.

There is no database or auth. Gardens live in the browser's `localStorage`.

`README.md` is the unedited TanStack Start template. Don't rely on it (for example, `src/routes/demo/` doesn't exist).

## Commands

```bash
pnpm install
pnpm dev                                 # http://localhost:3001
pnpm build                               # client output in dist/client
pnpm generate-routes                     # tsr generate
pnpm exec vp test                        # all tests
pnpm exec vp test src/domain/sun.test.ts # one file
pnpm exec vp lint                        # type-aware lint, includes type checking
pnpm exec vp check                       # format check + lint
pnpm exec vp check --fix
```

- `vp` is a local dependency, so run it through `pnpm exec`.
- There is **no `test` script** in `package.json`. `pnpm test` exits 0 without running anything. Use `pnpm exec vp test`.
- CI (`.github/workflows/ci.yml`) calls `pnpm test`, so **CI currently runs no tests**, and it doesn't lint or type check either. A green run only shows that install succeeded; run the checks locally. Pushes to `main` then deploy to production.
- On a Windows checkout with `core.autocrlf=true`, `vp check` reports formatting issues in nearly every file because of CRLF line endings (the committed LF content is formatted correctly). Use `vp lint` to check code there, and avoid a repo-wide `--fix` to chase those reports.
- Node version is pinned in `.node-version`; pnpm in `package.json` `devEngines`. `vite` and `vite-plus` versions come from the catalog in `pnpm-workspace.yaml`.

## Layout

```
src/
  routes/        File-based routes (thin: params, head, page shell)
  components/    UI by feature: create-garden, designer, plants, plantings, jobs, app-header, generic
  domain/        Pure logic and data: types, geometry, sun, soil, slope, parcels, jobs, recommend, units, plants/
  server/        TanStack Start server functions and external API calls
  lib/           Browser state: garden storage, hooks, units context, import/export, fill cap
public/plants/   One <plant-id>.jpg per catalogue entry
```

Routes: `/` (create and saved gardens), `/plants`, `/plants/$plantId`, `/gardens/$gardenId` (designer; `?plant=<id>` opens a plant overlay), `/gardens/$gardenId/plantings`, `/gardens/$gardenId/jobs`.

## Conventions

- Import `src` files with the `#/` alias. Some older files use relative paths. `@/` is configured but unused.
- Lint rule `vite-plus/prefer-vite-plus-imports`: import from `vite-plus` (tests use `vite-plus/test`), not from `vite` or `vitest`.
- TypeScript is strict with `verbatimModuleSyntax`: use `import type` for type-only imports.
- Don't hand-edit `src/routeTree.gen.ts`. Running the dev server or tests can rewrite it, so check the diff before committing. `router.tsx` declares the Start `Register` interface itself in case the generated copy is missing.
- Tests sit beside the code as `*.test.ts`. They cover logic in `domain/`, `lib/` and gestures; there are no component or end-to-end tests. Keep new logic in pure functions so it can be tested this way.
- Styling is Tailwind utilities with theme colours from `src/styles.css` (`paper`, `ink`, `leaf`, `leaf-dark`, `soil`, `clay`, `mist`, `line`, `card`). Reuse `components/generic/` and merge class names with `twMerge`.
- Server calls from the client go through TanStack Query (`useQuery`/`useMutation`); forms use TanStack Form.
- User-facing text is British English.

## Data model and persistence

`domain/types.ts` defines `Garden`: `site`, `boundary`, `beds` (polygons), `blocks` (shade-casting boxes) and `placements` (plants in beds).

- `lib/gardens.ts` stores all gardens under the `uk-garden-planner.v1` key. Units and custom bed presets have their own keys.
- Change a garden through `useGarden(id).update(current => next)`. It stamps `updatedAt`, compacts large fills and saves. Each `useGarden` call holds its own state.
- Storage is unavailable during SSR, so hooks load it in an effect and expose a `ready` flag.
- Saved data is not migrated. New fields must be **optional**, with the default applied where read (`garden.showShade === false`, `site.slope ?? { kind: "unknown" }`).
- When adding a field, also update the validator in `lib/garden-transfer.ts` (JSON export/import).
- Large fills: above `MAP_FILL_CAP` (400) a fill is stored as one `Placement` with `count` and `spacing`, and the scene draws a sample. Count plants with `plantedCount`, not `placements.length`.

## Coordinates, units and time

- Plan geometry is in **local metres** from the site's latitude/longitude: `x` east, `y` north.
- In three.js, world position is `(x, height, -y)`; `fromWorld` in `scene/space.ts` converts back.
- `ShadeBlock.rotation` is anticlockwise radians from east. `GroundSlope.bearing` and sun azimuth are degrees clockwise from north.
- Land Registry data uses British National Grid; convert with `domain/osgb.ts`.
- Lengths are stored in metres. Metres/feet is display only: format through `useUnits()` and convert input with `toMetres`.
- Months are **0-based** everywhere in code and data, including `PlantTask.month` and bulb flowering months.
- Clock-hour sun positions (`sunAt`) are Europe/London time.

## Designer

`components/designer/designer.tsx` owns selection, month, hour and panel state, and connects:

- `use-drawing.ts`: active tool, drafts and previews. Pointer events are handled in `gestures/` (`draw-tools.ts`, `adjust-shape.ts`) through a `DrawSession` object. During a drag, render the `shown*` beds, blocks and placements; they include the uncommitted preview.
- `use-shape-edits.ts`: context-menu actions (rename, colour, duplicate, delete and so on).
- `panels/`: the side panel and overlay controls. `plan-stage.tsx` hosts the canvas.
- `scene/`: all React Three Fiber code, shared by the top-down `plan` view and the 3D `orbit` view.

Constraints:

- `garden-canvas.tsx` loads `scene/garden-scene` with a dynamic import. Outside `scene/`, import only types from it, so three.js stays out of the initial load.
- TanStack devtools source injection is disabled for `scene/` in `vite.config.ts` because R3F reads dashed props as object paths and crashes. Keep R3F elements inside that folder.
- `three`, `@react-three/fiber` and `@react-three/drei` are in `ssr.noExternal`; removing them crashes the Netlify function.
- Load Leaflet only through `loadLeaflet()` in `domain/leaflet.ts`.

Bed light level comes from `bedSun`: direct sun hours at the bed centroid on 21 June (6+ full sun, 3+ partial, otherwise shade), unless `lightOverride` is set.

## Server and external services

Server functions: `lookupSite` and `lookupPlotsAround` (`server/site.ts`), `fetchBuildings` (`server/buildings.ts`). No API keys are used.

| Purpose | Service |
| --- | --- |
| Postcode | postcodes.io |
| Address search | Nominatim, then Photon |
| Property outlines | HM Land Registry INSPIRE downloads, or planning.data.gov.uk |
| Soil | BGS WMS |
| Slope | OpenTopoData EU-DEM, then Open-Meteo |
| Buildings | Overpass |
| Map tiles | Esri imagery, OpenStreetMap |

- Failures degrade rather than throw: return `{ ok: false, error }` or a fallback, with a message telling the user what to do by hand. Keep request timeouts and the identifying `user-agent` where present.
- Local servers cache Land Registry council files in `.cache/inspire/` and need an `unzip` binary. On Netlify/Lambda (`persistentParcelCache()` is false) the planning.data.gov.uk title API is used instead, which is also the local fallback.
- `server/parcels.ts` and `server/titles.ts` are imported dynamically from `site.ts`.
- Keep the data attribution strings that accompany imported outlines and slope.

## Plant catalogue

`domain/plants/` combines `FLOWERS`, `BULBS`, `VEGETABLES` and `FRUIT` into `PLANTS`.

- Hand-written records use `plant()` and `year()` from `shared.ts`; `group` defaults to `flower`.
- Most bulbs are generated: a compact tuple in `bulb-facts.ts` (id, common name, scientific name, profile, min/max height, months, colour, hex, flags) is expanded by `bulbs.ts` using its `PROFILES`. Flags: `n` lowers hardiness to H4, `p` pollinators, `d` deer resistant, `s` scented. Change shared bulb text or jobs in `bulbs.ts`.
- A flower note containing "fruit", "root" or "stalks" counts as harvest, not bloom.
- Adding a plant: add the record, a `public/plants/<id>.jpg`, a credit (artist, licence, source) in the matching `*-photos.ts`, and update the counts in `domain/plants.test.ts`.
- Job dates shift two weeks later in spring and earlier in autumn for cold regions (`domain/jobs.ts`). Suitability scoring is in `domain/recommend.ts`.
