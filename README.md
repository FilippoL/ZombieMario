# ZombieMario

Game Boy Advance game written in C with the [tonc](https://www.coranac.com/tonc/text/) library (2017). Controls: left and right to move, up to jump.

Status: finished student project, not maintained.

## Layout

- `hello.c`: main program and game loop (started from a tonc demo by cearn, as its header says)
- `mario.*`, `heart.*`: sprites
- `map1.*` to `map14.*`, `whole_map.*`: background graphics
- `marioCollision.*`: collision map

## Building

The repository has no Makefile. It needs a GBA toolchain with tonc (for example devkitARM): copy the sources into a tonc project, build, and run the `.gba` file in an emulator. Not verified.

## Credits and licence

Unofficial fan project, not affiliated with Nintendo. Mario is a Nintendo property. The code is under [GPL-3.0](LICENSE).
