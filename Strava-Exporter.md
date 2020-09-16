StravaExporter is a command line program to export Strava activities to your local computer in Garmin TCX file format. These can be downloaded from Garmin Connect or from Strava (though Strava exposes interactive export as GPX or original format, typically FIT format if it came from a Garmin device.) This program allows automating the process so you do not have to do it manually every time. The first time you run the program, it will open a browser for you to log in to Strava and authorize the app to access your data. 

## Usage
> StravaExporter help [verb] 

Display the list of available verbs (commands) if no verb is specified, else display help for the specified verb.

> StravaExporter authorize [--port n]

Authorization is done automatically the first time you run an export, and the authorization persists so only needs to be done once. But it can be redone with this command, for example to modify the permissions granted to the app, or if the default port of 8080 is in use. By default it uses port 8080 to receive the response from Strava, but this can be specified with the -p or --port option. 

> StravaExporter export [--days _n_] [--output-path _path_] [--save-config] [--fix-hrspikes _max_]

Export all activities in the last _n_ days to the specified _output-path_. Days will default to 5 if not provided. If --save-config is specified, the specified days and path will be saved to the config file and used as the defaults on the next run. I had some issues occasionally where my heart rate monitor data would spike to completely unreasonable values. This frequently happens on cool, dry days where the HR strap may not have a good conductivity with skin. The --fix-hrspikes option will replace all heart rate data points above _max_ with the average heart rate computed without these spurious values. 
