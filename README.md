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

- **bobmesh — NAMED BY ROBERT, NOT YET STAGED.** No repo exists. The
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
- **bobstore — NAMED BY ROBERT, NOT YET STAGED.** No repo exists; the
  living store is the WooCommerce storefront at robertpelloni.com/store.
  The set's second gap.
- **bobsgame — exists as a GitHub org** (bobsgame/*); not a single repo,
  so it is referenced here by name, not pinned.
- **gamelib — named by Robert (Dec 19, 01:26 EST addendum)**; no repo by
  that exact name — the staged game-library category repo is bobgamelib.
- **dublibs — named by Robert (same addendum)**; no repo exists; reading
  of the name uncertain, filed as named.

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
bobmesh and bobstore join this set when they are staged; reddit,
facebook, and bobsgame are referenced by name (platform / org, not
repos).

## Status

Staged Dec 19, 2026 under the no-build-cycles rule: scope, builder
prompt, and pinned references only. The full composition note lives in
the BDK program record (SPLIT-REGISTRY §9.6).
