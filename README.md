# Freeride MTB — FROG SWAMP V76

Development build focused on a more grounded trail-bike riding feel.

## V76 physics refinement
- Nonlinear tire-slip response: grip builds progressively rather than using the previous abrupt linear clamp.
- Braking force shares the tire's available grip limit.
- Quadratic aerodynamic drag remains active, with a small rolling-resistance term while the wheels are grounded.
- The existing fixed 1/240 s physics substep and independent front/rear suspension states are retained.
- Existing track generation, controls, scoring, and rider animation remain in place.

## Reference basis
Suspension setup concepts follow SRAM/RockShox guidance: sag, compression support, and rebound damping all affect wheel contact and control. Real-world bike mass varies by category; trail bikes commonly sit around 12–15 kg, while enduro bikes are heavier. The in-game bike's nominal visual class is Trail / All-Mountain.

## Testing status
JavaScript syntax is checked before review. This branch is a development candidate; gameplay feel still requires browser testing on desktop and Android. Production Pages is not changed by this branch.
