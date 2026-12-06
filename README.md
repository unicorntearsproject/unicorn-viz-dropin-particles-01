# effects-particles — Unicorn Viz effect pack

**Version 0.10.2**


particle systems

Each effect subclasses `unicornviz.effects.base.BaseEffect` and is auto-discovered.

## Changelog

- **0.10.2** — Particle Storm keeps all its particles distinct instead of collapsing onto ~24 within two minutes (P2-16); Fireworks draws into the caller's viewport and leaves it set (P2-19); Starfield's music rays no longer scramble on audio wobble (E3).
- **0.10.1** — Fireworks and Particle Storm no longer jump when the speed changes: both integrate speed on the CPU and now declare `SPEED_TIME_BIAS` / `SPEED_TIME_SCALE` 1 / 0 so core's `apply_speed` leaves their clock alone (audit 2026-11-26 P2-1).
- **0.10.0** — Particle Storm's particle budget is a live `particles` parameter (10k–600k, default 150k) on the config editor's Effects tab; the transform-feedback buffers rebuild when it moves. `[effects.ParticleStorm] particles` seeds it.
- **0.9.0** — initial versioned release.
