> [!WARNING]
> **Kora Framework is in alpha and actively being developed.**
>
> This resource is a work in progress. Features may be incomplete or unstable,
> and APIs, configuration, and behavior may change. It is not ready for production use.
>
> **Help shape Kora:** try it out, share feedback, report bugs through this
> repository’s Issues, and contribute improvements through pull requests.

# kora_target

World, zone and model targeting engine for the Kora framework, built on kora_lib.

## Features

- Target zones (box, sphere, poly), entities, models, bones, and global ped/vehicle/object/player targets.
- Server actions that targets can trigger (`registerServerAction` / `runServerAction`).
- Runtime enable/disable and state inspection.

## Requirements

`kora_lib`.

## Installation

The normal install path is the [Kora installer](https://github.com/KoraFiveM/kora-installer) or the [txAdmin recipe](https://github.com/KoraFiveM/txAdminRecipe). Manually, `ensure kora_lib` then `ensure kora_target`, before any resource that uses targets.

## Configuration

Settings live in `config.lua`. Debug output is off by default.

## Exports

Client: `addBoxZone`, `addSphereZone`, `addPolyZone`, `removeZone`, `addEntity`, `removeEntity`, `addModel`, `removeModel`, `addTargetBone`, `addGlobalBone`, `removeGlobalBone`, `addGlobalType`, `removeGlobalType`, `setEnabled`, `getState`; server: `registerServerAction`, `runServerAction`. See [.workspace/docs/](.workspace/docs/index.md) for the API.

## Compatibility

The resource `provide`s `qb-target` and registers its public exports, so scripts written for qb-target run unchanged. `ox_target` is deliberately not provided; scripts that check for `ox_target` can use the placeholder in [`stubs/ox_target`](stubs/ox_target/README.md).

## Licence

GPL-3.0, see [LICENSE](LICENSE).
