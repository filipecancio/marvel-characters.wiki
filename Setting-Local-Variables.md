The application has some variables that cannot appear in a public project. For security reasons, the app is uploaded with these variables blanked. Therefore, it is necessary to configure local variables before running the project or the app will not work. There is a file called `local.properties` in the project root folder. Enter the following information into it:

```bash
MARVEL_BASE_URL="https://gateway.marvel.com/v1/public/"
MARVEL_API_KEY=""
MARVEL_HASH=""
```

to get these infomations get start to create your own API Key on [Marvel API Documentation](https://developer.marvel.com/)