# Triage Report: Suspicious Process Execution on WORKSTATION-01

## Executive Summary
A suspicious process `invoice.exe` was executed by user `jdoe` on `WORKSTATION-01`. The process initiated outbound communication to `185.199.110.153`. Subsequent log analysis reveals that this IP address also performed automated scanning against the local web server.

## Local Findings
- **Alert Details**: 
  - File: `C:\Users\jdoe\AppData\Local\Temp\invoice.exe`
  - Hash: `5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8`
  - Connection: `185.199.110.153`
- **Log Correlation**:
  - Found match for `185.199.110.153` in `web_access.log`.
  - Evidence of two `POST` requests to `/login.php` with `Scanner/1.0` user-agent.
  - Result: `401 Unauthorized`.

## TI Context
- **IP (185.199.110.153)**: 
  - **GreyNoise**: Classified as "known scanner".
  - **OTX**: Associated with malicious scanning pulses.
- **Hash (5e884898da...)**: 
  - **VirusTotal**: 45/72 detections (Trojan.Downloader/Agent).

## Verdict
**Malicious** (High Confidence)

## Next Steps
1. Isolate `WORKSTATION-01` immediately.
2. Terminate `invoice.exe` and conduct forensic analysis of the host.
3. Perform a global search for the hash `5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8` across the environment.
4. Block IP `185.199.110.153` at the perimeter.
