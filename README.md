[![Build Status](https://github.com/pqrs-org/cpp-osx-process_info/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-process_info/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-process_info/blob/main/LICENSE.md)

# cpp-osx-process_info

A utility for `ProcessInfo`.

## Install

Copy `include/pqrs` into your include directory.

And then configure your project as follows:

- Add `src/pqrs/osx/process_info/PQRSOSXProcessInfoImpl.swift`
- Add `include/pqrs/osx/process_info/impl/Bridging-Header.h` as Bridging Header.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
