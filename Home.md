Welcome to the u-bmc wiki!

# Boot time tweaking

Things we know add seconds when booting and what can be done.

## Verified boot

Verified boot adds about 8 seconds in simulator before the real kernel has been kexec'd.

## Ubifs
You can tweak what compression Ubifs is created to use. LZO and Zlib is what linux supports, we're using Zlib right now as it buys about 10% space. At 2019-04-08 the measurement was LZO at 13.35 MiB and Zlib at 12.29 MiB (46% vs 42% free).

It adds 1-2 seconds to the boot time though in the simulator (but the simulator is pretty slow)
Loader stage: 6.5 sec (LZO) - > 7.6 sec (Zlib)
