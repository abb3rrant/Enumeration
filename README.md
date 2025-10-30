## 1) Conservative multi-port SYN scan (single host) 

```bash
nmap -sS -Pn -n -p 22,80,443 --max-retries 0 --scan-delay 15s --max-rate 1 -T0 --reason -oG - 1.2.3.4
```

Explanation:
- `-sS` : SYN scan — sends SYN and relies on SYN/ACK to indicate open ports (no full connect).
- `-Pn` : skip host discovery (no ping/ICMP/ARP probes).
- `-n` : no DNS resolution (prevents DNS queries).
- `-p 22,80,443` : scan only listed ports (scan fewer ports = fewer probes).
- `--max-retries 0` : do not retry on no-response (avoids extra packets that could trigger thresholds).
- `--scan-delay 15s` : wait 15 seconds between probes to the same target (spreads probes across time to avoid common "N in M seconds" thresholds).
- `--max-rate 1` : limit global probe rate to ~1 packet/sec (prevents bursts).
- `-T0` : paranoid timing template (minimizes parallelism and aggressive timeouts).
- `--reason` : show packet-level reason (so you can see "SYN-ACK" as the reason).
- `-oG -` : output in grepable format to stdout (optional for script parsing).

## 2) Extremely strict single-port check (one probe per 60+ seconds)

```bash
nmap -sS -Pn -n -p 22 --max-retries 0 --scan-delay 65s -T0 --reason 1.2.3.4
```

Explanation:
- Use when an IDS rule detects a single SYN per 60s (very strict). This sends at most one SYN every 65 seconds to that host/port, staying below a "count 1, seconds 60" threshold. Extremely slow but safest against very tight limits.

## 3) Single-port, single-shot (fast check for one port, minimal traffic)

```bash
nmap -sS -Pn -n -p 22 --max-retries 0 -T0 --reason 1.2.3.4
```

Explanation:
- Same as above but without added scan-delay; useful for one-off checks where you only send one SYN. Still uses no retries so only one SYN is sent.

## 4) Spread probes across many hosts (per-host pacing loop)

```bash
while read -r host; do
  nmap -sS -Pn -n -p 22 --max-retries 0 --scan-delay 15s -T0 --reason "$host"
  sleep 15
done < hosts.txt
```

Explanation:
- `hosts.txt` contains one target IP per line. This loop runs a conservative SYN probe per host and sleeps between hosts to reduce per-destination packet density. Spreading probes across hosts avoids hitting per-host thresholds while allowing scanning of many hosts.

## 5) Multi-port, multi-host with global rate cap

```bash
nmap -sS -Pn -n -p 22,80,443 --max-retries 0 --scan-delay 10s --max-rate 1 -T0 --reason -iL hosts.txt
```

Explanation:
- `-iL hosts.txt` : read targets from list. Use with `--max-rate` and `--scan-delay` to keep global and per-host probe rates low. Adjust `--scan-delay` upward if you find rules with stricter per-host thresholds.