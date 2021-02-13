
### InfluxDB

Via **Supervisor** -> **Add-on store**: Install the plugin: InfluxDB

After installing it, stay on the **Info** tab and enable: **Show in sidebar**

And click **Start** (still on the Info tab).

Now in the left menu of Home Assistant you will see a new option called: **InfluxDB**

Click on it.

If you get the error: **502: Bad Gateway** you just have to be a bit more patient, it is still starting up.

When it has started go to: **InfluxDB Admin** (the crown icon)

You start in the tab: **Databases**, click in the right top corner on: **Create database**

give the database a name: homeassistant and click the check mark to save

Next go to tab: Users and create new user called: homeassistant and password: homeassistant and click the check mark to save

Now click on the **permissions** drop down at the new user you just created and select: **ALL** and: **Apply**

You now created a database called homeassistant, and the user homeassistant with the password homeassistant can access it and manage it.

### Grafana






