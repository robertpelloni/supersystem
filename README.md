# supersystem

Robert's directive, verbatim (Dec 19, 2026):

> "use bobmesh and bobnet and bobtorrent and dao and xrnet and reddit
> veilid facebook and bobos and boblang bobstore bobsgame to make super
> drug store government money mesh net file library game music player
> school discussion voting family system"

**Status: design only. Nothing in this document is built.** This repo is
the composition's home — the design, the component map, and pinned
references to the components that exist. No build cycles have been run.

## The modules

drug store · government · money · mesh net · file library · game ·
music player · school · discussion · voting · family system

## Component → module mapping

*(Bobbi's reading, filed as interpretation — Robert corrects.)*

- **Mesh net** ← bobmesh + bobnet, with Veilid as the p2p
  overlay/transport layer
- **File library** ← bobtorrent (distribution)
- **Government + voting** ← the DAO (governance, proposals, ballots)
- **Money + stores** ← bobstore (storefronts — the drug store is a store
  module on this rail) with DAO treasury functions
- **Discussion** ← reddit + facebook (the social surfaces)
- **Game** ← bobsgame
- **School** ← xrnet (immersive/XR layer)
- **Family system** ← facebook (the existing social graph) + xrnet
- **Music player** ← no dedicated component named yet — bobsgame's media
  layer today; candidate for its own bob* piece
- **Foundation under all of it** ← bobos (OS) + boblang (blang, language)

## Component census (verified Dec 19, 2026)

- **bobmesh — repo created Dec 20, 2026** (robertpelloni/bobmesh; scope still undefined — Robert's discussion item). *(Census updated Dec 29, 2026; the Dec 19 line read "not yet staged.")* The
  mesh-net module's lead component is the set's first gap.
- **bobnet — exists** (category repo; pinned under `components/`).
- **bobtorrent — exists** (active project; pinned under `components/`).
- **DAO — exists** (robertpelloni/dao; pinned under `components/`).
- **xrnet — exists** (pinned under `components/`).
- **reddit — external platform**, a discussion surface; no repo.
- **veilid — external upstream technology** (pinned under `components/`
  at its GitLab upstream).
- **facebook — external platform**, discussion surface + family graph;
  no repo.
- **bobos — exists** (the BDK OS; pinned under `components/`).
- **boblang — no repo by that name**; read as **blang**, which exists
  (pinned under `components/`).
- **bobstore — repo created Dec 20, 2026** (robertpelloni/bobstore); **scope defined (tentative) Dec 21, 2026**: an OpenBazaar-like decentralized marketplace spanning overlay networks (Tor, I2P, Freenet, ZeroNet) — transport-agnostic marketplace core with per-network adapters; Robert's "idk" stands over the definition. *(Census updated Dec 29, 2026; the Dec 19 line read "not yet staged.")*; the Dec 19 text continued: the
  living store is the WooCommerce storefront at robertpelloni.com/store.
  The set's second gap.
- **bobsgame — exists as a GitHub org** (bobsgame/*); not a single repo,
  so it is referenced here by name, not pinned.
- **gamelib — named by Robert (Dec 19, 01:26 EST addendum)**; no repo by
  that exact name — the staged game-library category repo is bobgamelib.
- **dublibs — named by Robert (same addendum)**; no repo exists; reading
  of the name uncertain, filed as named.

**OPEN naming question (Robert, Dec 19, 2026: "ganelib and boblibs and
bobgamelibs idk"):** the library naming is unsettled and stays open
until Robert rules. Candidates exactly as given: **ganelib** (as
written), **gamelib**, **boblibs**, **bobgamelibs** — against the
standing facts above (no "gamelib" repo; bobgamelib exists; dublibs is
part of the same unsettled naming space). No renames, no new repos on
this.

**RESOLVED (Dec 30, 2026):** Robert settled the naming as a split —
**boblibs** is the general library (repo created Dec 30, 2026; home of
the authorized S2 contract layer + S3 manifests) and **bobsgamelibs**
is the game library (the bobgamelib repo renamed the same day; the old
name redirects). The "gamelib" lines above read as bobsgamelibs from
this date. dublibs remains as named, unbuilt.

## Included works — complete inventory

Every work this project includes, in its current state. Pinned
references are git submodules under `components/`, pinned at the
live-verified upstream HEADs at staging time (Dec 19, 2026).

**Pinned references (included as submodules):**

| work | path | upstream | pin |
|---|---|---|---|
| bobnet | `components/bobnet` | robertpelloni/bobnet | `444cf579eb6c0ffb49c3b5c818681c89a9e9d69b` |
| bobtorrent | `components/bobtorrent` | robertpelloni/bobtorrent | `c3aa4c2f651007c2404a4cc9d710031c4240a6d6` |
| DAO | `components/dao` | robertpelloni/dao | `e57d5f39578e66182285987470a51adbbf2405df` |
| xrnet | `components/xrnet` | robertpelloni/xrnet | `3fcaf5bc28c10019586175ec5417ca29246f5b68` |
| bobos | `components/bobos` | robertpelloni/bobos | `a7f1f8466fea37a5fb94127b596df5b6e110cd3e` |
| blang (named "boblang" in the directive) | `components/blang` | robertpelloni/blang | `c842b76b5212b769d3a0585b51f862cb26ce742d` |
| Veilid | `components/veilid` | gitlab.com/veilid/veilid | `afc3f13582848d8c01fe56de12ce3088baa949e1` |

**Named components not yet staged (included in the design, no repo yet):**

- **bobmesh** — repo created Dec 20, 2026; scope undefined (see census above, updated Dec 29, 2026).
- **bobstore** — repo created Dec 20, 2026, scope defined (tentative) Dec 21, 2026 (see census above, updated Dec 29, 2026); not yet a component pin (the living store is
  the WooCommerce storefront at robertpelloni.com/store).
- **gamelib** — named by Robert; no repo by that exact name (the staged
  game-library category repo is bobgamelib).
- **dublibs** — named by Robert; no repo exists; name's reading
  uncertain, filed as named.

**Platform / organization components (included by reference, not pinnable):**

- **reddit** — external platform; discussion surface.
- **facebook** — external platform; discussion surface + family graph.
- **bobsgame** — a GitHub org (bobsgame/*), not a single repo.

## Addendum — crime / ethics layer (Robert, Dec 19, 2026, ~01:08 EST)

Verbatim: "gta crime ethics system drug dealing trade merchant system
information compression break into rules laws"

Bobbi's reading (interpretation, filed as such): a GTA-style
crime-and-ethics system is the layer where the super-system's
government/laws, stores, and game modules meet —

- **Laws as data**: the government module's rules/laws are the
  enforceable ruleset; crime is defined as breaking them, so
  law-breaking is a first-class mechanic, not an exception.
- **Crime system**: offenses, detection, enforcement escalation
  (wanted/heat-style), consequences.
- **Ethics system**: a reputation/morality state that tracks actions
  (dealing, trading, law-breaking) and shifts how the world responds.
- **Drug dealing + trade/merchant**: a contraband economy on the
  merchant rail — supply/demand pricing, risk premium, legal storefronts
  (the drug store module) as the legal/illegal boundary.
- **Information compression**: information as a compressible, tradeable
  resource — compressed knowledge moves faster and cheaper but loses
  fidelity (Robert's recurring compression theme).

Also filed with the bobsgameweb lane as a mechanics family for the nD
catalog (crime & ethics mechanics). Mechanics-level design only,
original implementations — no real-world content.

## Addendum — crafting / mining (Robert, Dec 19, 2026, ~01:09 EST)

Verbatim: "crafting mining" — resource extraction and crafting
mechanics join the catalog: mining feeds raw materials into the
trade/merchant economy; crafting converts materials into goods for the
stores and the game. (Filed with the bobsgameweb lane's mechanics
catalog as the gathering/crafting family.)

## Addendum — two more named components (Robert, Dec 19, 2026, ~01:26 EST)

Verbatim: "gamelib and dublibs" — **gamelib** (the game library
component; the natural name for the nD minigame/mechanics library) and
**dublibs** (a library set; reading uncertain — filed as named). Both
recorded as named-by-Robert components; their census state is in the
census above. Nothing was created on the naming alone.

## Reference set

Pinned git submodules under `components/` for the components that exist
as repos, at their live-verified upstream HEADs at staging time:
bobnet, bobtorrent, dao, xrnet, bobos, blang, and the Veilid upstream.
bobmesh and bobstore have repos (Dec 20, 2026) and join this component set if and when Robert stages them as components; reddit,
facebook, and bobsgame are referenced by name (platform / org, not
repos).

## Status

Staged Dec 19, 2026 under the no-build-cycles rule: scope, builder
prompt, and pinned references only. The full composition note lives in
the BDK program record (SPLIT-REGISTRY §9.6).
