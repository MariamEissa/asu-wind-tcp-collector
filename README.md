# ASU Wind TCP Collector

Windows-compatible TCP server that collects telemetry from embedded systems, logs it to SQLite, and serves a realtime dashboard.

## Usage

```cmd
python server.py                    # TCP port 21345 + dashboard port 8790
python server.py --port 9999        # custom TCP port
```

Send test data (PowerShell):

```powershell
$c = New-Object Net.Sockets.TcpClient("127.0.0.1", 21345); $w = New-Object IO.StreamWriter($c.GetStream()); $w.WriteLine("T,-72.5,27.3,450,448,320.5,410.0,1,0,1,9.40,48.20,6.65"); $w.Flush(); $c.Close()
```

## Export to CSV

Exports UTF-8 CSV split into columns (`id`, `received_at`, `received_at_iso`, `prefix`, `targetPitch`, `betaAngle`, `RPM`, `RPM_IR`, `Power`, `maxPower`, `systemHomed`, `brakeStatus`, `isAutoMode`, `WindSpeed`, `Voltage`, `Current`):

```cmd
python export_csv.py                                    # print to stdout
python export_csv.py -o data.csv                        # write to file
python export_csv.py --db C:\path\to\data.db -o out.csv # custom db path
```

## Realtime Dashboard

Starts automatically with `server.py`, or run standalone:

```cmd
python dashboard.py                    # port 8790
python dashboard.py --port 8790        # custom port
```

Open http://localhost:8790 for a realtime dashboard with:
- Live feed via Server-Sent Events (pitch, beta angle, RPM, RPM_IR, power in W, wind speed, voltage, current, system status)
- Message rate and data size charts
- Recent readings table

## Remote Access (Cloudflare Tunnel)

To share the live dashboard outside the local network without router setup, download `cloudflared-windows-amd64.exe` from the [cloudflare/cloudflared releases](https://github.com/cloudflare/cloudflared/releases) page into this folder and run it in a second terminal alongside `server.py`:

```powershell
.\cloudflared-windows-amd64.exe tunnel --url http://localhost:8790
```

Share the generated `https://*.trycloudflare.com` link (add `--protocol http2` if the network blocks UDP).

## Telemetry Packet Format

Both `dashboard.py` and `export_csv.py` expect newline-terminated, 13-field comma-separated packets in this exact order:

| Index | Field              | Units / Values |
|-------|--------------------|----------------|
| 0     | `prefix`           | Packet tag (e.g., `T`) |
| 1     | `targetPitch`      | degrees |
| 2     | `betaAngle`        | degrees |
| 3     | `RPM`              | rev/min |
| 4     | `RPM_IR`           | rev/min |
| 5     | `Power`            | W |
| 6     | `maxPower`         | W |
| 7     | `systemHomed`      | `0` or `1` |
| 8     | `brakeStatus`      | `0` (released) or `1` (applied) |
| 9     | `isAutoMode`       | `0` (manual) or `1` (auto) |
| 10    | `WindSpeed`        | m/s |
| 11    | `Voltage`          | V |
| 12    | `Current`          | A |


## Database Schema

`database.py` creates `data.db` in SQLite WAL mode with a single raw-packet table:

| Column      | Type    | Description            |
|-------------|---------|------------------------|
| id          | INTEGER | Auto-incrementing PK   |
| received_at | INTEGER | Unix timestamp         |
| data        | BLOB    | Raw bytes from device  |