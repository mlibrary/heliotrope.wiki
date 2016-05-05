## Deploy application to DCE or UM Environments with Capistrano
### Capistrano Overview
With Capistrano, the code is deployed to `/opt/heliotrope` (or another directory as defined by the `:deploy_to` setting). Within that directory the file `revisions.log` shows the GitHub commit version and the deployer. The working code is defined by the symlink `current`, which points to a timestamped subdirectory of the `releases` directory. Config files containing passwords, log files, and other files and directories that should not update with every code change are stored in the `shared` directory and defined as `:linked_files` and `:linked_dirs` - default Capistrano settings are in `heliotrope/config/deploy.rb`; these can be overridden per environment in the `config/deploy/<env-name>.rb` files.

### Deploy to DCE
You will first need to have your ssh keys associated with the deploy user on the DCE sandbox. Before deploying, also ensure you are using a current version of Ruby and the project's gemset. 
From the project/heliotrope root on your local machine, do:
```ruby
bundle exec cap aws deploy
```

To rollback a deployment, do:
```ruby
bundle exec cap <env-name> deploy:rollback
```

### Deploy to UM Staging
You can deploy the application to the UM environment, which is different than DCE's deployment. 

First, you'll need to set some environment variables on the machine you're deploying from. Here's an example:

```shell
export BRANCH='deploy'
export DIR='/hydra-dev/heliotrope-testing/app'
export HOST='nectar.umdl.umich.edu'
export USER='conorom'
export REPO='https://github.com/curationexperts/heliotrope.git'
```
Set `BRANCH`, `USER`, and `REPO` as you like, but keep `DIR` and `HOST` as is. `BRANCH` will default to `master` if omitted. You will also need to modify your setup so you can get into `nectar` without a password prompt from wherever you are deploying from. If you deploy from an existing UM server, like `tang` or `sunnyd` you should be able to ssh into `nectar` from those machines without a password prompt -- however if you are deploying from a local machine, you'll have to do some extra ssh configurations (see `ProxyCommand`).

From the project/heliotrope root, do:

```ruby
bundle exec cap staging deploy
```

Note that you can also get Capistrano to set the variables for you, which can certainly make it easier to track what you've been doing in your shell history. Note that the quotes are optional here:

```ruby
bundle exec cap staging deploy HOST='nectar.umdl.umich.edu' USER='conorom' DIR='/hydra-dev/heliotrope-testing/app' BRANCH='deploy'
```

View the application at:

[http://heliotrope-testing.hydra.lib.umich.edu/]

One caveat to be aware of is that (and this should only be of concern when changing repo) the setting on the server you are deploying to (found in ./repo/config) can completely override the value you gave the Capistrano command. On nectar that file is located here (for heliotrope):
```shell
/hydra-dev/heliotrope-testing/app/repo/config
```
[Here](https://coderwall.com/p/4k1lja/fixing-capistrano-3-deployments-after-a-repository-change) is a nice explanation of this issue.
