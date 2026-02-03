FROM appium/appium:latest
WORKDIR /mobile-tests
COPY . .
COPY entrypoint.bat /entrypoint.bat
ENTRYPOINT ["cmd", "/c", "entrypoint.bat"]
