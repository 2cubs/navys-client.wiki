# Functionality

* Starting or stopping a service. The _start_ command can only be used on systemd services that are not currently running, and the _stop_ command used only with running services.
* Rerunning (restarting or reloading) a service. A running service can be restarted (reloaded) using the _rerun_ command to avoid stopping and starting it manually.
* Enable or disable a service. THe _enable_ commands activates the automatic startup of a service at boot time. The _disable_ command prevents the automatic startup of a service at boot time, leaving it inactive until it started manually.
* Displays all the active systemd services on your server.

## Display List of Services

* **UNIT**: The name of the systemd unit.
* **LOAD**: This indicates if the unit’s configuration is being loaded by systemd. If it is, the configuration is stored in the server’s memory.
* **ACTIVE**: This states the status of the unit and shows whether it is active or not.
* **SUB**: This provides more detailed information about the unit, which will vary depending on the type of unit, state, and the method the unit runs in.
* **DESCRIPTION**: This short description contains what each unit is and what it does.

Services can be grouped into categories. Grouping must be customizable through the configuration file.

# References

* [What is Systemctl? An In-Depth Overview](https://www.liquidweb.com/kb/what-is-systemctl-an-in-depth-overview/)