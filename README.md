> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_pawnshop

Pawn shop for the Kora framework, built on the kora_lib AppShell: sell items for cash and melt items into materials.

## Features

- Sell configured items at fixed prices (cash or bank)
- Melting: inputs, completion times and uncollected rewards are tracked server-side; pickup ignores client-supplied quantities and inventory-full retries only deliver what is still owed
- Optional opening hours on the in-game clock
- Pending melts last for the current character session; logout, disconnect or restart clears them

## Requirements

- `kora_lib`, `kora_core`, `kora_sql`, `kora_target`

## Installation

The normal install path is the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe), which installs this resource and orders it correctly. To install manually, copy this folder into `resources` and start it after its dependencies:

```cfg
ensure kora_lib
ensure kora_core
ensure kora_sql
ensure kora_target
ensure kora_pawnshop
```

## Configuration

Settings live in `shared/config.lua`: `Config.PawnLocation`, `Config.BankMoney`, `Config.UseTimes`, `Config.TimeOpen`, `Config.TimeClosed`, `Config.PawnItems` and `Config.MeltingItems` (`meltTime` in minutes per item).

## Tests

Run `lua .workspace/test/smoke/melting.lua` from this repository, with `kora_inventory` and `kora_lib` checked out alongside it. It uses the real inventory, pawnshop and list validation code with a controlled clock and host stubs; it does not start FiveM or write SQL.

Full documentation: see [.workspace/docs/](.workspace/docs/index.md).

## Credits

Originally derived from the QBCore Framework resource of the same purpose (copyright Joshua Eger and QBCore contributors, GPL-3.0); rewritten for the Kora framework.

## Licence

GPL-3.0, see [LICENSE](LICENSE).

    QBCore Framework
    Copyright (C) 2021 Joshua Eger

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>
