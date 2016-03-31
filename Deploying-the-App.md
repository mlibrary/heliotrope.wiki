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

### Deploy to UM

From the project/heliotrope root, do:

```ruby
bundle exec cap <env-name> deploy
```