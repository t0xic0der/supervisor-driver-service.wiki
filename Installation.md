### Using the script
- Install or upgrade `python3` and `virtualenv` with your GNU/Linux distribution-specific package manager.
- Clone the repository on your local drive and navigate into the said location.
- Create a new virtual environment in this directory by executing the following command.
  ```shell script
  $ virtualenv venv
  ```
  This would create a virtual environment with the name `venv` in this directory.
- Activate the virtual environment by executing the following command.
  ```shell script
  $ source venv/bin/activate
  ```
- With the virtual environment activated, install the dependencies by executing the following command.
  ```shell script
  (venv) $ pip3 install -r requirements.txt
  ```
- As the terminal websocket has to be accessed from a server that is disjoint from the one where the socket itself is hosted from, you would need allow CORS by adding the following lines in the file at `venv/lib64/python3.*/site-packages/terminado/websocket.py` inside the class `TermSocket`.
  ```python3
  def check_origin(self, origin):
      return True
  ```
  Please note that this can potentially make your station vulnerable unless you add only your frontend server to the list of allowed hosts.
- Now that the project dependencies are fetched and installed, **Learn** about the usage of the frontend server.
  ```shell script
  Usage: falc.py [OPTIONS]
  
  Options:
    -p, --portdata TEXT  Set the port value for synchronization [0-65536].
    -s, --sockport TEXT  Set the port value for termsocket [0-65536].
    -u, --unixsock TEXT  Set the UNIX socket for Docker.
    -6, --ipprotv6       Start the server on an IPv6 address.
    -4, --ipprotv4       Start the server on an IPv4 address.
    --version            Show the version and exit.
    --help               Show this message and exit.
  ```
- **Start** the server by setting the port value, selecting the IP version and locating the Docker UNIX socket.
  ```
  (venv) $ python3 falc.py -p 8888 -s 6969 -u unix://var/run/docker.sock -6 
   ,---.                    .    ,o               
   `---..   .,---.,---.,---.|    |.,---.,---.,---.
       ||   ||   ||---'|     \  / |`---.|   ||    
   `---'`---'|---'`---'`      `'  ``---'`---'`    
             |
   * Driver Service v1.1.0-beta
   * IP version        : 6
   * Passcode          : 96C3D9109A591FDB
   * Sync URI          : http://:::8888/
   * TermSocket URI    : http://:::6969/
   * Monitor service   : Psutil v5.8.0
   * Container service : DockerPy v4.4.1
   * WebSocket service : Terminado v0.9.2
   * Endpoint service  : Falcon v2.0.0
   * HTTP server       : Werkzeug v1.0.1
   * Running on http://[::]:8888/ (Press CTRL+C to quit)
   * TermSocket started on port 6969
  ```
  This serves the JSON-based REST API at port 8888 and TermSocket at port 6969 and makes it accessible via IPv4 and IPv6 addresses.
- Make a note of the synchronization URI, termsocket URI and passcode and use it once you are done setting up the [SuperVisor Frontend Service](https://github.com/t0xic0der/supervisor-frontend-service/wiki).
- When done tinkering, **stop** the SuperVisor Driver Service by pressing **`[Ctrl+C]`**.
- Deactivate the virtual environment by executing the following command.
  ```shell script
  (venv) $ deactivate
  ```