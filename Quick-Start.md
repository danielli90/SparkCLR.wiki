The goal of SparkCLR is to provide C# bindings for Apache Spark Core, Spark Streaming, Spark Shell, and support both Windows and popular Linux distributions. This tutorial provides a quick introduction for creating applications using SparkCLR M1 on Windows.    

## Prerequisites    
* Apache Spark 1.5.2 built with Scala 2.10. 
* Windows Server 2012 or above; or, 64-bit Windows 7 or above.
* 64-bit JDK 7u85 or above; or, 64-bit JDK 8u60 or above. OpenJDK for Windows can be downloaded from [http://www.azul.com/downloads/zulu/zulu-windows/](http://www.azul.com/downloads/zulu/zulu-windows/); Oracle JDK8 for Windows is available at Oracle website.

## Download SparkCLR distribution
First, you can download pre-built SparkCLR releases from https://github.com/Microsoft/SparkCLR/releases. When you unzip a SparkCLR distribution, you will see a directory layout as follows - 

````    
|-- examples
    |-- example SparkCLR applications
|-- localmode
    |-- Scripts for running samples in local mode
|-- run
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

You can run all the samples locally by invoking `localscripts\RunSamples.cmd`. The script automatically downloads Apache Spark distribution and executes the samples on your local machine.

## Run first SparkCLR application
You can always start with `examples\Pi`. The steps below help you run your first SparkCLR application locally - 
* Build the project in Visual Studio 2013 or above. Note that SparkCLR package referenced in `packages.config` and `Pi.csproj` should be available at <http://nuget.org> already (just search SparkCLR at <http://nuget.org>), Visual Studio (`nuget restore`) will automatically download SparkCLR nuget package;
* Xcopy `Pi` `bin\[debug|release]` to a new directory next to `samples` in the layout above, let's say the new directory is `Pi`;  
* Change `localscript\RunSamples.cmd`:     
    - Add a new line `set PI_DIR=%SPARKCLR_HOME%\PI` below `set SAMPLES_DIR=%SPARKCLR_HOME%\samples`;  
    - Replace `call sparkclr-submit.cmd...` with `call sparkclr-submit.cmd --exe Pi.exe %PI_DIR% spark.local.dir %TEMP_DIR% %*`  
    - Invoke `localscripts\Runsamples.cmd` to run Pi program locally.



