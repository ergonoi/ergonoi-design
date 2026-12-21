# ergonoi design contract

The values and rules every ergonoi interface follows. Open `index.html` in a browser; it
needs no server and no network. Published at https://ergonoi.github.io/ergonoi-design/.

- `index.html`: the contract. Part I: colours, type, space, lines, icons, controls, surfaces,
  writing, dark mode, enforcement. Part II: the behaviour of ergonoi Agenda, view by view.
- `tokens.css`: all values (colours, type, space, lines, sizes); the single source for the apps
- `components.css`: reference implementation of the controls and surfaces, built from the tokens
- `contract.css`: layout of the contract page itself
- `fonts/`: the self-hosted fonts with their licences (SIL OFL)
- `shots/`: screenshots of ergonoi Agenda (desktop 1440 × 900, phone 390 × 844)

## Who follows it

The ergonoi apps follow this contract; automated tests of each app check the running
interface against Part I. A change to the interface of an app is checked against this
contract first; a change the contract does not cover changes the contract first, here.

## Copyright

Copyright © 2026 Markus Schatzl <markus.schatzl@ergonoi.com>. All rights reserved. No license is granted to copy, modify or distribute this contract or its parts.
