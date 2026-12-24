# Contributing to Sandbox Wars

Pick the smallest change that solves the problem. A typo can be a one-line GitHub edit. You can also [open an issue](https://github.com/pandemicsyn/sandboxwars/issues/new?template=provider.yml) with a link to the relevant docs.

## Change provider facts or propose a new provider

New provider? We’d love to see your fighter in the arena. Include the profile, artwork and roster entries in one PR. Merging the PR approves activation. You can also submit research alone or start with a [fighter brief](#design-a-fighter).

- **Playable provider** — follow the [roster checklist](#add-a-playable-provider) below.
- **Research only** — copy [Daytona](data/matrix/daytona.json) to `data/candidates/<id>.json` and replace the example data. Candidates stay out of the arena.
- **Correction** — edit the existing profile in place.

Follow the [field and pricing guide](data/CONTRIBUTING.md) or use the [research skill](.agents/skills/research-sandbox-provider/SKILL.md). Link official sources for each factual change. Include plans, calculations and required upgrades for all four monthly estimates in USD. Explain any unavailable price. Check the profile with `npm run provider:check -- <path>`.

## Add a playable provider

Use the same provider ID throughout. Follow an existing fighter such as `boxd` across these files.

1. Create `data/matrix/<id>.json` from [Daytona](data/matrix/daytona.json) or move an existing candidate there. The catalog rejects duplicate IDs across the two directories.
2. Add the ID to `roster` in [data/schema.ts](data/schema.ts). Include a provisional entry in [data/ratings.ts](data/ratings.ts) so the roster type checks. Flag it for maintainer review. Vibes and shit-talk are house opinions and stay out of the profile and evidence.
3. [Design the fighter](#design-a-fighter). Include the sheets and frame metadata in `output/fighter-study/`, update its `roster.json` and preview, and register the fighter in `src/fighters.ts` and `src/arena/api.ts`.
4. Wire up combat frames, callouts and moves in `src/arena/`. Test the fighter in both corners of the arena and include a screenshot or clip in the PR.
5. Run `npm run catalog:generate` and commit the generated changes. Run `npm run validate`, `npm test` and `npm run build`. Include the results in your PR.

## Design a fighter

Start with a brief or submit art. Include the provider, visual references you may use, one distinctive silhouette, a signature move with four short lines and at least two victory lines. A finisher is optional. Give it a different visual payoff from the regular move. Aim jokes at the product.

The [fighter skill](.agents/skills/create-sandbox-fighter/SKILL.md) covers the study sheet and combat poses. Use the [local preview](DEVELOPMENT.md#character-art-and-preview) to check transitions, both corners and transparency. For generated assets, include the prompt and reference filenames in the PR description. Use original work and respect third-party licenses.

## Change the application

Use Node 26 and run `npm ci`, `npm run db:migrate:local`, then `npm run dev`. Open `/arena`, select **Cost** alone and try Daytona against E2B. This runs locally without a key. Use `npm run catalog:generate` after provider edits. Run `npm run validate`, `npm test` and `npm run build` before opening a PR. Document visible changes with a screenshot or short clip where useful.

Keep credentials, live configurations, databases, private logs and real evaluation responses out of commits and issues. The checks use local data and mocked model calls. Never run an unreviewed branch with production credentials. Report sensitive issues privately to the maintainer.

Your contributions are under the [MIT license](LICENSE). Only submit material you have the right to share. Bundled fonts retain their license notices. Provider trademarks belong to their respective owners.
