# How To Build Map Geofence Runner

HarmonyOS smart watch codelab for a location-aware running coach built on Map Kit and Location Kit. After a location permission prompt, a two-page `Swiper` shows a map (with "Find Runs" and "Show Heat" buttons) and an `ArcList` with status, region, workout state and results. "Find Runs" searches nearby parks, gyms and trails with `site.nearbySearch`; picking one reverse-geocodes the position, checks a route-planning country list, draws a walking route (`navi.getWalkingRoutes`) and offers "Register Geofence" (100 m GNSS geofence). Enter/exit transitions start and complete a workout session in `AppStorage`, both from the foreground callback and from a `FenceExtensionAbility`. The heat map is a mass-point overlay from random mock history. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]`, round 466 x 466 layout |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`), `ArcList`/`ArcListItem` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, `map`, `mapCommon`, `site`, `navi`), Location Kit (`geoLocationManager`, `FenceExtensionAbility`), Ability Kit (`abilityAccessCtrl`, `bundleManager`), Crypto Architecture Kit (random for mock data), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET`, `LOCATION`, `APPROXIMATELY_LOCATION`, `LOCATION_IN_BACKGROUND` |
| Extension abilities | `GeofenceRunCoachExtensionAbility` (`type: "fence"`), `EntryBackupAbility` (backup) |
| Bundle | `com.hmosdemos.wearable.how_to_build_map_geofence_runner` |
| Tested on | Huawei Watch 5, DevEco Studio simulator (per README; the README also says it was only compiled, not deployed) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Requests permissions with a loading view, then shows `MapRunnerView` |
| `entry/src/main/ets/components/MapRunnerView.ets` | Map page and `ArcList` page; POI markers, route polyline, heat map toggle, geofence registration |
| `entry/src/main/ets/components/PoiListPanel.ets` | `ArcListItem` rows for found POIs |
| `entry/src/main/ets/geofenceextability/GeofenceRunCoachExtensionAbility.ets` | `onFenceStatusChange` updates the workout session |
| `entry/src/main/ets/services/` | `LocationService` (current fix), `PoiService` (nearby search per category), `RouteService` (region gate + walking route), `HeatmapService` (mock history, `addMassPointOverlay`), `GeofenceService` (`addGnssGeofence`/`removeGnssGeofence`), `PermissionService` |
| `entry/src/main/ets/common/types.ets` | `PoiType` categories with placeholder codes (`070101`..`070103`), `RunPoi`, `WorkoutStatus` |
| `entry/src/main/ets/common/MapReferenceUtil.ets` | Reverse geocoding, supported route-planning country codes, cross-region error code `1002602002` |
| `entry/src/main/ets/model/` | `WorkoutSessionState` and `GeofenceRegistry`, both stored in `AppStorage` |

## Before it runs

- Map Kit must be enabled for the app in AppGallery Connect, with a bundle name matching `AppScope/app.json5` and the signing certificate fingerprint registered. No `client_id` metadata is set in `entry/src/main/module.json5`; add it if your signing setup requires it.
- Location services must be on and the watch needs internet access for map tiles, POI search and routing.
- `PoiType` codes and `ROUTE_PLANNING_SUPPORTED_COUNTRY_CODES` are curated placeholders, not SDK tables; check them against the Map Kit appendixes.

## Gotchas

- `PermissionService` requests `LOCATION_IN_BACKGROUND` in the same call as the foreground location permissions and treats any denial as failure; HarmonyOS grants background location separately (in Settings), so `onMapReady` can report "permission denied" even when foreground location was granted.
- Permissions are requested twice: in `Index.aboutToAppear` and again in `MapRunnerView.onMapReady`.
- Session sharing relies on `AppStorage`, which is per process; whether the fence extension runs in the UI process is not verified (see the README assumptions).
- `RouteService.planRunRoute` repeats the region check that `selectPoi` already did, so each route costs two reverse-geocode calls.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK API 21); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature with the Huawei ID of the AGC project.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep round-screen layouts as full-page `Swiper` pages and `ArcList` rows; avoid vertical splits that push content to the bezel.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or `agconnect-services.json`.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
