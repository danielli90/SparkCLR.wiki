The goal of SparkCLR is to provide C# bindings for Apache Spark Core, Spark Streaming, Spark Shell, and support both Windows and popular Linux distributions. This tutorial provides a quick introduction for creating applications using SparkCLR M1 on Windows.    

# Prerequisites    
* Apache Spark 1.5.2 built with Scala 2.10. 
* Windows Server 2012 or above; or, 64-bit Windows 7 or above.
* 64-bit JDK 7u85 or above; or, 64-bit JDK 8u60 or above. OpenJDK for Windows can be downloaded from [http://www.azul.com/downloads/zulu/zulu-windows/](http://www.azul.com/downloads/zulu/zulu-windows/); Oracle JDK8 for Windows is available at Oracle website.

# Download SparkCLR distribution
First, you can download pre-built SparkCLR releases from https://github.com/Microsoft/SparkCLR/releases. When you unzip a SparkCLR distribution, you will see a directory layout as follows - 

````    
. 
+-- run
|   +-- bin:     SparkCLR Nuget package binaries and its dependencies
|   +-- data:    Data files used by the samples
|   +-- lib:     SparkCLR Maven Central package
|   +-- samples: SparkCLR samples
|   +-- scripts: SparkCLR job submission scripts
+-- localscript: Scripts for running samples in local mode
```` 

You can run all the samples locally by invoking `localscripts\RunSamples.cmd`. The script automatically downloads Apache Spark distribution and executes the samples on your local machine.

# Build first SparkCLR program


