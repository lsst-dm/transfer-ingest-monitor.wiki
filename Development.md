Developer Guide
======================

Some of the TIM code that does not require access to the remote databases, such as the webpage rendering and visualization code, can be developed locally using Docker. Follow the steps below to serve the monitor webpage locally, where code changes can be tested in real-time.

1. Clone the https://github.com/lsst-dm/transfer-ingest-monitor/ repo locally. We will refer to the git clone path as `$CLONE_DIR`.
1. Unzip the `src/transfer-ingest-monitor/src/test/transfer-ingest-monitor.zip` data snapshot to `/tmp/tim-snapshot`.
    ```sh
    unzip src/transfer-ingest-monitor/src/test/transfer-ingest-monitor.zip -d /tmp/tim-snapshot
    ```
1. Build a Docker image based on the current code:
    ```sh
    cd $CLONE_DIR/src/transfer-ingest-monitor
    docker build -t lsstdm/transfer-ingest-monitor:dev .
    ```
1. Run an NGINX container to serve the webpage locally at http://localhost:8888/transfer-ingest-monitor/ :
    ```sh
    docker run -d --rm --name TIM-nginx \
        -v /tmp/tim-snapshot:/usr/share/nginx/html \
        -p 8888:80 \
        nginx:1.19
    ```
1. Run an interactive container with the snapshot data and local code mounted as volumes:
    ```sh
    docker run -it --rm --name TIM \
        -v $CLONE_DIR/src/transfer-ingest-monitor/src:/home/worker/app \
        -v /tmp/tim-snapshot:/home/worker/public_html \
        lsstdm/transfer-ingest-monitor:dev \
        bash
    ```

Once you have terminal access in the running `TIM` container, you can execute scripts to test code changes. For example, 
```sh
python3 render_summary_page.py "$HOME/public_html/transfer-ingest-monitor" comcam_ccs comcam_arc
```
should rerender the webpage.

If you encounter permissions issues because the user ID of the container process does not match your local system user ID, you may need to adjust the `/tmp/tim-snapshot` directory permissions:
```sh
chmod -R a+rwX /tmp/tim-snapshot
```
