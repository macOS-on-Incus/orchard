# Orchard

Orchard is the tool to build the artifacts of the [macOS on Incus](https://github.com/macOS-on-Incus) project. It prepares, compiles, packages and signs all the necessary files to boot a macOS environment on Incus.

## 1-minute setup

```bash
git clone https://github.com/macOS-on-Incus/orchard
cd orchard
./orchard init
./orchard build
./orchard genkeys
./orchard package --sign 15.6
incus storage volume import pool macOS.iso macOS
```

## 5-minute setup

First, clone Orchard with Git and go to its directory:

```bash
git clone https://github.com/macOS-on-Incus/orchard
cd orchard
```

Prepare the development environment with the `init` action. You can pass an optional `--binary` option to setup Orchad to work with a binary distribution (not implemented yet!) or `--source` (the default option) to setup a source distribution.

```bash
./orchard init
```

You can then build all the necessary files with the `build` action:

```bash
./orchard build
```

To be able to sign the EFI binaries, Orchard expects `sb.cer`, `sb.crt` and `sb.key` to be present at its root. If you don’t have these at hand, you can simply generate them:

```bash
./orchard genkeys
```

Finally, to package an installation ISO, you just have to use the `package` action. You can pass an optional `--sign` to sign the binaries, and an optional version string to download the corresponding macOS version (refer to [OpenCore](https://github.com/acidanthera/OpenCorePkg/blob/master/Utilities/macrecovery/boards.json) for the accepted versions). If no version is given, the default one suggested by OpenCore will be downloaded, except if a `com.apple.recovery.boot` directory is present at the root of Orchard, in which case its files will be used.

```bash
./orchard package --sign 15.6
```

Finally, just import the output ISO (`macOS.iso`) into Incus:

```bash
incus storage volume import pool macOS.iso macOS
```