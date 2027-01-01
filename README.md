# pingstat

Watch latency and packet loss update on a single terminal line.

![pingstat updating the latest, minimum, average and maximum latency and packet loss every half second](./pingstat.gif)

## Run it

On macOS with Python 3.9 or later, run the script from this directory. Specify an IPv4 address or hostname for every run.

```sh
./pingstat github.com               # Ping once a second
./pingstat -i 0.5 www.wikipedia.org # Ping every half second
./pingstat -w 60 www.apple.com      # Show statistics for the last 60 seconds
./pingstat -g github.com            # Graph the last 20 pings
```

With `-g` (`--graph`), the tallest bar marks the highest latency in the last 20 pings. A red `×` marks a timeout. If the reply arrives late, its bar replaces the `×`.

Press **Ctrl+C** to stop. By default, statistics cover the entire session. Set `NO_COLOR=1` to disable terminal colors.
