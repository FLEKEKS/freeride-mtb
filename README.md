# Freeride MTB — FROG SWAMP V76

Development build with the assembled Trail / All-Mountain bike and refined riding physics.

## V76 bike integration
- Added one complete Frog Swamp Trail MTB image as a single assembled sprite.
- The bike is rendered as one cohesive image; the rider remains a separate animated game element.
- Wheels are redrawn as live physics elements so rotation, tire contact, and front/rear suspension travel remain responsive.
- The assembled image is precached by the service worker for offline play.

## V76 physics refinement
- Nonlinear tire-slip response for smoother progressive grip.
- Braking force shares the available tire-grip limit.
- Quadratic aerodynamic drag and grounded rolling resistance.
- Retains independent front/rear suspension states and the fixed 1/240 s physics substep.

## Testing status
- Both inline JavaScript blocks pass syntax validation.
- Asset path and service-worker precache entry are included.
- Full browser/Android gameplay validation is still required before production release.
- Production GitHub Pages is not changed by this development branch.
