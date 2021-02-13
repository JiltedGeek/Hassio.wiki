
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

Next go to tab: **Users** and create new user called: **homeassistant** and password: **homeassistant** and click the check mark to **save**

Now click on the **permissions** drop down at the new user you just created and select: **ALL** and: **Apply**

You now created a database called homeassistant, and the user homeassistant with the password homeassistant can access it and manage it.

Now Home Assistant needs to be able to use InfluxDB to input all data from your sensors and other devices.

In the menu on the left go to: **Visual Studio Code** and add this in the **configuration.yaml** file

    influxdb:
      host: a0d7b954-influxdb
      port: 8086
      database: homeassistant
      username: homeassistant
      password: homeassistant
      max_retries: 3
      default_measurement: state

Now go to: **Configuration** -> **Server Control**

Check the configuration file by clicking on the **CONFIGURATION FILE** button

if that is Green/Okay, **restart** Home Assistant

### Grafana

Via **Supervisor** -> **Add-on store**: Install the plugin: **Grafana**

After installing it, stay on the **Info** tab and enable: **Show in sidebar**

And click **Start** (still on the Info tab).

Now in the left menu of Home Assistant you will see a new option called: **Grafana**

Click on it.

If you get the error: **502: Bad Gateway** you just have to be a bit more patient, it is still starting up.

Now in Grafana go to the cog wheel/**Configuration** -> **Data Sources** and click **Add Data Source**

Choose InfluxDB

And configure it with these details:

Name: **homeassistant**

URL: **http://a0d7b954-influxdb:8086**

Scroll down and where it says Database, User and Password fill in this:

**Database:** homeassistant
**User:** homeassistant
**Password:** homeassistant

Click **Save & Test** and if all went well, you will get Green text saying: **Data source is working**




