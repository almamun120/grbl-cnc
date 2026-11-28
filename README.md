# grbl-cnc

Grbl CNC motor-controller firmware for ATmega328P Arduinos (Uno), in two versions.

| Folder | Version |
|---|---|
| `grbl-0.9j/` | Grbl 0.9j (2016-07-26) |
| `grbl-1.1f/` | Grbl 1.1f (2017-08-01, adds jogging) |

Each is an Arduino library; flash by opening `examples/grblUpload` (the standalone `grblUpload` sketch in your upload was identical to this example) and pressing Upload. Grbl officially supports 328p boards only.

## CI / Release
Compiles both versions for Uno; on tags like `v1.0.0` publishes the `.hex` files as a GitHub Release.
