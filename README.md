# Start

## 1. *Github*
### Push local Bot to GitHub and clone from Linux
~~~
git clone "link"
~~~

## 2. *Prepare the Environment*

~~~
sudo add-apt-repository ppa:deadsnakes/ppa
~~~
~~~
sudo apt update
~~~
~~~
sudo apt install git python3.12 python3.12-venv python3.12-dev build-essential
~~~

~~~
python3.11 -m venv venv
source venv/bin/activate
~~~

## 3. *Install Requirements*

~~~
pip install -r requirements.txt
~~~

# Main Part
## 4. *Start the bot using <u>SYSTEMD</u>*

**a. Create the service file: Create a new service file for your bot.**
~~~
sudo nano /etc/systemd/system/any_name.service
~~~
Paste following code to that service file:
~~~
[Unit]
Description=My Telegram Bot
After=network.target

[Service]
User=user
WorkingDirectory=/home/user/path/to/bot/project
ExecStart=/home/user/path/to/bot/project/venv/bin/python3.12 /home/user/path/to/script/tiue.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
~~~
**b. Run and Monitor the Bot.**

**Reload and enable the service:** Tell systemd to recognize the new service and to start it automatically on system boot.

~~~
sudo systemctl daemon-reload
~~~
~~~
sudo systemctl enable any_name.service
~~~

**Start the bot:** Manually start the service.

~~~
sudo systemctl start any_name.service
~~~

**Check the status:** Verify that the bot is running without errors. The status should be active (running).

~~~
sudo systemctl status any_name.service
~~~

**Monitor logs:** Use journalctl to view the bot's logs in real-time for debugging.
~~~
sudo journalctl -u any_name.service -f
~~~

