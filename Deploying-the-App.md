## Deploy application to UM Environments with Capistrano
### Capistrano Overview
With [Capistrano](http://capistranorb.com/), the code is deployed to `/hydra-dev/heliotrope-$TARGET` (or another directory as defined by the `:deploy_to` setting such as `/hydra` in production). Within that directory the file `revisions.log` shows the GitHub commit version and the deployer. The working code is defined by the symlink `current`, which points to a timestamped subdirectory of the `releases` directory. Config files containing passwords, log files, and other files and directories that should not update with every code change are stored in the `shared` directory and defined as `:linked_files` and `:linked_dirs`.

### Deploy to UM

All Capistrano configuration is in the `heliotrope-deploy` project. You need to run deploys from within that project. On nectar, that's `/hydra-dev/heliotrope-deploy`.

To deploy to the staging deploy target, first ssh to `nectar` and then:

```
cd /hydra-dev/heliotrope-deploy
bundle exec cap staging deploy
```

Part of the deploy process is a question asking you which branch you'd like to deploy. Either enter a specific branch, or just hit `enter` for `master`. __The deploy process will not complete without your input__. 

This process is the same with both `preview` and `production` deploy targets. From nectar do:

```
cd /hydra-dev/heliotrope-deploy
bundle exec cap preview deploy
# or for production
bundle exec cap production deploy
```

It's theoretically possible to deploy from your local environment if you want to, but you need to checkout and install the `heliotrope-deploy` project in order to do so. The repo is at `nectar:/hydra-dev/bare-repos/heliotrope-deploy.git`. If you get it working, update this wiki page with instructions.


View the application(s) at:

https://heliotrope-staging.hydra.lib.umich.edu/

https://heliotrope-preview.hydra.lib.umich.edu/ (accessible from off-campus)

https://www.fulcrum.org

