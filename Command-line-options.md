moonbase accepts the following command line options:

* -c, --config: Name of script to load before the window has been created (Default: config.lua)
* -m, --main: Name of script to load after the window has been created (Default: main.lua)
* -d, --data: Path of game to write files to (Default value platform dependent)
* -p, --pool: Specify a number after this flag to have lua use a memory pool of that size in megabytes

The last argument to moonbase, after any command-line options, specifies the zip file containing the lua files to execute. The default zip file that moonbase will look for is "game.zip" within the current directory.