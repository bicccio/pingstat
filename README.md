# pingstat

Watch latency and packet loss update on a single terminal line.

![pingstat updating the latest, minimum, average and maximum latency and packet loss every half second](./pingstat.gif)

## Run it

On macOS with Python 3.9 or later, run the script from this directory. Specify an IPv4 address or hostname for every run.

```sh
./pingstat google.com          # Ping a hostname once a second
./pingstat -i 0.5 192.168.1.1  # Ping your router every half second
./pingstat -w 60 google.com     # Show the last 60 seconds of statistics
```

Press **Ctrl+C** to stop. By default, statistics cover the entire session. Set `NO_COLOR=1` to disable terminal colors.

## How packet loss works

The script runs one macOS `ping` process and requests its current statistics with `SIGINFO`. The loss count reflects the difference between sent and received packets. A late reply can reduce that count.
