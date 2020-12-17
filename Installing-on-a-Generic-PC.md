## Note
The x86_64 instruction set is considered when talking about Generic PC. Both the script and executable binary are supported in all kinds of GNU/Linux distributions, though running SuperVisor Driver Service as a system service is supported only on GNU/Linux distributions having systemd as their init process.

## Consider installation using Docker Compose
Should you have devices with system architectures like `386`, `armv6`, `armhf`, `ppc64le`, `s390x`.

## Executing as an application
You may run SuperVisor Driver Service as an application on a Generic PC with either of the following two ways.

### Using the release
1. Download the latest binary from the [**releases**](https://github.com/t0xic0der/supervisor-driver-service/releases) page.
2. Navigate into the said location and make the binary **executable** by running.
    ```
    sudo chmod +x svdriver.x86_64
    ```
3. **Learn** about the usage of the driver service.
    ```shell script
    $ ./svdriver.x86_64 --help
    Usage: svdriver.x86_64 [OPTIONS]
    
    Options:
      -p, --portdata TEXT  Set the port value [0-65536].
      -6, --ipprotv6       Start the server on an IPv6 address.
      -4, --ipprotv4       Start the server on an IPv4 address.
      --version            Show the version and exit.
      --help               Show this message and exit.
    ```
4. **Show** the version information and exit.
    ```shell script
    $ ./svdriver.x86_64 --version
    SuperVisor Driver Service, version 1.0.1
    ```
5. **Start** the binary by picking a port value and IP version of your choice. This starts monitoring the system performance and serves the information at port 6969 and makes it accessible via IPv4 and IPv6 addresses.
    ```
    $ ./svdriver.x86_64 -p 6969 -6
     * SuperVisor Driver Service v1.0.1
     * IP version       : 6
     * Passcode         : 332F863BF8FB5B71
     * Reference URI    : http://:::6969/
     * Monitor service  : Psutil v5.7.3
     * Endpoint service : Falcon v2.0.0
     * HTTP server      : Werkzeug v1.0.1
     * Running on http://[::]:6969/ (Press CTRL+C to quit)
    ```
6. Note down the passcode and the IP address of your device as this is what you would need to connect the endpoint to the SuperVisor Frontend Service.  
7. Make sure that the the SuperVisor Frontend Service is already running by following the instructions provided here at the [project's wiki](https://github.com/t0xic0der/supervisor-frontend-service/wiki/).  
8. Open up a browser in a device reachable to your frontend server and visit the following to get started.
    ```
    http://<IP-ADDRESS-OF-FRONTEND-SERVICE>:<PORT-ADDRESS-OF-FRONTEND-SERVICE>/
    ```
9. A modal would appear like the following. Enter the IP address and the passcode correctly to connect to the web interface to the endpoint.
    ![](https://github.com/t0xic0der/supervisor-driver-service/blob/master/pictures/loginmod.png)
10. Once connected, you can monitor the system performance of the device where the endpoint was started and manage the processes running on their device.
11. Note that multiple frontend services can connect to a single driver endpoint service and multiple driver endpoint services can connect to a single frontend service as long as the URI and the passcode provided are correct.
12. When done tinkering, **stop** the SuperVisor Driver Service by pressing **`[Ctrl+C]`**.

### Using the script
1. Install `python3` and `pip` with your GNU/Linux distribution-specific package managers.
2. Install and upgrade virtualenv if not already done by executing the following command.
    ```
    pip3 install virtualenv --user
    ```
3. Clone the repository on your local drive and navigate into the said location.
4. Create a virtual environment by executing the following command.
    ```
    virtualenv venv
    ```
5. Activate the virtual environment by executing the following command.
    ```
    source venv/bin/activate
    ```
6. Install all dependencies for the project by executing `pip3 install -r requirements.txt`.
7. **Learn** about the usage of the driver service.
    ```shell script
    (venv) $ python3 falc.py --help
    Usage: falc.py [OPTIONS]
    
    Options:
      -p, --portdata TEXT  Set the port value [0-65536].
      -6, --ipprotv6       Start the server on an IPv6 address.
      -4, --ipprotv4       Start the server on an IPv4 address.
      --version            Show the version and exit.
      --help               Show this message and exit.
    ```
8. **Show** the version information and exit.
    ```shell script
    (venv) $ python3 falc.py --version
    SuperVisor Driver Service, version 1.0.1
    ```
9. **Start** the binary by picking a port value and IP version of your choice. This starts monitoring the system performance and serves the information at port 6969 and makes it accessible via IPv4 and IPv6 addresses.
    ```
    (venv) $ python3 falc.py -p 6969 -6
     * SuperVisor Driver Service v1.0.1
     * IP version       : 6
     * Passcode         : 332F863BF8FB5B71
     * Reference URI    : http://:::6969/
     * Monitor service  : Psutil v5.7.3
     * Endpoint service : Falcon v2.0.0
     * HTTP server      : Werkzeug v1.0.1
     * Running on http://[::]:6969/ (Press CTRL+C to quit)
    ```
10. Note down the passcode and the IP address of your device as this is what you would need to connect the endpoint to the SuperVisor Frontend Service.
11. Make sure that the the SuperVisor Frontend Service is already running by following the instructions provided here at the [project's wiki](https://github.com/t0xic0der/supervisor-frontend-service/wiki/).
12. Open up a browser in a device reachable to your frontend server and visit the following to get started.
    ```
    http://<IP-ADDRESS-OF-FRONTEND-SERVICE>:<PORT-ADDRESS-OF-FRONTEND-SERVICE>/
    ```
13. A modal would appear like the following. Enter the IP address and the passcode correctly to connect to the web interface to the endpoint.
    ![](https://github.com/t0xic0der/supervisor-driver-service/blob/master/pictures/loginmod.png)
14. Once connected, you can monitor the system performance of the device where the endpoint was started and manage the processes running on their device.
15. Note that multiple frontend services can connect to a single driver endpoint service and multiple driver endpoint services can connect to a single frontend service as long as the URI and the passcode provided are correct.
16. When done tinkering, **stop** the SuperVisor Driver Service by pressing **`[Ctrl+C]`**.

## Executing as a service
With minor customizations to the instructions provided [here](https://linuxconfig.org/how-to-automatically-execute-shell-script-at-startup-boot-on-systemd-linux), the frontend service can be installed as a system service.