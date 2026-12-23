<p align="center">
  <img src="logo.png" alt="CarXFastLoad Logo" width="160" />
</p>

# CarXFastLoad

**KSL mod (plus optional early KSL Extension) that speeds up scene loading, reduces micro-stutters, and removes Unity 6 VFX log spam in CarX Drift Racing Online (Unity `6000.3.x`).**

[English](#-english) | [Polski](#-polski)

---

## 🇬🇧 English

### What it does
- **Adaptive Load-Burst pipeline:** temporarily raises Unity's `QualitySettings` and incremental GC budgets during scene loads, then lowers them back during gameplay to prevent micro-stutters:
  - `Application.backgroundLoadingPriority = ThreadPriority.High`
  - `asyncUploadTimeSlice`: `2 ms` → up to `32 ms` during load (`6 ms` in gameplay)
  - `asyncUploadBufferSize`: `4 MB` → up to `512 MB` (VRAM preset dependent)
  - `asyncUploadPersistentBuffer = true`
  - `streamingMipmapsMaxFileIORequests`: `1024` → up to `8192`
  - `streamingMipmapsRenderersPerFrame`: `512` → up to `4096`
  - `GarbageCollector.incrementalTimeSliceNanoseconds`: `3 ms` → up to `20 ms` during load (`3 ms` in gameplay)
- **Automatic VRAM + RAM presets (`Auto` by default):** detects `SystemInfo.graphicsMemorySize` (`6 / 8 / 10 / 12 GB+`) and `SystemInfo.systemMemorySize` (`4 / 8 / 12 / 16 / 20–24 / 32 GB+`) on first launch so low-RAM PCs stay safe while high-RAM PCs keep assets cached longer.
- **`runInBackground` during loading:** temporarily sets `Application.runInBackground = true` during scene loads so `Alt-Tab` does not throttle loading, then restores the original value.
- **Safe `Resources.UnloadUnusedAssets()` & `GC.Collect()` throttling:** skips redundant cleanups between quick garage ↔ track transitions (using the auto-scaled Mono heap safety cap). Reuses a **real completed Unity `AsyncOperation`** instead of returning `null`, avoiding `NullReferenceException` errors in callers such as `Kino [Parts]`.
- **Startup skip:** calls `SplashScreen.Stop(StopImmediate)` and stops `Start`-scene intro `VideoPlayer` instances during the first 20 seconds.
- **Unity 6 VFX spam guard (`20` Harmony guards):** prevents `Value of name '__flame_*' was not found` error spam from older Unity 2023 VFX graphs on `VisualEffect` and `VFXEventAttribute` (`Set*`/`Get*` guarded with `Has*`).
- **Real load-time telemetry:** writes exact transition timings to `kino/config/CarXFastLoad/fastload.log` and displays the latest entries in `F4 → CarXFastLoad`.

> [!NOTE]
> `fastIconGenerator` is **disabled by default (`False`)** because CarX's `SelectCar` / `IconGeneratorContext.OnDeactivate()` expects the `IconGenerator` scene to be loaded and unloaded normally.

---

### Verified Benchmarks (`fastload.log`)
Measured on Windows 11, **RTX 4070 SUPER (12 GB VRAM)**, SATA SSD (`D:`), CarX `2.29.0` (Unity `6000.3.30f1`, `KSL v1.0.15`):

| Stage | Original (4 mods) | `CarXFastLoad` + `Ext` (5 mods + 2 ext) | `CarXFastLoad` + `Ext` (26 mods + 2 ext) |
|---|---:|---:|---:|
| **`Unload Start` (full boot)** | `24.92 s` | **`24.08 s`** (`-0.84 s`) | `26.43 s` |
| **`Start → Empty`** | `133 ms` | **`117 ms`** | `131 ms` |
| **First `Empty → SelectCar`** | `1074 ms` | **`464 ms`** (`-57%`) | `476 ms` (`-56%`) |
| **`Parking` (+ `Race` + `vp_parking`)** | `1543 ms` | **`1188 ms`** (`-23%`) | `1305 ms` (`-15%`) |
| **Return to garage (`SelectCar + IconGenerator`)** | `1839 ms` | **`1048 ms`** (`-43%`) | `1247 ms` (`-32%`) |

- Even with **26 mods loaded**, scene transitions remained **15%–56% faster** than the unmodded baseline with 4 mods.
- `__flame_*` errors: **`0`**. `kino [Parts]` `UnloadUnusedAssets` NRE: **`0`**.

---

### VRAM Presets (`F4 → CarXFastLoad`)

| Preset | BufferSize | Load / Play Slice | Streaming IO / Rend | Load GC Slice | Unload Cooldown |
|---|---:|---:|---:|---:|---:|
| **`6 GB`** | `128 MB` | `12 / 4 ms` | `2048 / 1024` | `10 ms` | `180 s` |
| **`8 GB`** | `256 MB` | `16 / 4 ms` | `4096 / 2048` | `12 ms` | `300 s` |
| **`10 GB`** | `384 MB` | `24 / 6 ms` | `6144 / 3072` | `16 ms` | `450 s` |
| **`12 GB+`** | `512 MB` | `32 / 6 ms` | `8192 / 4096` | `20 ms` | `600 s` |

On first launch (when `config.txt` does not exist yet), **`Auto`** detects both GPU VRAM and system RAM and selects the matching safe profile automatically:

| System RAM | Managed Heap Cap | Max Unload Cooldown | Max GC Cooldown |
|---|---:|---:|---:|
| **`4 GB-`** | `1024 MB` (`1.0 GB`) | `60 s` | `30 s` |
| **`8 GB`** | `1536 MB` (`1.5 GB`) | `120 s` | `45 s` |
| **`12 GB`** | `1792 MB` (`1.75 GB`) | `180 s` | `45 s` |
| **`16 GB`** | `2048 MB` (`2.0 GB`) | `300 s` | `60 s` |
| **`20–24 GB`** | `2816 MB` (`2.75 GB`) | `450 s` | `60 s` |
| **`32 GB+`** | `3584 MB` (`3.5 GB`) | `600 s` | `60 s` |

---

### Installation

1. **Install KSL** (required).
2. Copy the files into your CarX Drift Racing Online directory:
   - `CarXFastLoad.ksm` → `<CarX Folder>\kino\mods\`
   - *(Optional)* `CarXFastLoadExt.kse` → `<CarX Folder>\kino\extensions\` *(applies Load-Burst early via `BaseExtension.OnStart()`)*
3. Launch the game. Settings are created automatically in:
   - `<CarX Folder>\kino\config\CarXFastLoad\config.txt`
   - Log file: `<CarX Folder>\kino\config\CarXFastLoad\fastload.log`
4. Open **`F4 → CarXFastLoad`** to inspect timings or switch VRAM presets (`Auto`, `6 GB`, `8 GB`, `10 GB`, `12 GB+`).

---

### Recommended Extra Optimizations (No Code Changes)

#### 1. Steam Launch Options
Right-click **CarX Drift Racing Online** in Steam → **Properties → General → Launch Options**:
```text
-high -nolog
```
- `-high` — allocates higher CPU priority during loading/decompression.
- `-nolog` — disables Unity's continuous `Player.log` disk writes *(KSL / Kino / CarXFastLoad logs still work normally)*.

#### 2. `boot.config` Tweaks (Optional, Back Up First!)
Open `<CarX Folder>\Drift Racing Online_Data\boot.config` (save a copy as `boot.config.bak` first):
- **Add** at the top (if missing):
  ```text
  gfx-enable-native-gfx-jobs=1
  ```
- **If you do NOT play in VR**, clear OpenXR pre-initialization:
  ```text
  xrsdk-pre-init-library=
  ```
> [!TIP]
> Steam game updates may overwrite `boot.config`, so re-apply these two lines after major updates if needed.

#### 3. Windows Defender Exclusion
CarX Drift Racing Online ships **20,650+ small Addressables `.bundle` files** in `StreamingAssets\aa\StandaloneWindows64\`.
Adding the game folder to exclusions significantly reduces scanning overhead during startup:
- **Windows Security → Virus & threat protection → Manage settings → Exclusions → Add an exclusion → Folder**
- Select your `<CarX Folder>` (e.g., `D:\SteamLibrary\steamapps\common\CarX Drift Racing Online`).

#### 4. Move the Game to an NVMe SSD (Biggest Cold-Start Gain)
- Moving CarX from a SATA SSD to an NVMe SSD via **Steam → Properties → Installed Files → Move install folder** provides the largest improvement for cold-start loading of all 20,650 bundles.

---

### Building from Source
1. Requirements: .NET SDK (targets `net472`), CarX Drift Racing Online installed, KSL API (`KSL.API.dll`, `0Harmony.dll` from your KSL dev folder `kino\dev\API`), and `maykr.exe` with your own `.kmc` key.
2. Build:
   ```powershell
   dotnet build CarXFastLoad.csproj -c Release -p:GameDir="D:\SteamLibrary\steamapps\common\CarX Drift Racing Online"
   ```
3. Pack using your own KSL Maykr key (`*.kmc` — **never share or commit your `.kmc` key!**):
   ```powershell
   & "<CarX Folder>\kino\dev\maykr.exe" -c "<CarX Folder>\kino\dev\CarXFastLoad_maykr.kmc" -i "build\Release\CarXFastLoad.dll" -o "<CarX Folder>\kino\mods"
   ```

---

### Notes & Credits
- Built for [KSL](https://github.com/trbflxr/ksl) / [Kino](https://github.com/trbflxr/kino) by **trbflxr**.
- Does **not** raise average FPS on track directly — it focuses on **loading times**, **texture upload speed**, **eliminating log spam**, and **reducing GC/unload micro-stutters**.
- Does **not** modify any game files on disk.

---

## 🇵🇱 Polski

### Co robi mod
- **Adaptacyjny tryb `Load-Burst`:** tymczasowo podnosi limity `QualitySettings` i przyrostowego GC podczas ładowania sceny, a po załadowaniu wraca do łagodnych wartości, żeby nie powodować mikrościnek podczas jazdy:
  - `Application.backgroundLoadingPriority = ThreadPriority.High`
  - `asyncUploadTimeSlice`: `2 ms` → do `32 ms` podczas ładowania (`6 ms` w trakcie jazdy)
  - `asyncUploadBufferSize`: `4 MB` → do `512 MB` (zależnie od presetu VRAM)
  - `asyncUploadPersistentBuffer = true`
  - `streamingMipmapsMaxFileIORequests`: `1024` → do `8192`
  - `streamingMipmapsRenderersPerFrame`: `512` → do `4096`
  - `GarbageCollector.incrementalTimeSliceNanoseconds`: `3 ms` → do `20 ms` podczas ładowania (`3 ms` w trakcie jazdy)
- **Automatyczne presety VRAM + RAM (domyślnie `Auto`):** przy pierwszym uruchomieniu wykrywa `SystemInfo.graphicsMemorySize` (`6 / 8 / 10 / 12 GB+`) oraz `SystemInfo.systemMemorySize` (`4 / 8 / 12 / 16 / 20–24 / 32 GB+`), żeby słabsze PC z małym RAM-em i otwartym Chrome/Discord były bezpieczne, a mocne trzymały assety dłużej w pamięci.
- **`runInBackground` podczas ładowania:** tymczasowo włącza `Application.runInBackground = true` w trakcie wczytywania sceny, żeby `Alt-Tab` nie zwalniał ładowania, a potem przywraca pierwotną wartość.
- **Bezpieczne ograniczanie `Resources.UnloadUnusedAssets()` i `GC.Collect()`:** pomija zbędne czyszczenie przy szybkim przełączaniu garaż ↔ mapa (z automatycznym bezpiecznikiem pamięci Mono). Zwraca **prawdziwy ukończony `AsyncOperation`** zamiast `null`, dzięki czemu eliminuje błędy `NullReferenceException` (np. w `kino [Parts]`).
- **Pomijanie startu:** wywołuje `SplashScreen.Stop(StopImmediate)` i zatrzymuje wideo intro `VideoPlayer` w scenie `Start` (pierwsze 20 s).
- **Guard na spam VFX w Unity 6 (`20` patchów Harmony):** wycina błędy `Value of name '__flame_*' was not found` ze starszych grafów VFX na `VisualEffect` i `VFXEventAttribute`.
- **Pomiar czasów ładowania:** zapisuje realne czasy przejść scen do `kino\config\CarXFastLoad\fastload.log` i pokazuje je w **`F4 → CarXFastLoad`**.

> [!NOTE]
> Opcja `fastIconGenerator` jest **domyślnie wyłączona (`False`)**, ponieważ `SelectCar` / `IconGeneratorContext.OnDeactivate()` w CarX wymaga normalnego załadowania i wyładowania sceny `IconGenerator`.

---

### Zmierzone wyniki (`fastload.log`)
Pomiar na Windows 11, **RTX 4070 SUPER (12 GB VRAM)**, SATA SSD (`D:`), CarX `2.29.0` (Unity `6000.3.30f1`, `KSL v1.0.15`):

| Etap | Oryginał (4 mody) | `CarXFastLoad` + `Ext` (5 modów + 2 ext) | `CarXFastLoad` + `Ext` (26 modów + 2 ext) |
|---|---:|---:|---:|
| **`Unload Start` (cały boot)** | `24.92 s` | **`24.08 s`** (`-0.84 s`) | `26.43 s` |
| **`Start → Empty`** | `133 ms` | **`117 ms`** | `131 ms` |
| **Pierwsze `Empty → SelectCar`** | `1074 ms` | **`464 ms`** (`-57%`) | `476 ms` (`-56%`) |
| **`Parking` (+ `Race` + `vp_parking`)** | `1543 ms` | **`1188 ms`** (`-23%`) | `1305 ms` (`-15%`) |
| **Powrót do garażu (`SelectCar + IconGenerator`)** | `1839 ms` | **`1048 ms`** (`-43%`) | `1247 ms` (`-32%`) |

- Nawet z **26 załadowanymi modami** przejścia scen były o **`15%–56%` szybsze** niż na czystym oryginale z 4 modami.
- Błędy `__flame_*`: **`0`**. Błędy `kino [Parts]` (`UnloadUnusedAssets` NRE): **`0`**.

---

### Presety VRAM (`F4 → CarXFastLoad`)

| Preset | BufferSize | Load / Play Slice | Streaming IO / Rend | Load GC Slice | Unload Cooldown |
|---|---:|---:|---:|---:|---:|
| **`6 GB`** | `128 MB` | `12 / 4 ms` | `2048 / 1024` | `10 ms` | `180 s` |
| **`8 GB`** | `256 MB` | `16 / 4 ms` | `4096 / 2048` | `12 ms` | `300 s` |
| **`10 GB`** | `384 MB` | `24 / 6 ms` | `6144 / 3072` | `16 ms` | `450 s` |
| **`12 GB+`** | `512 MB` | `32 / 6 ms` | `8192 / 4096` | `20 ms` | `600 s` |

Przy pierwszym uruchomieniu (brak pliku `config.txt`) mod startuje w trybie **`Auto`** i sam dobiera profil pod **VRAM i RAM**:

| RAM systemowy | Bezpiecznik Mono Heap | Maks. Unload Cooldown | Maks. GC Cooldown |
|---|---:|---:|---:|
| **`4 GB-`** | `1024 MB` (`1.0 GB`) | `60 s` | `30 s` |
| **`8 GB`** | `1536 MB` (`1.5 GB`) | `120 s` | `45 s` |
| **`12 GB`** | `1792 MB` (`1.75 GB`) | `180 s` | `45 s` |
| **`16 GB`** | `2048 MB` (`2.0 GB`) | `300 s` | `60 s` |
| **`20–24 GB`** | `2816 MB` (`2.75 GB`) | `450 s` | `60 s` |
| **`32 GB+`** | `3584 MB` (`3.5 GB`) | `600 s` | `60 s` |

---

### Instalacja

1. **Zainstaluj KSL** (wymagany).
2. Skopiuj pliki do folderu gry CarX Drift Racing Online:
   - `CarXFastLoad.ksm` → `<Folder gry>\kino\mods\`
   - *(Opcjonalnie)* `CarXFastLoadExt.kse` → `<Folder gry>\kino\extensions\` *(wczesny `Load-Burst` przez `BaseExtension.OnStart()`)*
3. Uruchom grę. Pliki konfiguracji i logów powstaną automatycznie w:
   - `<Folder gry>\kino\config\CarXFastLoad\config.txt`
   - `<Folder gry>\kino\config\CarXFastLoad\fastload.log`
4. W menu **`F4 → CarXFastLoad`** możesz podejrzeć czasy lub zmienić preset VRAM (`Auto`, `6 GB`, `8 GB`, `10 GB`, `12 GB+`).

---

### Dodatkowe zalecane optymalizacje (bez modyfikowania kodu)

#### 1. Opcje uruchamiania w Steam
Kliknij prawym przyciskiem **CarX Drift Racing Online** na Steamie → **Właściwości → Ogólne → Opcje uruchamiania**:
```text
-high -nolog
```
- `-high` — wyższy priorytet CPU podczas ładowania i dekompresji assetów.
- `-nolog` — wyłącza ciągły zapis pliku `Player.log` przez Unity *(logi KSL / Kino / CarXFastLoad działają dalej normalnie)*.

#### 2. Zmiany w `boot.config` (opcjonalnie — najpierw zrób kopię!)
Otwórz `<Folder gry>\Drift Racing Online_Data\boot.config` (zapisz wcześniej kopię jako `boot.config.bak`):
- **Dodaj** na górze pliku (jeśli nie ma):
  ```text
  gfx-enable-native-gfx-jobs=1
  ```
- **Jeśli NIE grasz w VR**, wyczyść pre-inicjalizację OpenXR:
  ```text
  xrsdk-pre-init-library=
  ```
> [!TIP]
> Aktualizacje gry na Steamie mogą nadpisać `boot.config` — po większym updacie warto sprawdzić, czy te 2 linie dalej tam są.

#### 3. Wykluczenie folderu gry z Windows Defendera
Gra zawiera **ponad `20 650` małych plików `.bundle`** w `StreamingAssets\aa\StandaloneWindows64\`.
Wykluczenie folderu gry ze skanowania realnie zmniejsza narzut przy starcie:
- **Zabezpieczenia Windows → Ochrona przed wirusami i zagrożeniami → Zarządzaj ustawieniami → Wykluczenia → Dodaj wykluczenie → Folder**
- Wskaż główny folder gry (np. `D:\SteamLibrary\steamapps\common\CarX Drift Racing Online`).

#### 4. Przeniesienie gry na dysk NVMe SSD (największy skok na starcie)
- Przeniesienie gry przez **Steam → Właściwości → Zainstalowane pliki → Przenieś folder instalacyjny** z SATA SSD na NVMe SSD daje największe przyspieszenie zimnego startu wszystkich `20 650` plików Addressables.

---

### Budowanie ze źródeł
1. Wymagania: .NET SDK (`net472`), zainstalowany CarX Drift Racing Online, KSL API (`KSL.API.dll`, `0Harmony.dll` z `kino\dev\API`) oraz `maykr.exe` z **własnym** kluczem `.kmc`.
2. Kompilacja:
   ```powershell
   dotnet build CarXFastLoad.csproj -c Release -p:GameDir="D:\SteamLibrary\steamapps\common\CarX Drift Racing Online"
   ```
3. Pakowanie własnym kluczem Maykr (**nigdy nie udostępniaj ani nie commituj swojego pliku `*.kmc`!**):
   ```powershell
   & "<Folder gry>\kino\dev\maykr.exe" -c "<Folder gry>\kino\dev\CarXFastLoad_maykr.kmc" -i "build\Release\CarXFastLoad.dll" -o "<Folder gry>\kino\mods"
   ```

---

### Uwagi i podziękowania
- Zbudowane dla [KSL](https://github.com/trbflxr/ksl) / [Kino](https://github.com/trbflxr/kino) autorstwa **trbflxr**.
- Mod nie podnosi bezpośrednio średnich FPS na trasie — skupia się na **czasach ładowania**, **szybkości uploadu tekstur**, **wycinaniu spamu w logach** oraz **ograniczeniu mikrościnek z GC/Unload**.
- Nie modyfikuje żadnych plików gry na dysku.
