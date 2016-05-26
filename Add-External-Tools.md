## Add External Tools to build, copy, run and debug programs

1. Open the Preferences panel and click on **Tools** --> **External Tools**
![](https://dl.dropboxusercontent.com/u/481551/ev34j-mindstorm-tutorial/open-preferences.png)

2. Click on the **+** button to create an external tool
![](https://dl.dropboxusercontent.com/u/481551/ev34j-mindstorm-tutorial/create-tool.png)

3. Create a tool for building and copying the jar to the EV3

Check all the boxes and enter these values:

| Field                  | Value                     |
|:---------------------- |:--------------------------|
| Name                   | Build and copy jar to EV3 |
| Program                | make                      |
| Parameters             | build scp                 |
| Working directory      | $ProjectFileDir$          |

![](https://dl.dropboxusercontent.com/u/481551/ev34j-mindstorm-tutorial/build-and-copy.png)

4. Create a tool for running the jar on the EV3

Check all the boxes and enter these values:

| Field                  | Value              |
|:---------------------- |:-------------------|
| Name                   | Run program on EV3 |
| Program                | make               |
| Parameters             | run                |
| Working directory      | $ProjectFileDir$   |

![](https://dl.dropboxusercontent.com/u/481551/ev34j-mindstorm-tutorial/run-program.png)

5. Create a tool for debugging the jar on the EV3

Check all the boxes and enter these values:

| Field                  | Value                 |
|:---------------------- |:----------------------|
| Name                   | Debug program on EV3  |
| Program                | make                  |
| Parameters             | debug                 |
| Working directory      | $ProjectFileDir$      |

![](https://dl.dropboxusercontent.com/u/481551/ev34j-mindstorm-tutorial/debug-program.png)

After adding the External Tools, the configuration should look like this:

![](https://dl.dropboxusercontent.com/u/481551/ev34j-mindstorm-tutorial/external-tools.png)