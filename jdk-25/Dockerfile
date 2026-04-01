FROM gradle:9.3.1-jdk25-noble

# Google Chrome
ARG CHROME_VERSION=147.0.7727.24

RUN apt-get update -qqy \
    && apt-get -qqy install --no-install-recommends wget unzip \
    && wget --timeout=60 --tries=2 -q -O /tmp/chrome.deb \
        https://dl.google.com/linux/chrome/deb/pool/main/g/google-chrome-beta/google-chrome-beta_${CHROME_VERSION}-1_amd64.deb \
    && apt-get -qqy install --no-install-recommends /tmp/chrome.deb \
    && rm /tmp/chrome.deb \
    && rm -rf /var/lib/apt/lists/* /var/cache/apt/* \
    && sed -i 's/"$HERE\/chrome-beta"/"$HERE\/chrome-beta" --no-sandbox/g' /opt/google/chrome-beta/google-chrome-beta

# ChromeDriver
RUN wget --timeout=60 --tries=2 -q -O /tmp/chromedriver.zip \
        https://storage.googleapis.com/chrome-for-testing-public/${CHROME_VERSION}/linux64/chromedriver-linux64.zip \
    && unzip /tmp/chromedriver.zip -d /opt \
    && rm /tmp/chromedriver.zip \
    && ln -s /opt/chromedriver-linux64/chromedriver /usr/bin/chromedriver

# Tesseract OCR
RUN apt-get update -qqy \
    && apt-get -qqy install --no-install-recommends \
        tesseract-ocr \
        tesseract-ocr-eng \
        libtesseract-dev \
    && rm -rf /var/lib/apt/lists/* /var/cache/apt/*

ENV TESSDATA_PREFIX=/usr/share/tesseract-ocr/5/tessdata
