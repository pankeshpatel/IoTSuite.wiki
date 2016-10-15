The application development using IoTSuite involves an [application development process](https://github.com/pankeshlinux/IoTSuite/wiki/IoTApplication_Development_Process) to follow. It involves writing high-level specifications (i.e., domain specification, architecture specification, user interaction specification, deployment specification), compilation of these specifications that results into programming frameworks (i.e., domain framework, architecture framework, User interface framework), and writing code on top of these frameworks at different stages of the application development process.

IoTSuite is depended on some external library. So, Before downloading ToolSuite, users have to set-up.
See [set up guide] (https://github.com/pankeshlinux/IoTSuite/wiki/Set-up:-Command-line-version-of--IoTSuite-in-Eclipse)

Application development using IoTSuite involves the following steps:

## 1. **Specifying domain specification.** 

This stage involves the following steps:

1. Create ``vocab.mydsl`` file. 

2. Write domain specification in ``vocab.mydsl`` file. (Examples are available ``IoTSuite\Examples``)

<!--
[For detail - how can developer write  vocabulary specification, please refer this [link]   (https://github.com/pankeshlinux/IoTSuite/wiki/Compiling_Vocabulary_Specification).]
-->

3. Copy the ``vocab.mydsl`` file into ``Spec`` folder. You can find this folder in the directory where you put ``IoTSuite`` project. For instance, If you copy IoTSuite project in ``D:/IoTSuite``, you have to copy ``vocab.mydsl`` file into the ``D:/IoTSuite/Spec/`` path.

## 2. **Compiling domain specification.** 

<!--
[For understanding theory behind compiling vocabulary specification stage, please refer this [link](https://github.com/pankeshlinux/IoTSuite/wiki/Compiling_Vocabulary_Specification)]
-->

This stage involves the invoking IoTSuite from the command-line interface. The command involves two arguments: (1) Activity name (in our case - ``compile-vocab-spec``)  (2) a path where you want to generates output. (for instance, ``C:\IoTSuite-Template\``)

In Eclipse, you can invoke IoTSuite in the following way:
<!--
 1. Please check the [Setup Guide](https://github.com/pankeshlinux/IoTSuite/wiki/SetUp_Guide) before go to the step 2. 
-->
 1. Go to ``Run`` Menu > ``Run Configuration`` option > Press ``Argument`` Tab 
 2. Write the following two line command in the ``Argument`` tab, as shown in the following image.
   
![Compiling Vocabulary Specification](https://github.com/pankeshlinux/IoTSuite/blob/master/documentation-images/compiling-vocabulary-specification.png)
   
## 3. **Specifying application architecture.** 

This stage involves the following steps:

1. Create ``arch.mydsl`` file.

2. Write architecture specification in the ``arch.mydsl`` file. (Examples are available ``IoTSuite\Examples``)

<!--
   [For detail - how can developer write architecture specification, please refer this [link] (https://github.com/pankeshlinux/IoTSuite/wiki/Specifying_Application_Architecture).]

-->

3. Copy the ``arch.mydsl`` file into "**Spec**" folder. You can find this folder in the directory where you put ``IoTSuite`` project. For instance, If you copy IoTSuite project in ``D:/IoTSuite``, you have to copy ``arch.mydsl`` file into the ``D:/IoTSuite/Spec/`` path.


## 4. **Compiling architecture specification.** 

<!--
[For understanding theory behind compiling architecture specification stage, please refer this [link](https://github.com/pankeshlinux/IoTSuite/wiki/Compiling_Architecture_Specification)]

-->

This stage involves the invoking IoTSuite from the command-line interface. The command involves two arguments: (1) Activity name (in our case - "**compile-arch-spec**")  (2) a path where you want to generates output. (for instance, "**D:\IoTSuite-Template\**")

In Eclipse, you can invoke IoTSuite in the following way:
<!--
 1. Please check the [Setup Guide](https://github.com/pankeshlinux/IoTSuite/wiki/SetUp_Guide) before go to the step 2.
-->

 1. Go to ``Run`` Menu > ``Run Configuration`` option > Press ``Argument`` Tab 
 2. Write the following two line command in the ``Argument`` tab, as shown in the following image.

![Compiling architecture specification](https://github.com/pankeshlinux/IoTSuite/blob/master/documentation-images/compiling-architecture-specification.png)


## 5. **Implementing application logic.** 
<!--

[For detail - how can developer write application logic, please refer this [link] (https://github.com/pankeshlinux/IoTSuite/wiki/Implementing_Application_Logic).]

-->

The compilation of the architecture specification generates an **"architecture framework"** in the ``ApplicationLogic`` folder, which can be found in the ``IoTSuite-Template`` folder. To implement the application logic, a developer has to follow the following steps:

1. Import ``ApplicationLogic`` folder into Eclipse IDE ( File > Import > Existing Projects into Workspace > Select root directory > Press Browse button >  Provide path of ``ApplicationLogic`` folder (in our case, it can be found in C:\IoTSuite-Template\ApplicationLogic) > Finish ).

2. Open ``Logic`` package of the ``ApplicationLogic`` folder.

3. Write application logic in each generated files 

The following image shows the imported ``ApplicationLogic`` folder into EclipseIDE and a place, where application developer writes application logic.

![](https://github.com/pankeshlinux/IoTSuite/blob/master/documentation-images/WritingApplicationLogic-visio.png)

## 6. **Specifying User Interaction Specification** 

1. Create ``userinteraction.mydsl`` file.

2. Write architecture specification in the ``userinteraction.mydsl`` file. (Examples are available ``IoTSuite\Examples``)

3. Copy the ``userinteraction.mydsl`` file into "**Spec**" folder. You can find this folder in the directory where you put ``IoTSuite`` project. For instance, If you copy IoTSuite project in ``D:/IoTSuite``, you have to copy ``userinteraction.mydsl`` file into the ``D:/IoTSuite/Spec/`` path. 



## 7. **Compiling user interaction specification.** 

This stage involves the invoking IoTSuite from the command-line interface. The command involves two arguments: (1) Activity name (in our case - ``compile-interaction-spec``)  (2) a path where you want to generates output. (for instance, ``D:\Template\``) 

In Eclipse, you can invoke IoTSuite in the following way:

 1. Go to ``Run`` Menu > ``Run Configuration`` option > Press ``Argument`` Tab 
 2. Write the following two line command in the ``Argument`` tab, as shown in the above image domain and architecture specification. 


## 8. **Specifying target deployment.** 

1. Create ``deploy.mydsl`` file.

2. Write deployment specification in the ``deploy.mydsl`` file. (Examples are available ``IoTSuite\Examples``)

3. Copy the ``deploy.mydsl`` file into "**Spec**" folder. You can find this folder in the directory where you put ``IoTSuite`` project. For instance, If you copy IoTSuite project in ``D:/IoTSuite``, you have to copy ``userinteraction.mydsl`` file into the ``D:/IoTSuite/Spec/`` path.  

## 9. **Compiling target deployment** 

This stage involves the invoking IoTSuite from the command-line interface. The command involves two arguments: (1) Activity name (in our case - ``compile-deploy-spec``)  (2) a path where you want to generates output. (for instance, ``D:\IoTSuite-Template\``) 

In Eclipse, you can invoke IoTSuite in the following way:

 1. Go to ``Run`` Menu > ``Run Configuration`` option > Press ``Argument`` Tab 
 2. Write the following two line command in the ``Argument`` tab, as shown in the above image domain and architecture specification. 

## 10. **Writing User Interface Code** 

The compilation of the target deployment generates projects in to ``CodeForDeployment`` folder, which can be found in the ``D:\IoTSuite-Template`` folder.  The following figure shows the content of ``CodeForDeployment`` folder, which can be deployed to devices.  In order to write user interface code, we have to locate an appropriate user interface project (E.g., ``AndroidD3``). Then, we specify we interface code on top of generated user interface framework. 

![](https://github.com/pankeshlinux/IoTSuite/blob/master/documentation-images/output-of-linker-visio.png)


## 11. Output of the Linker

The output of the IoTSuite is a set of platform-specific projects for devices, specified in the deployment specification. These projects are not binaries. They need to be compiled, which can be done by any device-specific compiler designed for the target platform. 





<!--

In the following, we present an output of the linker module 

in case of  a [deployment scenario](https://github.com/pankeshlinux/IoTSuite/wiki/Specifying_Target_Deployment) 
of [Hello World Application](https://github.com/pankeshlinux/IoTSuite/wiki/HelloWorldApplication).

-->




<!--

1. Create "**deply.txt**" file.

2. Write deployment specification in the "**deply.txt**" file. 
   For detail - how can developer write target deployment specification, please refer this [link] (https://github.com/pankeshlinux/IoTSuite/wiki/Specifying_Target_Deployment).]

3. Copy the "**deply.txt**" file into "**Spec**" folder. You can find this folder in the directory 
   where you put **IoTSuite** project. For instance, If you copy IoTSuite project in "D:/IoTSuite", 
   you have to copy "**deply.txt**" file into the "D:/IoTSuite/Spec/" path.

### 7. **Mapping.** 


[For understanding theory behind Mapping stage, please refer this [link](https://github.com/pankeshlinux/IoTSuite/wiki/Mapping)]

This stage involves the invoking IoTSuite from the command-line interface. The command involves two arguments: (1) Activity name (in our case - "**invoke-mapper**")  (2) a path where you want to generates output. (for instance, "**D:\Template\**")

In Eclipse, you can invoke IoTSuite in the following way:
 1. Please check the [Setup Guide](https://github.com/pankeshlinux/IoTSuite/wiki/SetUp_Guide) before go to the step 2.
 2. Go to "**Run**" Menu > "**Run Configuration**" > Press "**Argument**" Tab 
 3. Write the following two line command in the **Argument** tab, as shown in the following image.

![Mapping](https://raw.githubusercontent.com/pankeshlinux/IoTSuite/master/ToolSuite/documentation-images/mapper-visio.png)

### 8. **Implementing device drivers.** 

For detail - how can developer write device drivers, please refer this [link] (https://github.com/pankeshlinux/IoTSuite/wiki/Implementing_Device_Drivers).]

The compilation of the vocabulary specification generates an  **vocabulary framework** in the two folders **"JavaSEDeviceDrivers"** and **"AndroidDeviceDrivers"** folder, which can be found in the **"Template"** folder. To implements the device driver, a developer has to follow the following steps:

1. Import  both **"JavaSEDeviceDrivers"** and **"AndroidDeviceDrivers"** folders into Eclipse IDE ( File > Import > Existing Projects into Workspace > Select root directory > Press Browse button > Provide path of  JavaSEDeviceDrivers/AndroidDeviceDrivers folders (in our case, it can be found in D:\Template\) > Finish ).

2. Open **"deviceImpl"** package of the JavaSEDeviceDrivers/AndroidDeviceDrivers folder.

3. Write device drivers code  in each generated files . In JavaSEDeviceDriver folder, you find the files name start with **"JavaSE"** (e.g., JavaSETemperatureSensor, JavaSEHeater) and in AndroidDeviceDriver folder, you find the files start with **"Android"** (e.g., AndroidTemperatureSensor, AndroidHeater).

The following image shows the imported **"AndroidDeviceDriver"** folder into EclipseIDE and a place, where
device developer writes devicedriver code.

![](https://raw.githubusercontent.com/pankeshlinux/IoTSuite/master/ToolSuite/documentation-images/WritingDeviceDriver-vision.png)

### 9. **Linking.** 

[For understanding theory behind Linking stage, please refer this [link](https://github.com/pankeshlinux/IoTSuite/wiki/Linking)]

This stage involves the invoking IoTSuite from the command-line interface. The command involves two arguments: (1) Activity name (in our case - "**invoke-linker**")  (2) a path where you want to generates output. (for instance, "**D:\Template\**")

In Eclipse, you can invoke IoTSuite in the following way:
 1. Please check the [Setup Guide](https://github.com/pankeshlinux/IoTSuite/wiki/SetUp_Guide) before go to the step 2.
 2. Go to "**Run**" Menu > "**Run Configuration**" > Press "**Argument**" Tab 
 3. Write the following two line command in the **Argument** tab, as shown in the following image.

![Linking](https://raw.githubusercontent.com/pankeshlinux/IoTSuite/master/ToolSuite/documentation-images/linker.png) 

-->

