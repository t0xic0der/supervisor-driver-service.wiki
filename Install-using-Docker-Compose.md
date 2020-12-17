Docker Compose can help installing the project easily on devices with obscure system architectures so this method is highly recommended.

1. Firstly, clone the repository to your local storage and navigate into the said location.
2. The default **`Dockerfile`** looks like this.
    ```
    FROM python:3.8-alpine
    COPY . .
    RUN apk add --no-cache gcc musl-dev linux-headers
    RUN pip3 install -r requirements.txt
    EXPOSE 6969
    CMD ["python3", "falc.py", "-p", "6969", "-6"]
    ```
3. The default **`docker-compose.yml`** looks like this.
    ```
    services:
      svdriver:
        build: .
        ports:
          - "6969:6969"
    ```
4. Go ahead and change the port number and IP version to your liking. Read through the other pages of the Wiki to take an informed decision regarding the same.
5. When done with tweaking these files, start the service by executing the following command.
    ```
    $ docker-compose up --build
    ```
