# Buckaroo

You can find self-contained executables on the [releases page](https://github.com/LoopPerfect/buckaroo/releases).

## Linux

Portable: 

```bash
$ wget https://github.com/LoopPerfect/buckaroo/releases/download/v2.2.0/buckaroo-linux -O buckaroo
$ chmod +x ./buckaroo
$ ./buckaroo
```

With Linuxbrew:

```bash
$ brew install loopperfect/lp/buckaroo
```

## macOS

With Homebrew:

```bash
$ brew install loopperfect/lp/buckaroo
```

Or without Homebrew:

```bash
$ wget https://github.com/LoopPerfect/buckaroo/releases/download/v2.2.0/buckaroo-macos -O buckaroo
$ chmod +x ./buckaroo
$ ./buckaroo
```

## Windows

Use the [Chocolatey package](https://chocolatey.org/packages/buckaroo): 

```bash
choco install buckaroo
```

Download [buckaroo.exe](https://github.com/LoopPerfect/buckaroo/releases/download/v2.2.0/buckaroo-windows.exe) from the [release page](https://github.com/LoopPerfect/buckaroo/releases/v2.2.0).

### Telemetry

Buckaroo contains telemetry so that we know how many users we have for each platform. We generate a random UUID on first launch, and no personal information is sent. Please refer to the [source-code](https://github.com/LoopPerfect/buckaroo/blob/master/buckaroo/Telemetry.fs) or open an issue if you are unsure. 

To _completely_ disable this, just set the `BUCKAROO_TELEMETRY_OPT_OUT` environment variable to any value: 

```bash
export BUCKAROO_TELEMETRY_OPT_OUT=1
```

# Buck

Buckaroo uses [Buck](https://buckbuild.com/) as a packaging format and build system, so you will also need to [install that](https://buckbuild.com/setup/getting_started.html). 

You can install Buck in a number of ways, so here is an overview of the options to help you decide: 

 * Linux 
   - Debian package (see the [Buck releases](https://github.com/facebook/buck/releases))
   - Linuxbrew (use [this tap](https://github.com/facebook/homebrew-fb))
   - Portable (maintained by us, see below)
 * macOS 
   - Homebrew (use [this tap](https://github.com/facebook/homebrew-fb))
   - Portable (maintained by us, see below)
 * Windows 
   - Chocolatey (use [this Chocolatey package](https://chocolatey.org/packages/buck))

Comprehensive instructions are [provided by Facebook](https://buckbuild.com/setup/getting_started.html). 

## Portable

Often, the *quickest* way to get up and running with Buck is to use our Warp bundles. These are portable applications that you can just download and run! 

### Linux

```bash
# Linux
$ wget https://github.com/njlr/buck-warp/releases/download/v0.3.0/buck-2019.01.10.01-linux -O buck
$ chmod +x ./buck
$ ./buck
```

### macOS

```bash
# macOS
$ wget https://github.com/njlr/buck-warp/releases/download/v0.3.0/buck-2019.01.10.01-osx -O buck
$ chmod +x ./buck
$ ./buck
```

### Windows

Download [buck.exe](https://github.com/njlr/buck-warp/releases/download/v0.3.0/buck-2019.01.10.01-windows.exe)
from the [release page](https://github.com/njlr/buck-warp/releases)

This can also be done directly using PowerShell:

```
wget https://github.com/njlr/buck-warp/releases/download/v0.3.0/buck-2019.01.10.01-windows.exe >buck.exe
./buck.exe version
```