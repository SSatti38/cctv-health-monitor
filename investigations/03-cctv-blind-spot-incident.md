# Investigation 03 — CCTV blind-spot incident (synthetic lab data)

> All site details below are invented for training. No real employer, site, or camera data.

## Alert
Health monitoring flags 4 of 60 cameras offline at one site, all on the same network switch, including one covering a main entrance. First seen 02:14, still offline at 02:30 check.

## Evidence
- 4 cameras offline simultaneously; the other 56, including cameras on other switches, are healthy and recording.
- NVR shows "no signal" for the 4; last recorded frames are clean, no tamper alarms.
- Switch uplink responds to ping; no power alarm from the site.
- No access-control events at the entrance during the outage window.

## Analysis
1. Simultaneous loss on one switch points to a network/power fault on that segment, not 4 independent camera failures.
2. The entrance camera being down is the real risk: a coverage blind spot, regardless of cause.
3. No tamper alarms and no door events makes deliberate interference less likely, but it cannot be ruled out until footage either side of the gap is reviewed.

## Verdict
**Probable switch/PoE fault; treat as a security incident until coverage is restored.** Confidence medium until an engineer confirms on site.

## Actions
1. Escalate to site security immediately: entrance is uncovered — increase physical patrols / position a guard until fixed.
2. Raise an urgent engineer ticket with the evidence: switch ID, affected cameras, start time, ping results.
3. Preserve NVR footage from neighbouring cameras for 1 hour either side of the gap.
4. Log a timeline: detection, escalation, patrol change, engineer arrival, restoration, verification recording test.
5. After repair, verify each camera records and plays back — "online" is not the same as recording.

## What I would do next
- Review why one switch can blind an entrance: recommend entrance coverage split across two switches/NVRs.
- Add switch/PoE health to monitoring so the fault alarms before the cameras do.
- Report the coverage gap duration honestly in the incident record — auditors and insurers care about the gap, not just the fix.
