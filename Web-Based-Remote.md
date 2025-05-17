FS42 includes a web-based remote control that can be used from a desktop web-browser or from your mobile phone if you are on the same network. This user contributed tool is installed by default now, though existing users may need to run `install.sh` to pick up dependencies if they haven't ran it recently.

To start the server, run the following commands (skip the first line if you have already activated the virtual environment)

```
. env/bin/activate
uvicorn fs42.remote.server:app --host 0.0.0.0 --port 8000
```

To use the remote control's interface, make sure you are connected to the same network as the FieldStation42 and know the IP address of the host machine. For the purpose of this example, let's assume the IP address is 192.168.50.77, then you would type the following into your browser's address bar:

```
http://192.168.50.77:8000
```

You should see the screen similar to the one below. This shows you what channel number and station name is playing and the name of the currently playing video file. You can navigate channel up and down as well as direct tuning. 

<img src="https://github.com/user-attachments/assets/9916492f-5e2a-4d29-9f8c-578d3b748996" alt="Alt Text" style="width:200px; height:auto;">

![remote control web interface for fieldstation42](https://github.com/user-attachments/assets/9916492f-5e2a-4d29-9f8c-578d3b748996)
