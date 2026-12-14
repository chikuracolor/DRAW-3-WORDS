DRAW 3 WORDS - GitHub Pages upload package

IMPORTANT: Upload the CONTENTS of this folder to the ROOT of your existing
GitHub repository named DRAWDRAWDRAW. Do not upload the enclosing folder.

The repository root should contain:
  package.json
  next.config.mjs
  app/
  public/
  .github/workflows/deploy.yml

The workflow installs dependencies without requiring a lockfile and builds
Next.js as a static export. The Next.js config automatically sets the GitHub
Pages base path from GITHUB_REPOSITORY, so the repository name does not need
hard-coding.

After uploading and committing to main, open the Actions tab and wait for
"Deploy DRAW 3 WORDS to GitHub Pages" to finish successfully. In Settings >
Pages, the source should be GitHub Actions.

This package currently stores coins and drawings in the visitor's browser
(localStorage). It does not provide cross-device accounts, cloud backups, or
public sharing of drawings.
