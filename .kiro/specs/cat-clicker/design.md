# Design Document — Cat Clicker

## Overview

Cat Clicker adalah single-page web application (SPA) yang dibangun dengan HTML, CSS, dan vanilla JavaScript (ES modules). Tidak ada framework besar — ini menjaga bundle tetap ringan dan dapat dimainkan langsung dari file browser tanpa server build. Leaderboard memerlukan backend minimal; desain ini menggunakan **Supabase** (PostgreSQL + REST API gratis) sehingga tidak perlu menulis server sendiri.

**Keputusan Arsitektur Utama:**
- Vanilla JS + ES Modules: tidak ada dependency besar, mudah dipelajari, cocok untuk game idle sederhana.
- Supabase sebagai backend leaderboard: REST API siap pakai, tidak perlu deploy server.
- CSS Animations + SVG sprites: animasi kucing ringan tanpa library eksternal.
- Web Audio API: efek suara dihasilkan procedurally atau dari file `.mp3` kecil, dikontrol lewat satu AudioManager.
- localStorage sebagai persistence layer: cukup untuk single-player idle game.

---

## Architecture

```mermaid
graph TD
    subgraph Browser
        UI[UI Layer<br/>index.html + CSS]
        GM[GameManager<br/>game.js]
        SM[SaveManager<br/>save.js]
        AM[AudioManager<br/>audio.js]
        AN[AnimationManager<br/>animation.js]
        LB[LeaderboardManager<br/>leaderboard.js]
        MS[MilestoneManager<br/>milestone.js]
    end
    subgraph Supabase
        DB[(leaderboard table)]
    end

    UI -->|click events| GM
    GM -->|state updates| UI
    GM -->|save trigger| SM
    SM -->|read/write| LS[(localStorage)]
    GM -->|play sound| AM
    GM -->|trigger anim| AN
    GM -->|check milestones| MS
    MS -->|notify| UI
    LB -->|fetch/post| DB
    UI -->|open leaderboard| LB
```

Semua state game terpusat di `GameState` object yang dikelola oleh `GameManager`. Setiap modul menerima referensi ke `GameState` dan memanggil method pada `GameManager` untuk mutasi state. UI di-render ulang hanya pada bagian yang berubah (targeted DOM updates), bukan full re-render.

---

## Components and Interfaces

### GameState (data model utama)

```js
{
  fish: number,            // saldo ikan saat ini
  totalFishEarned: number, // total ikan sepanjang masa (basis level & leaderboard)
  totalClicks: number,     // total klik (basis milestone)
  clickPower: number,      // ikan per klik (dihitung ulang saat level/milestone berubah)
  cps: number,             // ikan per detik (dihitung ulang saat upgrade berubah)
  catLevel: number,        // level kucing saat ini (1–10+)
  upgrades: UpgradeState[],
  milestones: MilestoneState[],
  displayName: string | null,
  muted: boolean,
  lastSaveTime: number,    // Unix timestamp ms
  version: number          // schema version untuk migrasi
}
```

### UpgradeDefinition (data statis, tidak disimpan)

```js
{
  id: string,
  name: string,
  icon: string,         // emoji atau path SVG
  baseCost: number,
  baseCps: number,
  description: string
}
```

### UpgradeState (disimpan di GameState)

```js
{
  id: string,
  owned: number,
  currentCost: number   // dihitung: baseCost * 1.15^owned
}
```

### MilestoneDefinition (data statis)

```js
{
  id: string,
  name: string,
  description: string,
  condition: (state: GameState) => boolean,
  bonus: { type: 'clickMultiplier' | 'cpsMultiplier', value: number } | null
}
```

---

## Module Responsibilities

### GameManager (`game.js`)
- Menyimpan dan memperbarui `GameState`.
- Method `handleClick()`: tambah fish, cek level up, cek milestone, trigger animasi & suara.
- Method `tick()`: dipanggil tiap 1 detik oleh `setInterval`, tambah `fish += cps`.
- Method `purchaseUpgrade(id)`: validasi saldo, kurangi fish, increment owned, recalculate CPS.
- Method `recalculateDerivedStats()`: hitung ulang `cps` dan `clickPower` dari semua upgrade + level + milestone bonus.
- Method `checkLevelUp()`: bandingkan `totalFishEarned` dengan tabel threshold level.
- Method `applyOfflineEarnings(lastSaveTime)`: hitung selisih waktu, kali CPS, tambah fish (maks 8 jam).

### SaveManager (`save.js`)
- `save(state)`: serialize `GameState` ke JSON dan tulis ke `localStorage['catclicker_save']`.
- `load()`: baca dan parse dari localStorage, return `GameState` atau `null`.
- `reset()`: hapus key dari localStorage.
- Auto-save via `setInterval` setiap 30.000ms.
- Save on `beforeunload` event.

### AudioManager (`audio.js`)
- Mengelola pool `AudioBuffer` untuk setiap sound effect.
- Method `play(soundId)`: lewati jika `muted === true`.
- Sound IDs: `'click'`, `'purchase'`, `'levelup'`, `'milestone'`.
- Muat file dari `/assets/sounds/` saat init.

### AnimationManager (`animation.js`)
- `playClickAnim()`: tambah class CSS `cat--clicked` pada sprite, hapus setelah 300ms.
- `spawnFloatingText(x, y, text)`: buat elemen DOM absolut, animasi keyframe naik + fade, hapus setelah 1s.
- `playCelebration()`: render partikel confetti via Canvas overlay selama 2s.
- `playIdleAnim()`: loop CSS animation `cat--idle` (breathing + blinking).

### LeaderboardManager (`leaderboard.js`)
- `fetch()`: GET `supabase_url/rest/v1/leaderboard?order=total_fish.desc&limit=10`.
- `submit(displayName, totalFish)`: POST ke endpoint yang sama.
- Cache hasil terakhir di `sessionStorage` untuk fallback offline.
- Handle error: tampilkan pesan jika fetch gagal, gunakan cache jika ada.

### MilestoneManager (`milestone.js`)
- `checkAll(state)`: iterasi semua `MilestoneDefinition`, panggil `condition(state)` untuk yang belum unlock.
- Jika terpenuhi: set `unlocked = true`, panggil `applyBonus()`, emit event `'milestone:unlocked'`.
- UI mendengarkan event ini untuk menampilkan toast notification.

---

## Data Models

### Cat Level Thresholds

| Level | Total Fish Diperlukan | Bonus Click Multiplier |
|---|---|---|
| 1 | 0 | ×1.0 |
| 2 | 100 | ×1.1 |
| 3 | 500 | ×1.2 |
| 4 | 2.000 | ×1.3 |
| 5 | 10.000 | ×1.4 |
| 6 | 50.000 | ×1.5 |
| 7 | 200.000 | ×1.6 |
| 8 | 1.000.000 | ×1.7 |
| 9 | 5.000.000 | ×1.8 |
| 10 | 20.000.000 | ×1.9 |

### Upgrade Definitions (8 jenis)

| ID | Nama | Base Cost | Base CPS | Icon |
|---|---|---|---|---|
| `yarn` | Yarn Ball | 10 | 0.1 | 🧶 |
| `fish_can` | Fish Can | 100 | 0.5 | 🐟 |
| `cat_nap` | Cat Nap | 500 | 2 | 😴 |
| `milk_bar` | Milk Bar | 2.000 | 8 | 🥛 |
| `scratching_post` | Scratching Post | 10.000 | 25 | 🪵 |
| `catnip_farm` | Catnip Farm | 50.000 | 100 | 🌿 |
| `fish_factory` | Fish Factory | 250.000 | 400 | 🏭 |
| `cat_wizard` | Cat Wizard | 1.000.000 | 1.500 | 🧙 |

### Milestone Definitions (10 buah)

| ID | Nama | Kondisi | Bonus |
|---|---|---|---|
| `first_click` | First Paw | 1 klik | — |
| `clicks_100` | Clicky Cat | 100 klik | — |
| `fish_1k` | Fish Hoarder | 1.000 total fish | +5% CPS |
| `fish_10k` | Fish Baron | 10.000 total fish | +5% CPS |
| `fish_100k` | Fish Tycoon | 100.000 total fish | +10% click power |
| `upgrades_1` | Shopaholic | 1 upgrade | — |
| `upgrades_5` | Upgrade Addict | 5 upgrade berbeda | +5% CPS |
| `level_5` | Halfway There | Level 5 | +10% click power |
| `level_10` | Legend Cat | Level 10 | +20% click power |
| `clicks_10k` | Click Master | 10.000 klik | +10% CPS |

### Supabase Table Schema

```sql
CREATE TABLE leaderboard (
  id          BIGSERIAL PRIMARY KEY,
  display_name TEXT NOT NULL,
  total_fish  BIGINT NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT now()
);
```

---

## UI Layout

```mermaid
graph LR
    subgraph Screen
        Header["🐱 Fish Balance · CPS · Mute"]
        Main["Cat Sprite · Level Bar · Click Area"]
        Upgrades["Upgrade Panel (kanan)"]
        Footer["Leaderboard · Milestones · Reset"]
    end
```

- **Header**: nama game, fish balance (besar), CPS, tombol mute.
- **Main area**: kucing besar di tengah, level badge + progress bar di bawah kucing.
- **Upgrade panel**: scrollable list di sisi kanan, setiap item menampilkan icon, nama, owned, cost, CPS.
- **Bottom nav**: tab atau tombol untuk membuka Leaderboard dan Milestones sebagai overlay/modal.
- Responsive: pada layar sempit (< 600px), upgrade panel pindah ke bawah main area.

---

## Error Handling

| Skenario | Penanganan |
|---|---|
| localStorage penuh | Tangkap `QuotaExceededError`, tampilkan peringatan, lanjutkan game tanpa save |
| Supabase fetch error | Tampilkan toast "Leaderboard tidak tersedia", render cache jika ada |
| Supabase submit error | Tampilkan toast "Gagal submit skor, coba lagi", jangan blokir gameplay |
| Save data corrupt | Tangkap JSON parse error, hapus save rusak, mulai game baru, beri tahu user |
| Audio load error | Lewati suara silently, game tetap berjalan normal |

---

## Testing Strategy

Karena ini vanilla JS tanpa framework, strategi testing adalah:

- **Unit tests** (Vitest): `GameManager`, `SaveManager`, `MilestoneManager` — logic murni yang tidak bergantung DOM.
- **Integration tests**: alur click → level up → milestone unlock dalam satu test sequence.
- **Manual / visual tests**: animasi, suara, responsive layout — dikonfirmasi secara manual di browser.
- **E2E smoke test** (opsional, Playwright): load page → klik 10x → beli upgrade → cek saldo turun.

Property-based testing tidak diterapkan di sini karena logika inti (penambahan fish, threshold level, cost scaling) adalah aritmatika deterministik sederhana yang lebih efektif diverifikasi dengan example-based unit tests dan boundary tests.

---

## Correctness Properties

Dua invariant kritis yang harus selalu terpenuhi dan dapat diverifikasi dengan unit test:

### Property 1: Cost Scaling Invariant

Untuk setiap upgrade dengan `owned = n`, `currentCost` selalu sama dengan `baseCost × 1.15^n`. Nilai ini tidak boleh berbeda karena rounding, mutasi luar, atau load dari save.

**Validates: Requirements 3.5**

### Property 2: CPS Accuracy Invariant

Total CPS yang ditampilkan dan digunakan untuk passive income selalu sama dengan `Σ (upgrade.baseCps × upgrade.owned)` dikalikan semua multiplier aktif dari milestone. Recalculate setelah setiap mutasi upgrade atau milestone.

**Validates: Requirements 2.1, 2.2, 3.4**

### Property 3: Click Power Invariant

`clickPower` selalu sama dengan `baseClickPower × levelMultiplier × milestoneMultiplier`. Recalculate setelah level up atau milestone unlock.

**Validates: Requirements 1.1, 4.4, 9.4**

### Property 4: Total Fish Monotonicity

`totalFishEarned` hanya boleh bertambah, tidak pernah berkurang. Pembelian upgrade mengurangi `fish` (saldo), bukan `totalFishEarned`.

**Validates: Requirements 4.1, 7.4**
