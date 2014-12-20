### Setup development environment

Eclipse is used as an IDE here to explain the process.

1.  Clone repository first using:

    `git clone https://github.com/prairie/Eemory.git`

    Besides, [EGit](https://www.eclipse.org/egit) is a good choice to clone Git repository through UI.

2.  Unpack Eclipse IDE files into projects:

    Unpack **{Eemory\_Home}\com.prairie.eemory\res\eclipse-setup-files.zip** into **{Eemory\_Home}**

    *Eemory_Home* is referencing the root directory of Eemory repository. Then update where needed, e.g., jar name because of thrid party lib upgradation.

    Alternatively, you can generate them by third party Eclipse plug-in as you like.

3.  Import projects into Eclipse workspace:

    Click **File** -> **Import...** -> **Existing Projects into Workspace** -> **Browse** to select cloned projects -> **Finish**

That is it.

### Build instructions

Maven(assume it is installed) is used as an automating build tool here. Project **com.prairie.eemory.build** is parent for building. If you have not Maven installed, please go to [Apache Maven Project](http://maven.apache.org) to download and install the latest release first.

1.  Change directory to building project **com.prairie.eemory.build**:

    `cd {Eemory_Home}\com.prairie.eemory.build`

2.  Launch Maven build:

    `mvn clean package`

    And an Eclipse update site(named **com.prairie.eemory.updatesite-x.x.x-SNAPSHOT.zip**) will be generated under target folder of update site project **com.prairie.eemory.updatesite**.

Alternatively, you can launch Maven build from within Eclipse by [M2Eclipse](https://www.eclipse.org/m2e) plug-in. You need to first install M2Eclipse plug-in, then right click on Maven POM **pom.xml** file under project **com.prairie.eemory.updatesite** to run as Maven build.