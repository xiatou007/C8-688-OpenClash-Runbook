# Novixlink VPS Quality Report

Date: 2026-08-31 (Asia/Hong_Kong)

## Target and scope

- Target: Novixlink VPS, reached from the M2 Air SSH alias `novix-ntt`.
- Provider: NTT America, AS2914, United States.
- Public IPv4 is intentionally redacted as `192.220.*.*`.
- NodeQuality tests were executed on the VPS itself. This measures VPS egress quality; it does not replace a carrier-to-VPS test from every client device.
- Tests: HardwareQuality fast mode, IPQuality IPv4 privacy mode, NetQuality IPv4 ping mode, plus a low-data backroute pass.
- No full bandwidth test was run in this pass, to avoid unnecessary traffic on the small VPS.

## Results

### Hardware

- Virtualization: KVM.
- OS: Debian GNU/Linux 12 (bookworm), kernel 6.1.0-10-amd64.
- CPU: 1 vCPU / 1 thread, Intel Xeon Gold 6230 class, about 2.1 GHz.
- Memory: 709 MiB total; about 474 MiB available during the hardware test.
- Swap: 0 B.
- Disk: 10 GB virtual XFS disk; about 2 GB used and 8 GB free after cleanup.
- This is suitable for a light Xray proxy, but has limited headroom for high concurrency or multiple large streams.

### IP quality

- Native US data-centre IP; no proxy, Tor, or VPN classification in the tested databases.
- Risk scores were low. Blacklist result: 0 blacklists out of 423 valid checks; one database returned a non-blacklist flag.
- ChatGPT, YouTube, Netflix, Disney+, TikTok, Amazon Prime Video and Reddit were detected as US native unlock at test time.
- Outbound TCP port 25 was blocked, which is normal for a proxy VPS and is unrelated to Xray, SSH or web browsing.

### Network quality

- VPS local policy: open network without NAT, BBR congestion control, `fq` queue discipline.
- VPS-to-China sample latency:
  - China Telecom: about 145-180 ms.
  - China Unicom: about 150-280 ms, with some higher regional samples.
  - China Mobile: about 160-205 ms.
- These values are consistent with a US West Coast NTT path. Peak-hour carrier behaviour still needs a separate time-series measurement.

### Service health

- Xray service remained `active` throughout testing.
- Xray 443 listener remained available.
- Xray process memory was about 30 MB at the final check; no abnormal sustained CPU usage was observed.
- NodeQuality temporary directories, mounts and test processes were absent after cleanup.

## Client-path check from M1 Pro

- M1 Pro to the VPS: 10/10 ICMP replies, 0% packet loss.
- Average RTT: 166.2 ms; maximum 173.0 ms; standard deviation 2.9 ms.
- TCP ports 22 and 443 were reachable.
- M1 Pro did not authenticate in the current session because its SSH key and alias are different from the M2 Air setup. No private key was copied and no VPS `authorized_keys` entry was changed.

## Operational conclusion

The current Novixlink IP and route are good for a fixed US exit and ordinary Codex, SSH and browser traffic. The main limitation is the VPS size, not the IP reputation or the measured route. Keep the current node for now; do not switch nodes or change Xray/Clash routing based on this report alone.

Full bandwidth, peak-hour loss, and long-duration throughput remain unmeasured.

## Changes and privacy boundary

- No Xray configuration, Clash configuration, firewall rule, route, UUID, Reality key, password or token is included here.
- No Xray restart was performed.
- Direct diagnostic subtests temporarily installed measurement dependencies on the VPS; those packages, their automatic dependencies, apt cache, and the downloaded `nexttrace` binary were removed afterwards.
- This report is intentionally safe for a public GitHub runbook. Keep the original deployment scripts and credentials outside the public repository.
