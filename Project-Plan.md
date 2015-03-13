# Base Functionality

## Startup and Exit
The user will be able to run the application by executing the command:
> java –jar 19_WeatherApp.jar

All dependencies will be contained within this JAR file.

On initial startup, the user will be able to set their current location.

The user will be able to quit the application at any time.

The user's information (including configuration preferences) will persist between runs of the program.

## Local Weather View
The user will be able to change their current location, which will update all weather views to show the weather for the new location.

The user will be able to view the current location, and the current weather for this location.

The weather data included will be:
* the temperature
* the wind speed and direction
* the air pressure
* the humidity
* the condition of the sky
* an icon representing the sky condition
* the expected minimum and maximum temperature
* the time of sunrise and sunset

The user will be able to select the units in which the weather is displayed.

The user will be able to refresh the weather data. The time at which the weather data was last updated will always be shown.


# Additional Components

## Short-term Forecast
The user will be able to view a short-term forecast for their current city. Weather data for the next 24 hours will be shown, and will be given in 3-hour increments.

The weather data included will be:
* the temperature
* the condition of the sky
* an icon representing the sky condition

## Long-term Forecast
The user will be able to view a long-term forecast for their current city. Weather data for the next 5 days will be shown, and will be given as daily forecasts.

The weather data included will be:
* the temperature
* the condition of the sky
* an icon representing the sky condition
* the expected minimum and maximum temperature

## Custom Weather View
The user will be able to hide or remove information in the local weather view.

The user will be able to reveal information that has been hidden or removed.

The user's preferences will persist between program runs.

## My Locations
The user will be able to add new locations to a list of locations, which can then be viewed by the user. Selecting a location from this list will change the current location, and the weather data for all views will be updated to the new city immediately.