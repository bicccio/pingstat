# pingstat

Live IPv4 ping statistics on one terminal line. Requires macOS and Python 3.9 or later. Run the executable directly from this directory.

```sh
./pingstat
./pingstat -i 0.5 192.168.1.1
./pingstat -w 60 google.com
```

Press Ctrl+C to stop. The default target is `1.1.1.1`. Set the interval in seconds with `-i` (default 1). Use `-w` to limit the statistics to a rolling window in seconds. By default, statistics cover the entire session.

```text
last 13.83 ms | min 13.83 avg 14.28 max 14.73 ms | lost 0 (0.0%)
```

The script runs one macOS `ping` process and requests its current statistics with `SIGINFO`. The loss count reflects the difference between sent and received packets. A late reply can reduce that count.
