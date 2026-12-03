# Tini Flegar

Software developer based in Slovenia. I build interfaces, APIs, and practical tools, and document the engineering decisions behind them.

[Portfolio](https://flegardev-portfolio.vercel.app) · [Repositories](https://github.com/flegardev?tab=repositories) · [Email](mailto:flegardev@gmail.com)

## Selected work

- [Nana's Recipes](https://github.com/flegardev/Recepti) is a private household cookbook built with Next.js, TypeScript and Supabase. A signed-in production smoke covered the recipe list and owner diagnostics. The database test suite covers shared-household writes and outsider isolation. [Public sample](https://recepti-rho.vercel.app/preview) · [Release CI](https://github.com/flegardev/Recepti/actions/runs/46950841313)
- [DeloHubSI](https://github.com/flegardev/DeloHubSI) is a Slovenian job marketplace with candidate, employer and administrator workflows. It uses Laravel, Vue, PostgreSQL and Redis. Post-merge CI covers migrations, authorization and frontend behavior. [Main CI](https://github.com/flegardev/DeloHubSI/actions/runs/46953936315)
- [WTFCode](https://github.com/flegardev/WTFCode) analyzes repositories through durable scan queues, code maps and source-linked results. Its PHP, Node.js and PostgreSQL pilot candidate passed a container smoke covering public repository imports and worker processing. Hosted validation and image security review remain open. [Pilot PR](https://github.com/flegardev/WTFCode/pull/4)
- [Borza Academy](https://github.com/flegardev/Borza): financial education and a deterministic market simulator with a Next.js frontend and FastAPI backend. The [public homepage](https://borza-pi.vercel.app) is available; the API is awaiting hosting recovery.
- [Drivewise](https://github.com/flegardev/Drivewise): typed telemetry calculations, validated geographic distances, and reusable React trip components.
- [Pulse Fitness Tracker](https://github.com/flegardev/Pulse-fitness-tracker): workout analytics and React components with tested input boundaries.

The [portfolio](https://flegardev-portfolio.vercel.app/#work) includes screenshots, architecture and test evidence for [Recepti](https://flegardev-portfolio.vercel.app/work/recepti), [DeloHubSI](https://flegardev-portfolio.vercel.app/work/delohub-si) and [WTFCode](https://flegardev-portfolio.vercel.app/work/wtfcode).

## Chrome extensions

- **[AvtoNetGaraža](https://github.com/flegardev/Avtonet-garage)** — a local garage for saved avto.net listings, price history and listing-change notifications. [Chrome Web Store](https://chromewebstore.google.com/detail/fgpcanlkfjelbccblfpgmobgfmahpiia). The actual 1.0.4 package was retrieved during source recovery; the tested source upgrade adds comparison and ownership records.
- **[YouTube Focus Mode](https://github.com/flegardev/YouTube-focus)** — an intentional YouTube experience with a timed soft lock and saved themes. [Chrome Web Store](https://chromewebstore.google.com/detail/feineenlljealpgoohilfdfmocmceohk). The actual 3.0.3 package was retrieved; the tested source upgrade adds independent distraction controls and presets.
- **[Auto Life Logger](https://github.com/flegardev/Auto-life-logger)** — local browsing analytics, focus insights, achievements and optional distraction interventions. Its source upgrade improves queued writes, worker checkpoints and backup recovery. The existing Store listing ID still needs independent confirmation before linking or submitting an upgrade.

Source upgrades and Store publication are separate. New packages have not been uploaded or submitted; repository release notes record verification and publication gates.

## Technologies demonstrated in these repositories

TypeScript, React, Next.js, Vue, Python/FastAPI, PHP/Laravel, PostgreSQL, Redis, Supabase, SQLAlchemy, Docker, GitHub Actions, Vercel, and automated browser testing.

Repository source, local tests, and hosted operation are different kinds of evidence. Project descriptions identify which have been verified; they do not imply employment history, clients, or production scale.
