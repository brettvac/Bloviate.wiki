The most similar version to this configuration is using [App Engine Bundled Services which is basically the Java 8 architecture for Java 17](https://github.com/GoogleCloudPlatform/java-docs-samples/tree/main/appengine-java17-bundled-services).
```
/Bloviate/
├── /src/
│   ├── /main/
│   │   ├── /java/
│   │   │   └── /io/github/brettvac/bloviate/
│   │   │       └── BloviateServlet.java      # Main servlet
│   │   │       └── BloviateService.java      # Handles the business             
│   │   │       └── CallbackHandlerServlet.java # Handles the one-time auth 
│   │   │       └── PostToBloggerServlet.java   # Called by Cron job to post to blogger
│   │   ├── /webapp/
│   │   │   ├── /WEB-INF/
│   │   │   │   └── appengine-web.xml         # Config for App Engine bundled (contains API Keys)
│   │   │   │   └── cron.xml                  # Fires the PostToBlogger servlet
│   │   │   │   └── web.xml                   # Web servlet config 
│   │   │   │   └── /lib/                     # External JAR dependencies (can be deleted)
│   │   │   ├── /StaticFiles/                 # Static assets served by the app
│   │   │   │   └── SENTENCES                 # Sentences posted to Blogger
│   │   │   ├── index.html                    # Home page for the app
│   │   │   ├── favicon.ico                   # Favicon for the app
│   ├──
│   └── pom.xml                               # Maven
