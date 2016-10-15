Setting up IoTSuite is four steps process

1. Download Eclipse:  
2. Install ANTLR into Eclipse
3. Download IoTSuite
4. Setup Template folder
5. Configure Eclipse for IoTSuite


### Download Eclipse
We recommend Eclipse **Helios -- Eclipse IDE for JavaEE Developers 64-bit**. URL: http://eclipse.org/downloads/packages/release/helios/sr2   

<!-- [Eclipse Helio](http://www.eclipse.org/downloads/index-helios.php). We recommend to install Eclipse IDE for Java EE Developers. --> 
<!-- Download Eclipse **Helios**. We recommend to install **Eclipse IDE for Java EE Developers**  
URL: http://eclipse.org/downloads/packages/release/helios/sr2 . We have been using 64-bit Eclipse version. -->


### Install ANTLR into Eclipse

IoTSuite uses ANTLR for parsing high-level specification and generating programming framework.  Please install  ANTLR plug-in for eclipse. You can find installation guide [here](http://vimeo.com/8001326).

<!-- ### Install git plugin for eclipse 
 (Quick tutorial: http://www.vogella.com/tutorials/EclipseGit/article.html) -->

### Download IoTSuite

IoTSuite is an Eclipse java project. So, first download IoTSuite project [here](https://github.com/pankeshlinux/IoTSuite). (Press the Download Zip button/Clone the github reposity) and import it into Eclipse.

<!--
![](https://raw.githubusercontent.com/pankeshlinux/IoTSuite/master/ToolSuite/documentation-images/download-IoTSuiteV-visio.png)
--> 

### Setup Template folder 

IoTSuite uses a folder, where it generates programming framework. So, we have to setup Template folder.  The template folder is available with IoTSuite as ```IoTSuite-Template.rar``` file. (We recommend to extract the rar file in ```C:\IoTSuite-Template\```).


<!-- 
In order to generate a required framework, IoTSuite needs Template.
IoTSuite uses a folder, where it generates programming framework. So, you have to setup Template folder. You can download the template folder [here](https://github.com/pankeshlinux/IoTSuite-Template). And put this folder to a specific path (E.g., D:\Template).
-->

### Configuring eclipse for IoTSuite

To run IoTSuite, Eclipse has to be configured. For that go to "Run" Menu > "Run Configuration" > "Java Application" > Right click on "New" > Set Name "IoTSuite" > Set "Project" and "Main Class" as shown in the following screenshot.

![](https://github.com/pankeshlinux/imagesforwiki/blob/master/ConfigureEclipseForIoTSuite.png)

## The next step, 
Refer a step-by-step guide to run IoTSuite - [Commandline interface: Application Development using IoTSuite](https://github.com/pankeshlinux/IoTSuite/wiki/Command-Line-Interface:-Application-Development-Using-IoTSuite). 


 

<!--
 using [Hello World Application](https://github.com/pankeshlinux/IoTSuite/wiki/HelloWorldApplication)
-->
