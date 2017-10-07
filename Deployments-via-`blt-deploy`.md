Mostly followed https://github.com/acquia/blt/blob/8.x/readme/deploy.md. 

Running 
```
blt deploy --commit-msg "BLT-000: Example deploy to branch" --branch "develop-build" --no-interaction
```
Creates a full build artifact in `deploy/docroot`, and the branch `develop-build` is pushed to any remote defined in `project.yml` (i.e. GitHub and Acquia).

# Making deployments

## Develop

To deploy to develop, run: 
```
blt deploy --commit-msg "BLT-000: Example deploy to branch" --branch "develop-build" --no-interaction
```

This will create a full build artifcat in `deploy/docroot`, and deploy **that directory only** to the branch `develop-build`.  It is pushed to any remote defined in `project.yml` (i.e. GitHub and Acquia at present).

### Cloud Hooks

Additionally, this performs some cloud hooks that are integrated with Acquia BLT.  Notice when you perform this, visiting the dev site you will see your changes have all been imported.

### To Do

Configure Travis to deploy to `develop-build` automatically whenever a PR is merged into `develop`.

## Staging

To deploy to staging, run:
```
blt deploy --commit-msg "Creating release 1.0.0." --tag "1.0.0"
```
This will create a tag for the artifact, which can be checked out on staging and production.

### To Do

- [ ] Figure out tagged deploys
- [ ] Automate this via Travis