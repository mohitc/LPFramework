# Start from Fedora 44
FROM fedora:45

# Copy maven settings.xml
COPY settings.xml /root/.m2/settings.xml

# Install Adoptium Repo
COPY adoptium.repo /etc/yum.repos.d/adoptium.repo

# Install java and some common packages and update dependencies from image
RUN dnf install --setopt=install_weak_deps=False temurin-25-jdk wget git gcc g++ awk -y && \
    dnf update -y

# Java Home configuration 
RUN cat <<EOF > /etc/bashrc
export JAVA_HOME=$((readlink -f /usr/bin/java) | xargs dirname | xargs dirname)
EOF

RUN source /etc/bashrc

# Download and install Maven 

ARG MAVEN_VERSION=3.10.3
RUN wget https://dlcdn.apache.org/maven/maven-3/${MAVEN_VERSION}/binaries/apache-maven-${MAVEN_VERSION}-bin.tar.gz -P /tmp && \
    tar -zxvf /tmp/apache-maven-${MAVEN_VERSION}-bin.tar.gz -C /opt && \
    ln -s /opt/apache-maven-${MAVEN_VERSION} /opt/maven

ENV M2_HOME="/opt/maven"
ENV MAVEN_HOME="/opt/maven"
ENV PATH="/opt/maven/bin:$PATH"

# Download and install glpk
# GLPK uses ANSI C standards and does not build with the latest versions of C because of bool typedef instantiations.
# Setup CFLAGS env variables during the configure and installation process to force using the ansi C standards for the
# GLPK builds.
ENV CFLAGS="-ansi"
ARG GLPK_VERSION=5.0
RUN wget https://ftp.gnu.org/gnu/glpk/glpk-${GLPK_VERSION}.tar.gz -P /tmp && \
    tar -zxvf /tmp/glpk-${GLPK_VERSION}.tar.gz -C /tmp && \
    cd /tmp/glpk-${GLPK_VERSION} && \
    ./configure && \
    make && \
    make install

ENV CFLAGS=""
ENV LD_LIBRARY_PATH="/usr/local/lib"

# Download and install jextract
RUN wget https://download.java.net/java/early_access/jextract/25/2/openjdk-25-jextract+2-4_linux-x64_bin.tar.gz -P /tmp && \
    tar -zxvf /tmp/openjdk-25-jextract+2-4_linux-x64_bin.tar.gz -C /opt && \
    ln -s /opt/jextract-25 /opt/jextract

ENV PATH="/opt/jextract/bin:$PATH"

# Download and install SCIPOpt
ARG SCIP_VERSION=10.1.0
RUN wget https://www.scipopt.org/download/release/scipoptsuite-${SCIP_VERSION}.tgz -P /tmp && \
    tar -zxvf /tmp/scipoptsuite-${SCIP_VERSION}.tgz -C /opt && \
    ln -s /opt/scipoptsuite-${SCIP_VERSION} /opt/scipopt

RUN dnf install --setopt=install_weak_deps=False cmake coin-or-Ipopt-devel gmp-devel zlib-ng-devel zlib-ng-compat-devel readline-devel boost-devel tbb-devel mpfr-devel -y
RUN mkdir /opt/scipopt/build && \
    cd /opt/scipopt/build && \
    cmake .. && \
    make && \
    make install

# Download and install HIGHS
ARG HIGHS_VERSION=v1.16.1
RUN cd /opt/ && \
    git clone --branch ${HIGHS_VERSION} --single-branch https://github.com/ERGO-Code/HiGHS.git && \
    cd /opt/HiGHS && \
    cmake -S . -B build && \
    cmake --build build

# Download and install Mosek
ARG MOSEK_VERSION=11.2.12
ARG MOSEK_MAJOR_VERSION=11.2
RUN wget https://download.mosek.com/stable/${MOSEK_VERSION}/mosektoolslinux64x86.tar.bz2 -P /tmp && \
    tar -xvf /tmp/mosektoolslinux64x86.tar.bz2 -C /tmp && \
    mv /tmp/mosek/${MOSEK_MAJOR_VERSION} /opt/mosek

ENV LD_LIBRARY_PATH="/opt/mosek/tools/platform/linux64x86/bin:$LD_LIBRARY_PATH"
ENV PATH="/opt/mosek/tools/platform/linux64x86/bin:$PATH"

# Install pinentry for gpg signing

RUN dnf install pinentry -y

# Cleanup downloads
RUN rm -rf /tmp/*
