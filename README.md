# veto-authority

A quality-floor veto with temporal decay, R(t). Stops low-confidence output from propagating downstream before it does damage.

## The problem

A confidence score is only useful if something is actually willing to act on it. Plenty of systems compute a number, log it, and ship the answer anyway. Scoring without teeth doesn't stop anything.

## What it does

veto-authority is the enforcement layer: below a quality floor, output is blocked rather than passed along. The floor isn't static — it decays over time, R(t), so a veto has to keep earning its authority rather than silently gating everything forever based on a stale threshold. A system that's been reliably correct for a while gets more latitude than one still finding its footing.

## Part of a family

One of several reasoning-layer engines built around routing, scoring, and gating AI output on epistemic grounds. See [davidkirsch.me/builds](https://davidkirsch.me/builds) for how they fit together.
