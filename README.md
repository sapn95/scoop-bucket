# sapn95 Scoop bucket

[![Tests](https://github.com/sapn95/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/sapn95/scoop-bucket/actions/workflows/ci.yml) [![Excavator](https://github.com/sapn95/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/sapn95/scoop-bucket/actions/workflows/excavator.yml)

[Scoop](https://scoop.sh) bucket for [tokendealer](https://github.com/sapn95/tokendealer), a CLI that tracks what each coding-assistant subscription has left and hands tasks to the official CLIs.

## Install

```pwsh
scoop bucket add sapn95 https://github.com/sapn95/scoop-bucket
scoop install sapn95/tokendealer
```

The Windows build is a static `tokendealer.exe` for x86_64 and arm64. It is not code signed.

## Updates

A scheduled workflow runs `checkver` against the tokendealer releases and commits new versions and hashes to `main`.

## Issues

Problems with the manifest belong here. Problems with tokendealer itself belong in the [tokendealer repository](https://github.com/sapn95/tokendealer/issues).
