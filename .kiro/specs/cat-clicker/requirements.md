# Requirements Document

## Introduction

Cat Clicker adalah aplikasi web game idle/clicker berbasis browser dengan tema kucing bergaya kartun lucu (Disney-inspired). Pemain mengklik kucing utama untuk mengumpulkan "fish" (ikan) sebagai mata uang, lalu membelanjakannya untuk membeli upgrade yang menghasilkan ikan secara otomatis. Kucing memiliki level yang naik seiring progres pemain. Aplikasi ini dilengkapi animasi, efek suara, dan leaderboard global.

## Glossary

| Istilah | Definisi |
|---|---|
| **Cat Clicker** | Nama aplikasi web game idle/clicker bertema kucing |
| **Fish** | Mata uang utama dalam game, diperoleh dengan mengklik atau dari produksi otomatis |
| **Click** | Aksi pemain menekan/mengetuk kucing utama di layar |
| **CPS (Cats Per Second)** | Jumlah fish yang dihasilkan secara otomatis per detik dari seluruh upgrade aktif |
| **Upgrade** | Item yang dapat dibeli pemain untuk meningkatkan produksi fish |
| **Cat Level** | Tingkat level kucing utama yang naik berdasarkan total fish yang pernah diperoleh |
| **Passive Income** | Produksi fish otomatis dari upgrade tanpa interaksi pemain |
| **Leaderboard** | Papan peringkat pemain berdasarkan total fish yang pernah diperoleh |
| **Milestone** | Pencapaian tertentu (jumlah klik atau total fish) yang membuka reward atau konten baru |
| **Player** | Pengguna yang memainkan Cat Clicker di browser |
| **Session** | Satu sesi bermain dalam browser, data tersimpan di localStorage |

---

## Requirements

### Requirement 1: Klik Kucing untuk Mendapatkan Fish

**User Story:** Sebagai Player, saya ingin mengklik kucing di layar agar saya mendapatkan fish setiap kali klik.

#### Acceptance Criteria

1.1 WHEN the Player clicks the cat, THE Cat Clicker SHALL add fish to the Player's current fish balance equal to the current click power value.

1.2 WHEN the Player clicks the cat, THE Cat Clicker SHALL display a floating "+N fish" text animation at the click position that fades out within 1 second.

1.3 WHEN the Player clicks the cat, THE Cat Clicker SHALL play a click sound effect.

1.4 THE Cat Clicker SHALL display the current fish balance prominently at the top of the screen, updating in real time after every click.

---

### Requirement 2: Produksi Otomatis (Passive Income)

**User Story:** Sebagai Player, saya ingin upgrade yang saya beli menghasilkan fish secara otomatis agar saya bisa mendapatkan fish meskipun tidak aktif mengklik.

#### Acceptance Criteria

2.1 WHILE at least one upgrade with passive production is owned, THE Cat Clicker SHALL add fish to the Player's balance automatically every second based on the total CPS value.

2.2 THE Cat Clicker SHALL display the current CPS value on screen, updating whenever an upgrade is purchased or sold.

2.3 WHEN the Player returns to the page after being away, THE Cat Clicker SHALL calculate and award the fish earned during the offline period based on the last recorded CPS, up to a maximum of 8 hours of offline production.

---

### Requirement 3: Sistem Upgrade

**User Story:** Sebagai Player, saya ingin membeli upgrade menggunakan fish agar produksi ikan saya meningkat.

#### Acceptance Criteria

3.1 THE Cat Clicker SHALL provide at least 8 distinct upgrade types, each with a unique name, icon, base cost, and CPS contribution.

3.2 WHEN the Player has sufficient fish to afford an upgrade, THE Cat Clicker SHALL enable the purchase button for that upgrade.

3.3 IF the Player attempts to purchase an upgrade but has insufficient fish, THEN THE Cat Clicker SHALL disable the purchase button and display a visual indicator that the upgrade is unaffordable.

3.4 WHEN the Player purchases an upgrade, THE Cat Clicker SHALL deduct the upgrade cost from the fish balance, increment the owned count for that upgrade, and recalculate the total CPS.

3.5 THE Cat Clicker SHALL increase the cost of each subsequent purchase of the same upgrade type by a multiplier of 1.15 (compounding per purchase).

3.6 THE Cat Clicker SHALL display each upgrade's name, owned count, current cost, and CPS contribution in a visible upgrade panel.

---

### Requirement 4: Level Kucing

**User Story:** Sebagai Player, saya ingin kucing saya naik level seiring saya bermain agar saya merasa ada progres yang dicapai.

#### Acceptance Criteria

4.1 THE Cat Clicker SHALL track the Player's total fish ever earned (cumulative, not current balance) as the basis for Cat Level progression.

4.2 WHEN the Player's total fish ever earned reaches a predefined threshold for the next Cat Level, THE Cat Clicker SHALL increment the Cat Level and display a level-up notification.

4.3 THE Cat Clicker SHALL provide at least 10 Cat Level tiers, each with a unique visual appearance or costume for the cat sprite.

4.4 WHEN the Cat Level increases, THE Cat Clicker SHALL apply a click power bonus equal to +0.1 multiplier per level above level 1 (e.g., Level 2 = ×1.1, Level 10 = ×1.9).

4.5 THE Cat Clicker SHALL display the current Cat Level and progress toward the next level as a progress bar below the cat.

---

### Requirement 5: Animasi Kucing

**User Story:** Sebagai Player, saya ingin kucing di layar bergerak dengan animasi yang lucu agar pengalaman bermain terasa menyenangkan.

#### Acceptance Criteria

5.1 THE Cat Clicker SHALL display the cat with an idle animation (breathing/blinking loop) when the Player is not interacting.

5.2 WHEN the Player clicks the cat, THE Cat Clicker SHALL play a click animation (bounce or squish effect) on the cat sprite lasting no longer than 300ms.

5.3 WHEN the Cat Level increases, THE Cat Clicker SHALL play a celebration animation (e.g., confetti burst or star sparkle) for at least 2 seconds.

5.4 THE Cat Clicker SHALL render all cat sprites in a Disney-inspired cartoon style: rounded shapes, large expressive eyes, and bright pastel color palette.

---

### Requirement 6: Efek Suara

**User Story:** Sebagai Player, saya ingin ada efek suara yang lucu saat saya bermain agar game terasa lebih hidup.

#### Acceptance Criteria

6.1 THE Cat Clicker SHALL play a distinct sound effect when the Player clicks the cat.

6.2 WHEN the Player purchases an upgrade, THE Cat Clicker SHALL play a purchase sound effect.

6.3 WHEN the Cat Level increases, THE Cat Clicker SHALL play a level-up fanfare sound effect.

6.4 THE Cat Clicker SHALL provide a mute toggle button that stops all sound effects when activated, persisting the mute preference across page reloads via localStorage.

---

### Requirement 7: Leaderboard

**User Story:** Sebagai Player, saya ingin melihat papan peringkat agar saya bisa membandingkan progres saya dengan pemain lain.

#### Acceptance Criteria

7.1 THE Cat Clicker SHALL provide a leaderboard screen displaying the top 10 players ranked by total fish ever earned (all-time).

7.2 WHEN the Player opens the leaderboard, THE Cat Clicker SHALL fetch and display the latest leaderboard data.

7.3 THE Cat Clicker SHALL require the Player to enter a display name before their score is submitted to the leaderboard.

7.4 WHEN the Player's session ends or the Player manually submits their score, THE Cat Clicker SHALL send the Player's display name and total fish ever earned to the leaderboard backend.

7.5 IF the leaderboard data cannot be fetched due to a network error, THEN THE Cat Clicker SHALL display a user-friendly error message and show the last cached leaderboard data if available.

---

### Requirement 8: Penyimpanan Progres (Save/Load)

**User Story:** Sebagai Player, saya ingin progres saya tersimpan secara otomatis agar saya tidak kehilangan hasil bermain ketika menutup browser.

#### Acceptance Criteria

8.1 THE Cat Clicker SHALL automatically save the Player's game state (fish balance, total fish ever earned, upgrade counts, Cat Level, mute preference, display name) to localStorage every 30 seconds.

8.2 WHEN the Player closes or refreshes the browser tab, THE Cat Clicker SHALL save the game state to localStorage before the page unloads.

8.3 WHEN the Player opens Cat Clicker in the browser, THE Cat Clicker SHALL load and restore the saved game state from localStorage if a saved state exists.

8.4 THE Cat Clicker SHALL provide a "Reset Game" button that clears the saved state and restarts the game from the beginning after the Player confirms the action.

---

### Requirement 9: Milestone dan Pencapaian

**User Story:** Sebagai Player, saya ingin mendapatkan pencapaian saat mencapai target tertentu agar saya merasa dihargai atas progres saya.

#### Acceptance Criteria

9.1 THE Cat Clicker SHALL define at least 10 Milestones based on thresholds such as total clicks, total fish ever earned, and upgrades owned.

9.2 WHEN the Player reaches a Milestone threshold for the first time, THE Cat Clicker SHALL display a toast notification with the Milestone name and description.

9.3 THE Cat Clicker SHALL display a Milestones panel showing all Milestones, with unlocked ones highlighted and locked ones shown as silhouettes.

9.4 WHERE a Milestone awards a bonus, THE Cat Clicker SHALL apply the bonus (e.g., +click power, +CPS multiplier) immediately upon unlock and reflect it in all subsequent calculations.
