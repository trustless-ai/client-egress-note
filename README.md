# Client egress note (placeholder)

A working-group note (CC0), not started yet: checkable records of what an AI client sends out on its own (its background connections, not the agent's tool calls), compared against a list of hosts the vendor publishes in advance.

**Status:** placeholder so the thread isn't lost. Writing starts in January 2027.

**Authors:** Tiago Merlini (@GobRoss), Fede (@babyblueviper1) — comparison section.

**Where it came from:** trustless-ai WG, 28 Dec 2026: proposal (msg 9009), Fede's reply with the existing standards (9010), Pavlo's point on matches vs coverage (9018), Fede's plan for the comparison section (9025).

## Planned sections

- **Record:** per connection or window: app, device, host, time, approximate bytes; signed by the observer, hash-chained. Base: IPFIX (RFC 7011 / 5655 §9 signatures), signed syslog (RFC 5848) for sequencing and gaps, MUD (RFC 8520) for the declared side.
- **Declared list:** versioned, with a validity window; the comparison uses the list published before the observation window.
- **Mandatory fields:** whether the observer is independent of the vendor; the periods when it wasn't running.
- **Comparison (Fede):** results and test cases. Matches and coverage reported separately; an undeclared host is a finding even under partial coverage; gaps mean only "no mismatch during covered periods"; unattributed hosts get their own result.
- **What it can't claim:** no content (TLS), and the observer is a trusted party on the same machine, so this is an attestation, not a recomputation.
