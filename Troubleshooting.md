# Pywfa Installation
1. pywfa package requires
```bash
sudo apt install -y gcc
sudo apt install -y make
```

# During variant annotation

sometimes, you might encounter a Java memory issue; 
* `Error output: java.lang.OutOfMemoryError: Java heap space`
* `Error occurred during initialization of VM`

And it will stop annotation. Although the tool wrote some outputs in the disk, only the variants before it stopped were annotated. 

To solve it, please run  `export _JAVA_OPTIONS="-Xms128m -Xmx2g"`

OR

edit `miniconda3/envs/sonar-cli/bin/snpEff` file by increasing the allocated memory
at line `default_jvm_mem_opts = ['-Xms512m', '-Xmx1g']` to your desired number for example; `['-Xms1g', '-Xmx3g'] `