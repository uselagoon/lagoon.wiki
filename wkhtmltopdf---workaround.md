### THIS IS EXPERIMENTAL - Use following snippet at caution

Add this to the cli and php dockerfiles (works for alpine 3.7)

If you have other alpine versions see https://github.com/Surnet/docker-wkhtmltopdf/tree/master/archive/alpine-wkhtmltopdf

```
# Install wkhtmltopdf v3.7-0.12.5 dependencies - https://github.com/Surnet/docker-wkhtmltopdf/blob/master/archive/alpine-wkhtmltopdf/Dockerfile_3.7-0.12.5-full-font
RUN apk add --no-cache \
    libstdc++ \
    libx11 \
    libxrender \
    libxext \
    libssl1.0 \
    ca-certificates \
    fontconfig \
    freetype \
    ttf-dejavu \
    ttf-droid \
    ttf-freefont \
    ttf-liberation \
    ttf-ubuntu-font-family \
    && apk add --no-cache --virtual .build-deps \
    msttcorefonts-installer \
    \
    # Install microsoft fonts
    && update-ms-fonts \
    && fc-cache -f \
    \
    # Clean up when done
    && rm -rf /tmp/* \
    && apk del .build-deps

COPY --from=surnet/alpine-wkhtmltopdf:3.7-0.12.5-full-font /bin/wkhtmltopdf /bin/wkhtmltopdf

```