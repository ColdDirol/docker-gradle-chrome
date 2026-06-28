# [colddirol/gradle-tesseract](https://github.com/ColdDirol/docker-gradle-chrome)

Docker image for Java automated UI tests and document processing.

**Gradle + JDK + Google Chrome Beta + ChromeDriver + Tesseract OCR**

[![Docker Pulls](https://img.shields.io/docker/pulls/colddirol/gradle-chrome)](https://hub.docker.com/r/colddirol/gradle-chrome)
[![Docker Image Size](https://img.shields.io/docker/image-size/colddirol/gradle-chrome/jdk-25)](https://hub.docker.com/r/colddirol/gradle-chrome/tags)

---

## Tags

| Tag | JDK | Gradle | Chrome | ChromeDriver |
|---|---|---|---|---|
| `jdk-25` | 25 (Noble) | 9.3.1 | Beta 147.0.7727.24 | 147.0.7727.24 |

---

## What's inside

- **[Gradle](https://gradle.org/)** — build tool for compiling, testing, and packaging Java projects
- **[Google Chrome Beta](https://www.google.com/chrome/beta/)** — browser for Selenium UI test execution
- **[ChromeDriver](https://developer.chrome.com/docs/chromedriver)** — WebDriver binary matching the Chrome version, available at `/usr/bin/chromedriver`
- **[Tesseract OCR 5.x](https://github.com/tesseract-ocr/tesseract)** — OCR engine for text extraction from images and PDFs
  - Language pack: **English** (`eng`)
  - `TESSDATA_PREFIX` is pre-set to `/usr/share/tesseract-ocr/5/tessdata`

---

## Usage

### Run tests

```bash
docker run --rm -v $(pwd):/app -w /app colddirol/gradle-chrome:jdk-25 gradle test
```

### Multi-stage build (Spring Boot)

Build and run your application using the same image — no separate JRE image needed:

```dockerfile
FROM colddirol/gradle-chrome:jdk-25 AS builder
WORKDIR /app
COPY . .
RUN gradle bootJar -x test --no-daemon

FROM colddirol/gradle-chrome:jdk-25
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java -Xms512m -Xmx1024m -jar app.jar"]
```

### Interactive shell

```bash
docker run --rm -it colddirol/gradle-chrome:jdk-25 bash
```

---

## Selenium (ChromeDriver)

Chrome is pre-patched with `--no-sandbox`, but it's still recommended to pass all required flags explicitly in your `ChromeOptions`:

```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
options.addArguments("--no-sandbox");
options.addArguments("--disable-dev-shm-usage");
options.addArguments("--disable-gpu");

WebDriver driver = new ChromeDriver(options);
```

---

## Tesseract OCR (Tess4J + Spring Boot)

### application.yml

```yaml
ocr:
  tesseract:
    data-path: ${TESSDATA_PREFIX:/usr/share/tesseract-ocr/5/tessdata}
    language: eng
    dpi: 200
```

### Spring Bean

```java
@Configuration
@ConfigurationProperties(prefix = "ocr")
@Data
public class OcrConfig {

    private TesseractConfig tesseract = new TesseractConfig();

    @Data
    public static class TesseractConfig {
        private String dataPath;
        private String language = "eng";
        private int dpi = 200;
    }

    @Configuration
    @RequiredArgsConstructor
    static class TesseractBeanConfig {
        private final OcrConfig ocrConfig;

        @Bean
        public ITesseract tesseract() {
            TesseractConfig cfg = ocrConfig.getTesseract();
            ITesseract tesseract = new Tesseract();
            tesseract.setDatapath(cfg.getDataPath());
            tesseract.setLanguage(cfg.getLanguage());
            tesseract.setPageSegMode(1);
            tesseract.setOcrEngineMode(1);
            return tesseract;
        }
    }
}
```

---

## Dockerfile

```dockerfile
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
    && sed -i 's/"$HERE\/chrome-beta"/"$HERE\/chrome-beta" --no-sandbox/g' \
        /opt/google/chrome-beta/google-chrome-beta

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
```

---

## Links

- **Docker Hub:** [colddirol/gradle-chrome](https://hub.docker.com/r/colddirol/gradle-chrome)
- **Base image:** [gradle:9.3.1-jdk25-noble](https://hub.docker.com/_/gradle)

---

## License

[Apache License 2.0](LICENSE)
