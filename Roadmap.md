# Roadmap

## v0.1

- [x] Make `simulant build dreamcast` work - [#109](https://github.com/Kazade/simulant-engine/issues/109)
- [x] Fonts working in DC build (libGL) - [#88](https://github.com/Kazade/simulant-engine/issues/88)
- [ ] Hierarchical culling using `Geoms` - [#102](https://github.com/Kazade/simulant-engine/issues/102)
- [ ] Fix memory corruption in DC libGL fork (on buffer resize)

## v0.2

- Sound in DC build
- Make `simulant build android` work
- Shared index buffer across submeshes
- Reduce MD2 memory usage
- Add support for skeletal animation (.ms3d format)

## v0.3

- Windows native build compiling - [#56](https://github.com/Kazade/simulant-engine/issues/56)
- Make `simulant build windows` work from Fedora - [#55](https://github.com/Kazade/simulant-engine/issues/55)
- Render-to-texture working (with sample) - [#6](https://github.com/Kazade/simulant-engine/issues/6)
- Support for controller screens (e.g. VMU)
- AngelScript behaviours

## v0.4

- Stencil shadows on Fedora, Windows, OSX and Android - [#67](https://github.com/Kazade/simulant-engine/issues/67)
- Faster adjacency info calculation
- Disk caching framework
- Disk caching of adjacency info
- Rumble support

## v0.5

- Better frustum culling using the spatial hash
- Reduce spatial hash insertion cost (and ideally memory usage)
- Point sprites in libGL fork

## v0.6

- Hardware buffer sharing on GL2+ - [#34](https://github.com/Kazade/simulant-engine/issues/34)
