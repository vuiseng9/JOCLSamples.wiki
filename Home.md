# Quick Start
### Setup working environment
```bash
git clone https://github.com/vuiseng9/ocl-vme
cd ocl-vme-dev/docker/
# change the image to vuiseng9/ocl-vme-dev, then run it.
# This is a prebuilt docker image with OCL runtime and driver for Intel CPU & IGPU
# check out docker hub: https://hub.docker.com/repository/docker/vuiseng9/ocl-vme-dev
./run_docker.sh

# Check cl devices with the command below
clinfo
```

### Setup JAVA Env. and Maven
```bash
apt-get update
apt-get install -y default-jre
apt-get install -y default-jdk
apt-get install -y maven

# Verify installation
java -version
mvn -version

# Env. Variables
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/
export M2_HOME=/usr/share/maven
export MAVEN_HOME=/usr/share/maven
export PATH=${M2_HOME}/bin:${PATH}
```
### Proxy settings for Maven
create ~/.m2/settings.xml with following
```bash
    <settings>
      <proxies>
       <proxy>
          <active>true</active>
          <protocol>http</protocol>
          <host>proxy-png.intel.com</host>
          <port>911</port>
          <nonProxyHosts>*.intel.com</nonProxyHosts>
        </proxy>
      </proxies>
    </settings>
```
### Build
```bash
git clone https://github.com/gpu/JOCLSamples.git
cd JOCLSamples
mvn clean install
```

### Run
```bash
# in JOCLSamples
java -cp target/jocl-samples-0.0.1-SNAPSHOT.jar org.jocl.samples.JOCLSample
```