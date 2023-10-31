## Results

**Godot 3.5.3-LTO**, Pi Zero W 2, Raspbian GNU/Linux 11 (bullseye), Linux 6.1.21-v7+ armv7l GNU/Linux

| Benchmark | Result | Parameters |
| --- | --- | --- |
| hugetilemapzoom | 347 | 128x128 |
| lights | 239 | - |
| physicspeak | 3708 | 250 |
| lightsshadow | 331 | - |
| massphysics | 694 | 0.05 obj/s |

**Godot 3.5.3-NON-LTO**, Pi Zero W 2, Raspbian GNU/Linux 11 (bullseye), Linux 6.1.21-v7+ armv7l GNU/Linux

| Benchmark | Result | Parameters |
| --- | --- | --- |
| hugetilemapzoom | 347 | 128x128 |
| lights | 236 | - |
| physicspeak | 3436 | 250 |
| lightsshadow | 329 | - |
| massphysics | 681 | 0.05 obj/s |

**Godot 3.6.X-Dev**, Pi Zero W 2, Raspbian GNU/Linux 11 (bullseye), Linux 6.1.21-v7+ armv7l GNU/Linux

| Benchmark | Result | Parameters |
| --- | --- | --- |
| hugetilemapzoom | 413 | 128x128 |
| lights | 90 | - |
| physicspeak | 3627 | 250 |
| lightsshadow | 329 | - |
| massphysics | 692 | 0.05 obj/s |