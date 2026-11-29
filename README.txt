COHEN FAMILY WEBSITE - STATIC VERCEL PACKAGE

IMPORTANT: This package is a plain HTML static website.

Files at repository root:
- index.html
- privacy.html
- vercel.json
- public/ (three image assets)

Do not add a package.json or a build script. No build step is needed.

Vercel Project Settings > Build and Deployment:
- Framework Preset: Other
- Root Directory: ./
- Build Command: Override enabled, leave the field EMPTY (no command)
- Output Directory: Override enabled, set to .
- Install Command: Override enabled, leave the field EMPTY (no command)

Then push these files to the ROOT of the GitHub repository connected to the existing Vercel project and redeploy Production.
Do not upload the ZIP itself into GitHub. Extract it first and upload the CONTENTS.
