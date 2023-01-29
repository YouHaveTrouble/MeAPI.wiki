# Setup

## 1. Get MeAPI.jar file

You can download latest release from [here](https://github.com/YouHaveTrouble/MeAPI/releases/latest).

## 2. Set up your enviroment variables

You can find a list of env variables [here](https://github.com/YouHaveTrouble/MeAPI/wiki/environment-variables). Variables will be loaded from the environment itself or from the .env file.

## 3. Run the program

Use java 17 or above to run the jar file. You can provide certain arguments to your startup command. Current available argument list is available [here](https://github.com/YouHaveTrouble/MeAPI/wiki/startup-arguments).


# Configuration

Configuration is done via environment variables and startup arguments. Startup arguments will always override env variables.

## Endpoint behavior

If required configuration is not provided for endpoint to function, that endpoint will return empty json body and 404 status response.

If endpoint has no data due to error with retrieving it from the outside (failed http requests, etc), endpoint will return empty json body and 500 status response.

