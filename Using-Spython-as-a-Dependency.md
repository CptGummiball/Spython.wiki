- Add the following Maven dependency to your project's pom.xml:
````
<dependency>
    <groupId>org.cptgum</groupId>
    <artifactId>Spython</artifactId>
    <version>1.0</version> <!-- Replace with the actual version -->
    <scope>provided</scope>
</dependency>
````

- Methods Available in the Spython API:
````
  PythonExecutor.executeScript(String scriptPath, Object... args)

  Description: Executes a Python script.

  Parameters: scriptPath: Path to the Python script file.

  args: Additional arguments passed to the Python script.
````

- Example Usage:
````
import org.cptgum.spython.PythonExecutor;

// ...

String scriptPath = "example_script.py";
PythonExecutor.executeScript(scriptPath, arg1, arg2, arg3);
````

NOTES:
- Ensure Spython is added as a Maven dependency and/or present in the plugins folder for your Spigot server.
- If additional libraries are needed to run a script, make sure your plugin copies them to the `./plugins/spython/libs folder`
