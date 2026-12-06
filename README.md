# TP1 - Java Web Development

Small Java web application demonstrating JSP pages, HTML forms, servlets, filters, listeners, cookies, sessions, and a basic MVC flow.

## Technologies

- Java 17+
- Jakarta Servlet 6.1 and JSP
- Apache Tomcat 11
- HTML and JSP

## Project structure

- `*.html`, `*.jsp`: application pages and forms
- `WEB-INF/web.xml`: servlet, filter, listener, and welcome-page configuration
- `WEB-INF/classes/`: Java source files and compiled classes

## Build and run

1. Install Java 17 or newer and Apache Tomcat 11. Set `JAVA_HOME` and `CATALINA_HOME`.
2. From the project directory, compile the Java sources with Tomcat's Servlet API:

   ```powershell
   $sources = Get-ChildItem .\WEB-INF\classes -Filter *.java -Recurse | ForEach-Object FullName
   & "$env:JAVA_HOME\bin\javac.exe" --release 17 -cp "$env:CATALINA_HOME\lib\servlet-api.jar" -d .\WEB-INF\classes $sources
   ```

3. Copy the project contents into `$env:CATALINA_HOME\webapps\TP1`.
4. Start Tomcat with `$env:CATALINA_HOME\bin\startup.bat`.
5. Open `http://localhost:8080/TP1/` in a browser.
