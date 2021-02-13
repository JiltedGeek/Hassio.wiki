
Click on your name in the bottom left corner of the screen in Home Assistant. Scroll down to: **Advanced Mode** and enable: **Advanced features**

Via **Supervisor** -> **Add-on store**: Install the plugin: **SSH & Web Terminal**

After installing it, go to the **Configuration** tab and add username: YOUR USERNAME password: YOUR NEW PASSWORD (make it complex enough, else the Add-on will not start).

    ssh:
      username: ssh-user
      password: p@ssw0rd!
      authorized_keys: []
      sftp: false
      compatibility_mode: false
      allow_agent_forwarding: false
      allow_remote_port_forwarding: false
      allow_tcp_forwarding: false
    zsh: true
    share_sessions: false
    packages: []
    init_commands: []

**Save** it

Scroll down a bit and enter the number **22** where it wants the 22/tcp port. Also **Save** that.

On the tab: **Info**

Make it yourself easy and enable: **Show in sidebar**

Now **Start** the Add-in

