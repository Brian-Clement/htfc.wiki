Mostly followed https://github.com/acquia/blt/blob/8.x/readme/deploy.md. 

Running 
```
blt deploy --commit-msg "BLT-000: Example deploy to branch" --branch "develop-build" --no-interaction
```
Creates a full build artifact in `deploy/docroot`, and the branch `develop-build` is pushed to any remote defined in `project.yml` (i.e. GitHub and Acquia).