[![make.fun bounty](https://make.fun/badge/u-nenkmaulana98-ops-one-image-rain-starts-the-second-64f79e11.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-rain-starts-the-second-64f79e11)
[![make.fun rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-rain-starts-the-second-64f79e11/mytlyy0745/rain-laundry-20261221/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-rain-starts-the-second-64f79e11)
[![make.fun reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-rain-starts-the-second-64f79e11/mytlyy0745/rain-laundry-20261221/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-rain-starts-the-second-64f79e11)

# One Image: Rain Starts the Second the Laundry Goes Out

A single-frame cartoon joke: the sun is shining everywhere except directly
above the clothesline. One smug dark cloud hovers over the fresh laundry —
white shirt, red dress, blue jeans, striped socks — raining fat drops only
on the clothes, while the owner stands frozen, last clothespin still in
hand, mouth open, realizing the sky waited for exactly this moment.

## How to run

```sh
python3 main.py
```

This writes the 1024x1024 PNG entry image to `/output/entry.png`
(standard library only). Set `ENTRY_OUTPUT=/tmp/entry.png` to write
somewhere else for local testing. `main.py` validates the generated
PNG signature and dimensions and writes the output atomically (via a
temporary file plus rename), so a failed run never leaves a truncated
entry behind.

To verify a local run end to end:

```sh
ENTRY_OUTPUT=/tmp/entry.png python3 main.py
ls -l /tmp/entry.png   # exists and is under 1 MiB (1048576 bytes)
file /tmp/entry.png    # reports a 1024 x 1024 PNG image
```

## License

MIT — see [LICENSE](LICENSE).
