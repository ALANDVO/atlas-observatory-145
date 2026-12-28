# Changelog

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

Completed this round:
- Fixed issue #1228: Learner accounts can now access /api/courses endpoint
  - Added /api/courses -> "courses" mapping in LEARNING_SURFACE_MAP
  - Included "courses" in LEARNER_DEFAULT_SURFACES in auth.py
  - Included "courses" in default user_surfaces in learning_access.py
- All acceptance criteria for foundation-skeleton verified

## 1.4.0 — work-in-progress checkpoint
## 1.4.1 — work-in-progress checkpoint
- Fixed LEARNER_DEFAULT_SURFACES in deeptutor/api/routers/auth.py to include "courses",
  ensuring the /check-surface/ endpoint correctly reports courses as allowed for learner accounts,
  matching the behavior of assert_learning_surface.
## 1.3.0 — work-in-progress checkpoint
## 1.2.0 — work-in-progress checkpoint
## 1.1.0 — work-in-progress checkpoint
## 1.0.0 — work-in-progress checkpoint

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
