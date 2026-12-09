# yAnvil

Datapack for Minecraft Java 26.3, meant to be published (data pack format 121): replaces the
anvil's exponential prior-work penalty with a fixed price per item, so repairs stay viable forever.
Written in TypeScript with [Sandstone](https://sandstone.dev) 1.2 (which targets 26.3). MIT.

- Source: `src/index.ts`, config in `sandstone.config.ts`.
- Build: `bun run build > /dev/null 2>&1`, output goes to `.sandstone/output/datapack/`
  (log in `.sandstone/`). `bun run watch` rebuilds on change.
- Typecheck: `bun run typecheck`
- How it works: every item in `#minecraft:enchantable/durability` gets its `minecraft:repair_cost`
  pinned to half its price, rounded up (price = `tier base + perEnchantment x enchantment count`),
  so an item + item combine, which adds both sides' repair_cost, pays the price once. The pack also
  overrides every vanilla enchantment with `anvil_cost` cut by `enchantmentDiscount` (rounded, at
  least 1), from the vanilla copies in `src/vanilla/enchantment`. The tier table and discount are in
  `src/tiers.json`, shared with `scripts/anvil_costs.py`; change prices only there. The build fails
  if two tiers share an item or a base isn't an integer >= 1. Enchanted books and everything else
  stay vanilla. Three advancements trigger it (no tick loop):
  `fresh` (a durability item with no repair_cost enters the inventory), `station` (opened an anvil,
  grindstone, smithing table or enchanting table: fixes everything and sets `yanvil.busy`) and
  `busy` (any durability item change while busy; clears after 1200 idle ticks). Each reward runs
  `yanvil:fix` (one `slot/<slot>` function per player slot) and revokes its advancement last.
- 26.3 formats: loot conditions and item modifiers use `type` (not `condition`/`function`), and
  advancement `player`/`location` conditions are one object, not a list.
- Server tests and costs share `scripts/lib/` (the pinned server jar, the log filter) and a scratch
  dir (`WORKDIR`, default `/tmp/yanvil-ci`).
- Load test: `scripts/load-test.sh` boots a real 26.3 server with the built pack and prices armor
  on a mannequin (needs Java 25).
- Player test: `scripts/player-test.sh` runs `harness/PlayerTest.java` in the server's JVM with a
  mock player: pickups, opening an anvil, `/enchant`, two anvil combines, the grindstone, a
  netherite upgrade, the enchanting table, the busy flag clearing, `/reload`.
- Costs: `scripts/anvil-costs.sh` extracts the vanilla enchantments from the server jar and runs
  `scripts/anvil_costs.py`: the cheapest way to fully enchant each item and the cost of merging two
  fully enchanted copies, vanilla vs yAnvil. It fails if any yAnvil enchanting step or full repair
  would be 40+ ("Too Expensive"), if a yAnvil merge costs more than vanilla's, or if
  `src/vanilla/enchantment` differs from the jar (`UPDATE=1` refreshes it after a version bump).
  Rerun it after changing `src/tiers.json` and update the README tables.
- CI: `.github/workflows/build.yml` typechecks, builds, load-tests, player-tests and checks costs
  on every push to main and every PR, and uploads the pack as an artifact. `release.yml` (run by
  hand with a patch/minor/major bump, or on pushing a semver tag like `1.2.0` or `v1.2.0`) reruns
  those jobs, then publishes `yanvil-<tag>.zip` with `.github/release-notes.md` plus the commits
  since the previous version tag.
- Commits: [Conventional Commits](https://www.conventionalcommits.org) (`feat:`, `fix:`, `test:`,
  `ci:`, `docs:`, `chore:`...), checked by commitlint (`commitlint.config.ts`). `bun install` sets up
  [prek](https://prek.j178.dev) hooks (`.pre-commit-config.yaml`): commitlint on each message, file
  checks (actionlint, shellcheck, JSON/YAML, whitespace) on commit and in `prek.yml` in CI, and a
  signature check on push (`check-signed-commit` runs `git verify-commit`, so SSH signing also needs
  `gpg.ssh.allowedSignersFile`); `commitlint.yml` checks pushes to main, PR
  commits and PR titles (squash merges use the title).
  GitHub doesn't need an allowed-signers file to show commits as verified, but `git verify-commit`
  does. Set it up once for an SSH key:

  ```sh
  mkdir -p ~/.config/git
  echo "$(git config user.email) namespaces=\"git\" $(cat ~/.ssh/id_ed25519.pub)" >> ~/.config/git/allowed_signers
  git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
  ```
- Sandstone docs: https://sandstone.dev, and the typed API in `node_modules/sandstone/src`.

## Sources of information

Use these as the references for Minecraft and datapack/resource pack work, and check them
before relying on memory — data-driven mechanics change a lot between versions:

- [datapack.wiki](https://datapack.wiki) — datapack/resource pack guides and concepts
  (commands, functions, recipes, custom items, worldgen, breaking changes between versions).
- [minecraft.wiki](https://minecraft.wiki) — game mechanics and exact file formats
  (e.g. [Data component format](https://minecraft.wiki/w/Data_component_format),
  [Recipe](https://minecraft.wiki/w/Recipe_(Java_Edition)), entity and item pages).

When the two disagree or are vague, prefer minecraft.wiki for exact formats, and confirm
against the game itself (a test server, or the decompiled 26.3 jar) when it matters.
