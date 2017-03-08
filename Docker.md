The server may be started from Docker in one of two ways:

1. Build and start the image via docker compose:
    ```
        $ docker-compose up
    ```

    **NOTE:** The docker-compose.yml file in the project's root includes commented paths to .env files which define the environment variable necessary to run the server in the container. You must create these .env files according to the instructions in the **Environment Variables** section above, then, in the docker-compose.yml file, uncomment the appropriate environment you wish to enable.

2. Manually build the docker image, from the Dockerfile configuration then start a container that exposes the necessary port:
    ```
        $ docker build -t <image-tag> .

        $ docker run -p 9000:9000-it <image_tag> \
        -e NODE_ENV="<production | development | test>" \
        -e DEBUG="<true | false>" \
        -e PORT="<PORT>"
    ```