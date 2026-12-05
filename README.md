# Fallen hero

A very simple repository containing themed web pages that can be shown in response to HTTP error codes.
This is meant as a replacement to the default response pages shown when your reverse proxy fails to load a URL.

The most common HTTP error codes have their own assigned HTML files and can be located at `src/{error_code}.html`.
As a fallback, the generic `index.html` file is used.

## Running

As this project is very basic, opening the HTML files directly in your web browser of choice
should be enough.

In the event you wish to use a file server, a `docker-compose.yml` file has been added for your convenience.
With docker installed, simply run `docker compose up` from the project root.

## Deployment

This can be deployed using any available file server, though a `Caddyfile` has been provided.
If you wish to deploy this declaratively, you can pull this repository as an artifact and mount it into a standard web server image.
