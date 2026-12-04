# OMOptim

> [!WARNING]
> OMOptim is no longer maintained and was removed from OpenModelica after
> version 1.28 (see [OpenModelica#18643](https://github.com/OpenModelica/OpenModelica/issues/18643)).
> OpenModelica 1.28 is the last version that can build OMOptim. Use the
> [`maintenance/v1.28`](https://github.com/OpenModelica/OpenModelica/tree/maintenance/v1.28)
> branch of OpenModelica and configure it with `-DOM_OMOPTIM_ENABLE=ON`.
> This repository is archived.

OMOptim is an optimization software for Modelica models.

## Dependencies

- [OpenModelica](https://github.com/OpenModelica/OpenModelica)
- g++ (clang++ does not work)

## Build instructions

Follow the instructions matching your OS:

- [OMCompiler/README.Linux.md](https://github.com/OpenModelica/OpenModelica/blob/maintenance/v1.28/OMCompiler/README.Linux.md)
- [OMCompiler/README.Windows.md](https://github.com/OpenModelica/OpenModelica/blob/maintenance/v1.28/OMCompiler/README.Windows.md)

OMOptim is built as part of the CMake `install` target when OpenModelica is
configured with `-DOM_OMOPTIM_ENABLE=ON` (see
[README.cmake.md](https://github.com/OpenModelica/OpenModelica/blob/maintenance/v1.28/README.cmake.md)).
Start OMOptim from
`/path/to/OpenModelica/build_cmake/install_cmake/bin/OMOptim`.

## Bug Reports

- Submit bugs through the [OpenModelica GitHub issues](https://github.com/OpenModelica/OpenModelica/issues/new).
- [Pull requests](../../pulls) are welcome ❤️
