> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# qb-pawnshop
Pawn Shop For QB-Core

Melting inputs, completion times and uncollected rewards are tracked on the
server. Pickup ignores client-supplied quantities, and inventory-full retries
only deliver rewards still owed. Pending melts last for the current character
session; logout, disconnect or a resource restart clears them.

Run `lua test/smoke/melting.lua` from this repository, with `kora_inventory` and
`kora_lib` checked out alongside it. The regression uses actual inventory,
pawnshop and list validation code with a controlled clock and host stubs;
it does not start FiveM or write SQL.

# License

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

Full documentation: see [docs/](docs/index.md).

## Install

1. Install with the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe), or copy this folder into your `resources` directory.
2. Make sure its dependencies start first: `kora_lib`, `kora_core`, `kora_sql`, `kora_target`.
3. Add `ensure kora_pawnshop` to your `server.cfg`.

## Configuration

Settings live in `shared/config.lua`. Debug output is off by default.
