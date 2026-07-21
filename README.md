# Capacitive Crosstalk (Aggressor → Victim)

Interactive single-file explorer for **capacitive crosstalk**: an aggressor `V_agg` couples through
its source resistance **R₁** and the **coupling capacitance C₁** into a victim node loaded by
**R₂ ∥ C₂** to ground.

**Live:** https://borenw.github.io/capacitive-crosstalk/ — *Page 31* of
[Bo's Engineering Curriculum](https://borenw.github.io/).

## What it shows
- **Schematic** `V_agg –[R₁]–[C₁]– V_victim –[R₂∥C₂]– GND`.
- **First-principles**: the band-pass transfer function, the two well-separated time constants, and the
  closed-form victim peak.
- **Interactive transient** on a log-time axis: the R₁-limited response (solid), the **R₁=0 ideal-divider
  reference (dashed)**, with **τ₁** and **τ₂** marked and the peak dotted. Edit V_A / R₁ / C₁ / R₂ / C₂ live.

## Key results (τ₁ ≪ τ₂)

```
τ₁ = R₁·C₁C₂/(C₁+C₂)      (fast, rise)
τ₂ = R₂·(C₁+C₂)           (slow, decay)

V_victim(t) = V_A·R₂C₁/(τ₂−τ₁)·( e^(−t/τ₂) − e^(−t/τ₁) )

V_victim,peak = V_A · C₁/(C₁+C₂) · (τ₁/τ₂)^( τ₁/(τ₂−τ₁) )
V_victim,peak |_(R₁=0) = V_A · C₁/(C₁+C₂)        (ideal capacitive divider, dashed reference)
```

Closed form verified against a full 2-state RK4 simulation (e.g. R₁=50 Ω, C₁=1 pF, R₂=10 kΩ, C₂=5 pF,
V_A=1 V → peak 0.1658 V vs sim 0.1658 V; τ₁=41.7 ps, τ₂=60 ns).

The victim bump peaks at the **capacitive divider** `V_A·C₁/(C₁+C₂)` — set by the caps, not R₁. Cut it by
shrinking C₁ (spacing / shield) or raising C₂; R₁ only stretches the rise, R₂ sets the decay.
