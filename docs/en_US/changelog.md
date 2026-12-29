# Changelog Sensibo Sky

> Reminder: if there is not information about the update, it concerns then only an update from the documentation, traslation or text modifications.

## 27/12/2026

Fix: with several Sensibo devices, the information (temperature, target, state...) could be swapped between them when the API changed the order of the pods. Devices are now matched by their podid.

## 08/12/2025

Add of "Accept-Encoding: gzip" to increase the API calls limit. Thank to ObiWab!

## 26/05/2025

PHP 8.0 compatibility

## 23/01/2023

Bug correction for commands fanLevels.
The actual fanLevels command must be deleted and new commands will be added on the next cron execution.

## 17/12/2022

Add command from the Sensibo Air
Modify layout of the command's list changed since 4.2 version


## 16/10/2020

Error correction in a function that force the mode if the target temperature and the chosen mode is not coherent. For example, if the temperature is 21°, the target temperature is 24° and the mode cool is chosen, the plugin will force heat mode. 

Add an option in the equipment to activate or not the "force mode" function and set a temperature delta in order to decide if the mode is forced or not.

Add the step parameter on slider to have 1° step and not 0.5° by default. For this, wait one minute after updating the plugin before having the new step applied.

## 21/07/2020

Take in account the capabilities list given by the module in order to create only the necessary.
The actual equipments must be deleted in order to recreate correctly the right commands.

## 27/06/2020

First plugin's version.
