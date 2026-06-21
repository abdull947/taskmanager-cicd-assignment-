# Reflection

**What does each stage of the pipeline protect against?**
The lint stage (`black --check` + `flake8`) catches style inconsistencies and
basic code-quality issues before they get merged, keeping the codebase
readable and consistent across contributors. The test stage catches
*behavioral* regressions — it verifies the API still does what it's supposed
to do (returns the right status codes, persists tasks, rejects bad input)
every time someone pushes a change. The deploy stage protects production
from ever receiving code that hasn't passed both of the checks above.

**Why does the order matter?**
If `deploy` ran before `test`, broken code could reach production before
anyone — human or pipeline — noticed it was broken. The whole point of
gating `deploy` with `needs: test` is that a failing test stops the pipeline
in its tracks, so bad code never gets the chance to deploy. Order encodes a
trust relationship: each stage only runs once the previous one has vouched
for the code.

**What's one thing you'd add to make this closer to a real production setup?**
I'd add a real deployment target (e.g., a Render or Railway deploy hook
triggered via a GitHub Secret) instead of the simulated `echo` step, plus a
staging environment that deploys automatically on every merge to `main`,
with production deploys gated behind a manual approval step. I'd also add a
test matrix across multiple Python versions to catch version-specific bugs
earlier.
