# Changelog

## 1.2.0-lakuna.1 (2026-12-13)

Paper 1.21.1 / Java 21 port of ReversiLab 1.2.0 by ucchy
(original repository: ucchyocean/ReversiLab, last push 2019-08-22).

- Build: paper-api 1.21.1-R0.1-SNAPSHOT (provided), Java 21,
  maven-compiler-plugin 3.13.0, maven-shade-plugin 3.6.2.
  Removed assembly/distribution/defaultGoal settings and the
  obsolete Spigot repository.
- plugin.yml: `api-version: '1.21'` (was 1.13); declared
  `softdepend: [Vault]` (the code already loads Vault only when
  present, but the dependency was not declared).
- Author's Maven repository URL updated from raw.github.com to
  raw.githubusercontent.com (MessagingUtility 0.0.3, shaded as in
  the original). VaultAPI 1.7 stays a provided optional dependency.
- Utility: dropped the pre-1.9 `Player#getItemInHand()` /
  `setItemInHand()` fallbacks; always uses the main-hand inventory API.
- Title display: MessagingUtility's TitleDisplayComponent sent
  PacketPlayOutTitle via versioned NMS reflection, which no longer
  exists on Paper 1.21.1 (ArrayIndexOutOfBoundsException at game
  start, found in bot verification). Replaced with Utility.displayTitle
  using the Bukkit title API, keeping the title/subtitle split.
  MessagingUtility is still shaded for the versus invitation tellraw.
- Utility.isUpperVersion: parse only leading numeric version
  components. Paper 26.3 reports e.g. 26.3.build.273-stable, which
  the original parser rejected, disabling the plugin as an old
  Bukkit version. Also guard ReversiLab.onDisable against a null
  session manager when disabled during onEnable (NPE found there).
- GameField: EntityType.FIREWORK renamed to FIREWORK_ROCKET
  (removed in current Paper API).
- Default configs: easy bet/reward item `WOOD` no longer resolves
  after material flattening, changed to `OAK_LOG`.
- License texts: added `COPYING` (GPL v3) and `COPYING.LESSER`
  (LGPL v3), both included in the jar. Copyright notices unchanged
  (LGPL-3.0, as declared in pom.xml).

No gameplay/behaviour changes intended beyond the above.
