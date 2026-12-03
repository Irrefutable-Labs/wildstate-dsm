# Wildstate

A creature-collecting RPG that plugs into DSM. Wildstate is an Android app, and a demo: it was built to show what an app plugged into DSM looks like, not as a finished game. What you own in it, your WILD coin and every creature you catch, is an object in your DSM wallet, not a row on a game server. A creature's level, HP and charges, your items and your skins are the game server's data; the game's account also publishes each creature's state to DSM as a signed record, chained from its capture.

Wildstate is in beta. Everything in it is test value: never send real Bitcoin, real crypto or anything of value to a beta wallet.

## Install

You need two apps on an Android 8 or newer phone:

1. **The DSM wallet**, `dsm-wallet-v0.1.1-beta.5.apk`, from [DSM v0.1.1-beta.5](https://github.com/deterministicstatemachine/dsm/releases/tag/v0.1.1-beta.5), the current DSM release. Install it and set up a wallet first. As installed, the wallet is on DSM's beta network: there is nothing to configure.
2. **Wildstate**, `wildstate-v0.1.1-beta.5.apk`, from this repository's [latest release](https://github.com/Irrefutable-Labs/wildstate-dsm/releases/latest) (v0.1.1-beta.5). Its package is `org.deterministicstatemachine.wildstate`.

Each APK is a signed release build (Wildstate's signer is `CN=Wildstate, O=DSM`, certificate SHA-256 `afd5ca0a07031717d0084fbde137cf7c52ae9646441e5fd10473b674e78317bc`; every update is signed with the same key). Download the APK on the phone, open it, and allow installation from your browser or file manager when Android asks. Check the SHA-256 against the `.sha256` file on the release page if you want to be sure of the file.

The app connects to the public game server, https://wildstate.148.113.137.67.sslip.io, by itself; nothing runs on your own machine. The game server stays online and authoritative: Wildstate is not an offline game. If the server has moved on to a newer version than your app, the game tells you to install the update from Releases.

## Connect your wallet

Open Wildstate. It shows a connect code. Either tap **OPEN DSM WALLET** on the same phone, or scan the code with the DSM wallet on another phone (**APPS** → **SCAN CODE**). Read what the game asks for and approve it in the wallet. From then on the game asks your wallet for what you approved (send WILD for what you buy, accept the creatures it gives you, trade at the market, prove what you own, lock your arena stakes, see which of your contacts play), and anything outside it waits for you in the wallet under **Apps → Waiting**.

The game's own DSM account is on the same beta network as the wallet, so a wallet installed as above connects to it as it is. The same game server also serves the game in a browser at https://wildstate.148.113.137.67.sslip.io: scan its code with the wallet on your phone.

## Playing

- **Walk** with the thumbstick. The camp is where you start.
- **Tall grass.** Walk into tall grass for a wild encounter: the meadow east of camp, and Rowan's field in the north-west. Weaken a creature to 14 HP or less, throw a capsule and name it. It joins your BAG and arrives in your wallet's Objects, an object of its own.
- **Pond.** CAST at the water's edge to fish. Water creatures come only from the pond.
- **Battles.** Each species has four moves: an unlimited Strike and three with charges. Elements matter (fire beats grass; grass beats water and volt; water beats fire; volt beats water), and moves can burn, root, stun or soak. HP and charges carry into the next fight. Creatures gain XP from battles and captures and level up to 10: more HP and damage, and an extra charge at levels 4 and 7.
- **Camp.** Mira, by the fire, rests your party. Rowan, north of her, gives guidance. The scarecrow in the garden hands out 3 free capsules every 4 hours; you start with 3 more.
- **Trainers.** Kade at the meadow's edge and Nessa by the pond fight with teams of three. Beating one gives your wallet a 12 WILD bounty.
- **Bramble's trading post.** BUY capsules, poultices and tonics: your wallet sends the WILD. SELL a creature to Bramble for WILD. SKINS sells Halloween looks you wear on the map.
- **Market.** Trade WILD and ERA at the game's vaults: PRICE shows what a trade gets, TRADE asks your wallet to make it.
- **Arena.** Play other players: free matches, or staked ones where each wallet locks its own stake and the winner collects both. Matches are decided by a pinned program, not by a referee.
- **BAG.** Your creatures (SWAP IN picks the lead; TEAM picks up to three for trainer battles and the arena), your items and skins, your wallet, and REPORT.
- **DSM.** Press **DSM** to see what ran on DSM and what ran only on the game server.

## Beta missions and reports

The starter missions are handed out in the beta channel. After that, every Monday morning the camp's **bulletin board** (in the garden by the scarecrow) pins up the week's missions, with COPY ALL to take the list elsewhere.

Your weekly report has two halves:

- **Wallet missions (M) and wallet bugs:** send them from the DSM wallet, Settings → Report a problem.
- **Wildstate missions (G) and game bugs:** send them from the game, BAG → REPORT. It fills in a GitHub issue for you, with the game's details attached.

Bug reports and mission reports also land in this repository's [issues](https://github.com/Irrefutable-Labs/wildstate-dsm/issues); the templates there match what the game fills in.

## Developing

The game is RPGJS v5 (Vue client, Node server), plugged into DSM: the game server has a DSM account of its own (`dsm-app-host`), and players connect their wallets to it (DSM Connect, Amendment A11; see `docs/dsm-integration.md`). There is no local mode: the game does not start without its account.

You need Node.js 22.12 or newer, or 20.19 or newer on Node 20 (what Vite 8 asks; CI builds with Node 22, the server image runs Node 24), and DSM's tools from the current DSM release, v0.1.1-beta.5. Its install script checks every download against the release's `SHA256SUMS` and installs, among others, `dsm-app-host`, `dsm-app` and `dsm-dev-wallet` into `~/.local/bin` ([DSM's guide](https://deterministicstatemachine.github.io/dsm/)):

```
curl -fsSLO https://github.com/deterministicstatemachine/dsm/releases/download/v0.1.1-beta.5/install.sh
sh install.sh
```

- **The game's account.** `dsm-app up` runs `dsm-app-host` on the beta network: ingress on `http://127.0.0.1:8787`, its secret in `.dsm-dev/app/ingress/ingress-token`, the wallet relay on `https://127.0.0.1:8443`. It keeps the account, recovery mnemonic included, under `.dsm-dev` in the folder you start it from, so start it from a folder of its own, not this checkout (`.gitignore` does not list `.dsm-dev`): `mkdir ~/wildstate-account && cd ~/wildstate-account && dsm-app up`. `docs/dsm-integration.md` has the host's own flags, for a relay a phone on your network can reach, and `make app-dev` from a `dsm` checkout runs the same.
- **The game.** `npm install`, then `DSM_APP_HOST=http://127.0.0.1:8787 DSM_APP_HOST_SECRET_FILE=$HOME/wildstate-account/.dsm-dev/app/ingress/ingress-token npm run dev`, and open the game on port 5173. It refuses to start without both variables. The first page sets the account up (faucet claims, WILD issued, the market's vaults funded).
- **With no phone**, DSM's terminal wallet plays the player. From the account's folder: `dsm-dev-wallet up`, then `dsm-dev-wallet connect "<the code text>"` (**Copy the code text** on the connect screen copies it). `dsm-dev-wallet pending` lists what waits for the player; `dsm-dev-wallet approve <connection> <seq>` approves it. From a `dsm` checkout, `make dev-wallet` runs the same.
- `npm test`, `npm run typecheck` and `npm run build` after a change. `npm run test:dsm` runs the suites on real DSM accounts (`test/real-dsm`); they refuse to run without `DSM_APP_HOST_BIN` and `DSM_ENV_CONFIG`. The DSM protobuf bindings (`src/integrations/dsm/proto/dsm_app_pb.ts`) are generated from `proto/dsm_app.proto` of the DSM release v0.1.1-beta.5 (`38500b80a`), byte-identical to DSM's own `dsm_client/frontend/src/proto/dsm_app_pb.ts` at that tag; regenerate them with `npm run proto:gen` (it needs `protoc`, and reads `../dsm/proto`, or `DSM_PROTO_DIR`). On 2026-12-03, with those bindings, `npm test` (183 tests), `npm run typecheck` and `npm run build` passed, and `npm run test:dsm` passed its 3 staked-arena tests with the release's `dsm-app-host` (macOS arm64 asset, checked against `SHA256SUMS`) and its `dsm_client/frontend/public/dsm_env_config.toml`, on the beta network's storage set.
- **The Android app:** `docs/android-app.md` covers debug builds against a development server (`npm run android:debug`, with JDK 17 or 21 and Android SDK 35) and the signed release APK; a `v` tag runs `.github/workflows/android-release.yml`, which builds a signed APK into a draft release. Art and client changes reach players only in a new APK; the weekly missions are a file on the server and need no build.
- **The game server:** `deploy/README.md` covers the production host.
- **Art:** the camp map is `src/tiled/simplemap.tmx`; the creature, character and skin art and how it is packed are under `docs/` and `scripts/`.
- **Agent skills:** `.agents/skills/rpgjs` and `.agents/skills/dsm-creature-game`; `AGENTS.md` routes work to both.

Scaffold provenance: `rpgjs/starter`, v5, commit `e52f06dc1894feaf19bd8180bcfdbe140e56cfe0`. The starter's Pipoya ground tiles keep their upstream credits.
