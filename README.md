# ergonoi design contract

The values and rules every ergonoi interface follows. Open `index.html` in a browser; it
needs no server and no network. Published at https://ergonoi.github.io/ergonoi-design/.

- `index.html`: the contract. Part I: colours, type, space, lines, icons, controls, surfaces,
  current deviations, open decisions. Part II: the behaviour of ergonoi Agenda, view by view.
- `tokens.css`: all values (colours, type, space, lines, sizes); the single source for the apps
- `components.css`: reference implementation of the controls and surfaces, built from the tokens
- `contract.css`: layout of the contract page itself
- `fonts/`: the self-hosted fonts with their licences (SIL OFL)
- `img/`, `shots/`: screenshots of ergonoi Agenda (desktop 1440 × 900, phone 390 × 844)

## Who follows it

- [ergonoi-agenda](https://github.com/ergonoi/ergonoi-agenda): `clients/web/e2e/33-contract.test.mjs`
  checks the running app against Part I; the known deviations are listed in
  `contract-baseline.json` beside it. `clients/web/e2e/design-shots.mjs` writes the
  screenshots of `shots/` into a checkout of this repository beside it (`../ergonoi-design`,
  or `DESIGN_DIR`).
- [ergonoi-map](https://github.com/ergonoi/ergonoi-map): `test/22-contract.test.mjs` applies the
  same checks to the map.

A change to the interface of either app is checked against this contract first; a change the
contract does not cover changes the contract first, here.

The history of this repository before it stood on its own is that of the directory `design/`
in ergonoi-agenda (0.9.34 to 0.9.55).
