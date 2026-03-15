---
"@googleworkspace/cli": patch
---

Fix security vulnerability (TOCTOU) by ensuring atomic file writes use restrictive 0600 permissions from the moment of creation.
