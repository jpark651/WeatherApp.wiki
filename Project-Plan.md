# Base Functionality

## Startup and Exit
The user can run the application by executing the command:
> java –jar 19_WeatherApp.jar

All dependencies are contained within this JAR file.

On initial startup, the user is able to set their current location.

The user can quit the application at any time.

The user's information (including configuration preferences) persists between runs of the program.

## Local Weather View
The user can change their current location, which updates all weather views to show the weather for the new location.

The user can view the current location, and the current weather for this location.

The weather data included is:
* the temperature
* the wind speed and direction
* the air pressure
* the humidity
* the condition of the sky
* an icon representing the sky condition
* the expected minimum and maximum temperature
* the time of sunrise and sunset

The user can select the units in which the weather is displayed.

The user can refresh the weather data. The time at which the weather data was last updated is always shown.


# Additional Components

## Short-term Forecast
The user can view a short-term forecast for their current city. Weather data for the next 24 hours is shown, and is given in 3-hour increments.

The weather data included is:
* the temperature
* the condition of the sky
* an icon representing the sky condition

## Long-term Forecast
The user can view a long-term forecast for their current city. Weather data for the next 5 days is shown, and is given as daily forecasts.

The weather data included is:
* the temperature
* the condition of the sky
* an icon representing the sky condition
* the expected minimum and maximum temperature

## Custom Weather View
The user is able to hide or remove information in the local weather view.

The user can reveal information that has been hidden or removed.

The user's preferences persist between program runs.

## My Locations
The user is able to add new locations to a list of locations, which can then be viewed by the user. Selecting a location from this list changes the current location, and the weather data for all views is updated to the new city immediately.