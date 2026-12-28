# Not built. The browser jobs in CI run in this image (read by .github/workflows/playwright-image.yml),
# and Dependabot updates the tag and digest together with @playwright/test (.github/dependabot.yml).
# The tag must match the @playwright/test version in pnpm-lock.yaml; scripts/playwright-image.test.mjs checks it.
FROM mcr.microsoft.com/playwright:v1.66.1-noble@sha256:6e51ecafc37cbc4a35e851b5610767561f89e7f0de7d2e91032b74a24f854199
