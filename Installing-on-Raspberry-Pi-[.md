## Note
Raspberry Pi SBC comes with a variety of instruction sets - some of which are **`armv6`** (Raspberry Pi and Raspberry Pi Zero W), **`armhf`** (Raspberry Pi 2, Raspberry Pi 3B etc.) and **`aarch64`** (Raspberry Pi 3B, Raspberry Pi 4B etc.). Packaging them for each and every architecture can be a pain and you can help me with that. I would be packaging them for the given instruction sets but it would be some time before that happens.

Till then, Raspberry Pi users can make use of the script provided here.

## Consider installation using Docker Compose
Should you have devices with system architectures like `386`, `armv6`, `armhf`, `ppc64le`, `s390x`.

## Support
The following devices were tested for support.
1. Raspberry Pi Zero W
    1. **`[armv6]`** Arch Linux ARM
    2. **`[armv6]`** Raspberry Pi OS
    3. **`[armv6]`** Raspberry Pi OS Lite
    4. **`[armv6]`** DietPi
2. Raspberry Pi 3B and 3B+
    1.  **`[armhf]`** Arch Linux ARM
    2.  **`[armhf]`** Raspberry Pi OS
    3.  **`[armhf]`** Raspberry Pi OS Lite
    4.  **`[armhf]`** DietPi
    5.  **`[armhf]`** Ubuntu 18.04 LTS
    6.  **`[armhf]`** Ubuntu 20.04 LTS
    7.  **`[aarch64]`** Arch Linux ARM
    8.  **`[aarch64]`** Raspberry Pi OS Beta
    9.  **`[aarch64]`** Ubuntu 18.04 LTS
    10. **`[aarch64]`** Ubuntu 20.04 LTS
3. Raspberry Pi 4B
    1.  **`[armhf]`** Arch Linux ARM
    2.  **`[armhf]`** Raspberry Pi OS
    3.  **`[armhf]`** Raspberry Pi OS Lite
    4.  **`[armhf]`** DietPi
    5.  **`[armhf]`** Ubuntu 18.04 LTS
    6.  **`[armhf]`** Ubuntu 20.04 LTS
    7.  **`[aarch64]`** Arch Linux ARM
    8.  **`[aarch64]`** Raspberry Pi OS Beta
    9.  **`[aarch64]`** Ubuntu 18.04 LTS
    10. **`[aarch64]`** Ubuntu 20.04 LTS
    11. **`[aarch64]`** Manjaro ARM

I could not test on other single-board computers from Raspberry Pi Foundation and from other providers because I do not own them. Many distributions in the likes of Fedora ARM, were left untested but as long as you can get `go` on your installation - SuperVisor Frontend Service is most likely going to work.

## Executing as an application
You may run SuperVisor Driver Service as an application on Raspberry Pi with either of the following two ways.

### Using the release
**NOTE** - The releases dedicated for Raspberry Pi currently are compliant to only the `aarch64` architecture. This ensures support on Raspberry Pi 3B, Raspberry Pi 3B+ and Raspberry Pi 4B but not on single board computers having SoCs of other architectures.

### Using the release
1. Download the latest binary from the [**releases**](https://github.com/t0xic0der/supervisor-driver-service/releases) page.
2. Navigate into the said location and make the binary **executable** by running.
    ```
    sudo chmod +x svdriver.aarch64
    ```
3. **Learn** about the usage of the driver service.
    ```shell script
    $ ./svdriver.aarch64 --help
    Usage: svdriver.aarch64 [OPTIONS]
    
    Options:
      -p, --portdata TEXT  Set the port value [0-65536].
      -6, --ipprotv6       Start the server on an IPv6 address.
      -4, --ipprotv4       Start the server on an IPv4 address.
      --version            Show the version and exit.
      --help               Show this message and exit.
    ```
4. **Show** the version information and exit.
    ```shell script
    $ ./svdriver.aarch64 --version
    SuperVisor Driver Service, version 1.0.1
    ```
5. **Start** the binary by picking a port value and IP version of your choice. This starts monitoring the system performance and serves the information at port 6969 and makes it accessible via IPv4 and IPv6 addresses.
    ```
    $ ./svdriver.aarch64 -p 6969 -6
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