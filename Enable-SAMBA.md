Via **Supervisor** -> **Add-on store**: Install the plugin: **Samba Share**

After installing it, go to the **Configuration** tab and add: **username:** YOUR USERNAME **password:** NEW PASSWORD and add your network IP range. For me that is **192.168.1.0/24**

    workgroup: WORKGROUP
    username: samba-user
    password: password
    interface: ''
    allow_hosts:
      - 10.0.0.0/8
      - 172.16.0.0/12
      - 192.168.1.0/24
      - 'fe80::/10'
    veto_files:
      - ._*
      - .DS_Store
      - Thumbs.db
      - icon?
      - .Trashes

    compatibility_mode: false

Click **Save**

And click **Start** on the **Info** tab