Excute the following command:

`php artisan it
`

`php artisan it:fix `

`php artisan it:generate `

`php artisan it:hey `

`php artisan it:install `

`php artisan it:uninstall `

Each commands of these will save you a lot, first with the command:
***

`php artisan it:fix`

This command will fix all the issues that you can face when working on different environments e.g. Windows, Linux, Mac
like files privelages

``
storage / 
-storage/app
-storage/framework
--storage/framework/cache
--storage/framework/sessions
--storage/framework/testing
--storage/framework/views
-storage/logs
``

fixes and clean this paths; to make your environment ready without searching how to fix these issues 

save a lot of time searching for fixes 

clear the sessions but asks you before if you want to execute this command

cache your paths

clears faulty files produced by Laravel stored when Laravel shows you some errors (optional command)

and lots more 

Let me show you more details showing what this command preforms in a few lines hoping it will make it more clear


terminal:it phpanonymous$ php artisan it:fix
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. route cache file removed
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. route cache file created
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. Remove the configuration cache file
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. Rebuilded the cached package manifest
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. Flush the application cache
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. Create a cache file for faster configuration loading
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. Flush expired password reset tokens
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. Remove the compiled class file
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. Clear all compiled view files is done
[▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓] < 1 sec
It🍺' .::. 👍 Path Folder (storage)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/app)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/app) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/app/public)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/app/public) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/framework)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/framework) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/framework/cache)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/framework/cache) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/framework/sessions)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/framework/sessions) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/framework/testing)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/framework/testing) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/framework/views)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/framework/views) is CHMOD 755
It🍺' .::. 👍 Path Folder (storage/logs)  =>drwxr-xr-x| CHMOD is = (755)
it🍺 Good Job 👍 Folder Permission 😍 (storage/logs) is CHMOD 755