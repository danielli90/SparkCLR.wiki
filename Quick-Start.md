This tutorial provides a quick introduction to using SparkCLR M1.

The ultimate goal of SparkCLR is to provide C# bindings for Apache Spark Core, Spark Streaming, and Spark Shell, and support both Windows and popular Linux distributions. In M1, we primarily focus on Spark Core API and Windows support.

You can download pre-built SparkCLR releases from https://github.com/Microsoft/SparkCLR/releases. When you unzip sparkclr zip file, you will see a directory layout as follows - 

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

Pre-built SparkCLR releases require Java 7+,  Spark 1.6.0 uses Scala 2.10. You will need to use a compatible Scala version (2.10.x).


