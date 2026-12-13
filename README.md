<div align="center">

# PS5 Jailbreak Research

**Documentation for PlayStation 5 firmware 14.00–14.23 security research,
with a focus on the 14.10 kernel attack surface.**

![Firmware](https://img.shields.io/badge/firmware-14.00--14.23-00439C)
![Status](https://img.shields.io/badge/status-research-orange)
![Kernel R/W](https://img.shields.io/badge/kernel%20R%2FW-not%20demonstrated-red)
![Contents](https://img.shields.io/badge/contents-documentation-blue)

</div>

---

## About

This repository collects research documentation on the PlayStation 5
security stack: WebKit userland research, kernel attack-surface analysis,
and an evidence-graded probe workflow. It is a research record, not a
one-click jailbreak, and it contains **documentation only** — no exploit
code, probes, or capture data are included here.

## Status

- WebKit userland code execution is reported as proven on retail
  firmware 14.00, and read-only kernel recon on retail 14.10. The
  supporting evidence files are not part of this repository.
- **Kernel read/write has not been demonstrated** on 14.10 or any other
  retail firmware in the 14.00–14.23 range.
- Any successful chain would be tethered only, because Secure Boot
  prevents persistence.
- Current blockers and next steps are tracked in [TODO.md](TODO.md).

Claims in these documents are graded by evidence level: **[M]** measured
on hardware, **[R]** reported, **[I]** inferred. Treat anything without a
grade, or graded [R]/[I], as unconfirmed.

## Contents

| File | Description |
|------|-------------|
| [README.md](README.md) | This overview |
| [CHANGELOG.md](CHANGELOG.md) | Research changelog, phases 1–25 |
| [TODO.md](TODO.md) | PS5 14.10 kernel research priorities and open blockers |
| [CONTRIBUTORS.md](CONTRIBUTORS.md) | Project lead and contributor credits |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute evidence and documentation |

## Research focus

The active work targets firmware **14.10**: module-write aiming, an
image-base discriminator, and a kernel read primitive, building on the
WebKit FontFace UAF vector. The Lua loader attack surface is documented
as exhausted. See [TODO.md](TODO.md) for the prioritized task list and
[CHANGELOG.md](CHANGELOG.md) for how the research got here, including
documented dead ends.

## Contributing

Independent replication and well-graded evidence are the most valuable
contributions. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before
opening a pull request.

## Scope, safety and legal

This is defensive and educational security research into the PlayStation 5
platform: vulnerability analysis and reverse engineering for
interoperability and homebrew, on the researcher's own consoles on an
isolated LAN.

- No piracy, no DRM circumvention for copyright infringement, and nothing
  that targets other people's consoles or online services.
- No copyrighted firmware images, keys, or console identifiers belong in
  this repository.
- Modifying a console can brick it and voids warranties. Anything you do
  with this research is at your own risk.

## Credits

Built on the work of the wider PS5 research scene. See
[CONTRIBUTORS.md](CONTRIBUTORS.md) for the full list of contributors and
their work.

## License

No license has been selected yet. Until one is added, all content remains
© its respective authors and no reuse rights are granted.
