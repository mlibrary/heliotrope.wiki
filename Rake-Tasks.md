```
./bin/bundle exec ./bin/rails --task 
...
rails admin                                           # Add application-wide admin privileges to a user
rails ci                                              # Run the ci build
...
rails heliotrope:add_sipity_entities                  # Add sipity entites for existing works that were created prior to CC 1.7.0 workflows(sipity)
rails heliotrope:clean_cache                          # Clean the IIIF cache and the uploads directory
rails heliotrope:clear_all_caches                     # clear all lib caches
rails heliotrope:clear_epub_cache                     # clear epub cache
rails heliotrope:clear_webgl_cache                    # clear webgl cache
rails heliotrope:ga_cache                             # cache google analytics data
rails heliotrope:monograph_urls[monograph_id]         # get file_set urls and file_set labels for a monograph
rails heliotrope:output_upload_dates                  # print the upload_dates of all file_sets
rails heliotrope:purge_epub_from_cache                # purge epub from cache
rails heliotrope:purge_webgl_from_cache               # purge webgl from cache
...
rails lib_spec                                        # Run spec in lib directory
rails log:clear                                       # Truncates all/specified *.log files in log/ to zero bytes (specify which logs with LOGS=test,development)
...
rails passwd                                          # Set password for user
rails press                                           # Create a new press
rails press:list                                      # Print info about all the presses
...
rails resque:failures:sort                            # Sort the 'failed' queue for the redis_multi_queue failure backend
rails resque:pool                                     # Launch a pool of resque workers
rails resque:work                                     # Start a Resque worker
rails resque:workers                                  # Start multiple Resque workers
...
rails rubocop                                         # Run style checker
rails rubocop:auto_correct                            # Auto-correct RuboCop offenses
...
rails ruumba                                          # Run RuboCop on ERB files
...
rails sample_iiif_urls                                # Generate riif image-service urls based off of random FileSets that are tiffs
...
rails sitemap:clean                                   # Delete all Sitemap files in public/ directory
rails sitemap:create                                  # Generate sitemaps but don't ping search engines
rails sitemap:install                                 # Install a default config/sitemap.rb file
rails sitemap:refresh                                 # Generate sitemaps and ping search engines
rails sitemap:refresh:no_ping                         # Generate sitemaps but don't ping search engines
...
rails solr:reindex                                    # Enqueue a job to resolrize the repository objects
...
rails staging:seed                                    # Seed the staging database with users
rails staging:unseed                                  # Unseed the staging database with users
...
```