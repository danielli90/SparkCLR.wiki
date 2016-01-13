The goal of SparkCLR is to provide C# bindings for Apache Spark Core, Spark Streaming, Spark Shell, and support both Windows and popular Linux distributions. This tutorial provides a quick introduction for creating applications using SparkCLR 1.5.200 and above distribtuions on Windows.    

## Prerequisites    
* Apache Spark 1.5.2 built with Scala 2.10. 
* Windows Server 2012 or above; or, 64-bit Windows 7 or above.
* 64-bit JDK 7u85 or above; or, 64-bit JDK 8u60 or above. OpenJDK for Windows can be downloaded from [http://www.azul.com/downloads/zulu/zulu-windows/](http://www.azul.com/downloads/zulu/zulu-windows/); Oracle JDK8 for Windows is available at Oracle website.

## Download SparkCLR distribution
First, you need to download pre-built SparkCLR distributions from https://github.com/Microsoft/SparkCLR/releases. When you unzip a SparkCLR distribution, you will see a directory layout as follows - 

````    
|-- examples
    |-- Example SparkCLR applications
|-- localmode
    |-- Scripts for running samples and examples in local mode
|-- runtime
    |-- bin
        |-- SparkCLR Nuget package binaries and its dependencies
    |-- data    
        |-- Data files used by the samples
    |-- lib
        |-- SparkCLR jar file, available at Maven Central as well
    |-- samples
        |-- SparkCLR samples
    |-- scripts
        |-- SparkCLR job submission scripts
```` 

You can run all the samples locally by invoking `localmode\RunSamples.cmd`. The script automatically downloads Apache Spark distribution and run the samples on your local machine. Note: Apache Spark distribution is a greater than 200 Mbytes download; `Runsamples.cmd` only downloads the Apache Spark distribution once.

## Run first SparkCLR application
You can always start with `examples\Pi`. The steps below help you run your first SparkCLR application locally - 
* Build the project in Visual Studio 2013 or above. Note that SparkCLR package referenced in `packages.config` and `Pi.csproj` will be automatically downloaded by Visual Studio (`nuget restore`) from <http://nuget.org>;
* Invoke `runsample.cmd`: 
````  
cd localmode
runsamples.cmd --exe Pi.exe <Pi\bin\[debug|release]> spark.local.dir %temp%
````

## Run first SparkCLR application in Spark Standalone Cluster
### Client Mode
### Cluster Mode

