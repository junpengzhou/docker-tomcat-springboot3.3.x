# ============================================================
# 基础镜像：AlmaLinux 10（RHEL 兼容，支持 dnf/yum）
# ============================================================
FROM almalinux:10-minimal AS base

# Unlocale sun.jnu.encoding will degenerate to US-ASCII, Chinese filename Paths.get() will throw InvalidPathException
ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# ============================================================
# 1. 配置阿里云 yum 源
# ============================================================
RUN cat > /etc/yum.repos.d/aliyun-base.repo <<'EOF'
[baseos]
name=AlmaLinux 10 - BaseOS - Aliyun
baseurl=https://mirrors.aliyun.com/almalinux/10/BaseOS/$basearch/os/
gpgcheck=0
enabled=1

[appstream]
name=AlmaLinux 10 - AppStream - Aliyun
baseurl=https://mirrors.aliyun.com/almalinux/10/AppStream/$basearch/os/
gpgcheck=0
enabled=1

[epel]
name=Extra Packages for Enterprise Linux 10 - Aliyun
baseurl=https://mirrors.aliyun.com/epel/10/Everything/$basearch/
gpgcheck=0
enabled=1
EOF

# 需要有共享的变量提到最上面来了
ENV ARTHAS_HOME=/opt/arthas
# 定义应用目录
ENV APP_HOME=/opt/app
# 定义程序包的位置
ENV APP_PKGS_HOME=${APP_HOME}/pkgs

# ============================================================
# 2.1 安装常用工具：curl, vim, htop, telnet, procps, net-tools, logrotate 等
# ============================================================
RUN microdnf install -y \
        curl wget tar gzip unzip \
        vim-enhanced \
        iputils iproute procps-ng tcpdump \
        htop \
        telnet \
        net-tools \
        procps-ng \
        findutils \
        shadow-utils \
        fontconfig \
        logrotate \
        nspr nss libxcb dbus-libs \
    && microdnf clean all

# ============================================================
# 2.2 配置常用 shell 别名（ll, la 等）
# ============================================================
RUN cat > /etc/profile.d/aliases.sh <<'EOF'
alias ll='ls -lh --color=auto'
alias la='ls -lAh --color=auto'
alias l='ls -CF --color=auto'
alias ls='ls --color=auto'
alias grep='grep --color=auto'
alias df='df -h'
alias du='du -h'
alias free='free -h'
alias cls='clear'
alias arthas='java -jar ${ARTHAS_HOME}/arthas-boot.jar'
EOF

# ============================================================
# 3. 安装 JDK 21（Eclipse Temurin / Adoptium）
# ============================================================
ENV JAVA_VERSION=21
ENV JAVA_HOME=/opt/java/jdk-21
ENV PATH="${JAVA_HOME}/bin:${PATH}"

RUN set -eux; \
    ARCH=$(uname -m); \
    JDK_URL="https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz"; \
    curl -fsSL -o /tmp/jdk.tar.gz "${JDK_URL}" \
    && mkdir -p /opt/java \
    && tar -zxf /tmp/jdk.tar.gz -C /opt/java \
    && mv /opt/java/jdk-21* "${JAVA_HOME}" \
    && rm -f /tmp/jdk.tar.gz \
    && java -version

# ============================================================
# 4. 创建应用目录
# ============================================================
RUN mkdir -p ${APP_HOME}/logs
RUN mkdir -p ${APP_HOME}/bin
RUN mkdir -p ${APP_PKGS_HOME}

# ============================================================
# 5. 复制Demo示例应用 JAR 包（内置默认应用，支持 -v 覆盖）
# ============================================================
COPY springboot3-demo.jar ${APP_PKGS_HOME}/

# ============================================================
# 6. 优化 JVM 参数（适用于容器化部署的 JDK 21）
# ============================================================
ENV JAVA_OPTS="-Dfile.encoding=UTF-8 \
-Dstdout.encoding=UTF-8 \
-Dstderr.encoding=UTF-8 \
-Xms512m \
-XX:MaxRAMPercentage=75.0 \
-XX:MetaspaceSize=256m \
-XX:MaxMetaspaceSize=600m \
-XX:+UseG1GC \
-XX:+UseStringDeduplication \
-XX:AutoBoxCacheMax=100000 \
-Djava.security.egd=file:/dev/./urandom \
-XX:+HeapDumpOnOutOfMemoryError \
-XX:HeapDumpPath=${APP_HOME}/logs/heap_dump.hprof"

# Extra JVM options appended at runtime, e.g. -XX:StartFlightRecording=...
# Later options win, so this can also override the defaults above
ENV EXT_JAVA_OPTS=""

# ============================================================
# 7. 安装 Arthas（阿里巴巴 Java 诊断工具）
# ============================================================

RUN mkdir -p "${ARTHAS_HOME}" \
    && curl -fsSL -o /tmp/arthas.zip \
        "https://arthas.aliyun.com/download/latest_version?mirror=aliyun" \
    && unzip -o /tmp/arthas.zip -d "${ARTHAS_HOME}" \
    && rm -f /tmp/arthas.zip \
    && chmod +x "${ARTHAS_HOME}/arthas-boot.jar" 2>/dev/null || true

# ============================================================
# 8. 创建日志切割脚本 Create logrotate config for catalina.out
# ============================================================
RUN cat > /etc/logrotate.d/catalina <<LOGROTATE_CONF
${APP_HOME}/logs/catalina.out {
    daily
    missingok
    notifempty
    copytruncate
    compress
    dateext
    dateformat .%Y-%m-%d
    extension .out
    rotate 60
}
LOGROTATE_CONF

# ============================================================
# 9. 创建我的自定义启动脚本
# ============================================================
RUN cat > "${APP_HOME}/bin/launch.sh" <<'EOF'
#!/bin/bash

# 1. Change to the app package home directory
cd ${APP_PKGS_HOME}

# 2. Find the JAR file in the app home directory
JAR_FILE=$(ls -1 *.jar 2>/dev/null | head -n 1)

# 3. Check if JAR file exists
if [ -z "${JAR_FILE}" ]; then
    echo "Error: No JAR file found in ${APP_PKGS_HOME}"
    exit 1
fi

# 4. Background logrotate trigger loop (check every 1 hour)
(
    while true; do
        sleep 3600
        /usr/sbin/logrotate /etc/logrotate.d/catalina --state ${APP_HOME}/logs/.logrotate.state
    done
) &

# 5. Start application, write logs to catalina.out, and run as PID 1
echo "Starting ${APP_PKGS_HOME}/${JAR_FILE} ..."
exec java ${JAVA_OPTS} ${EXT_JAVA_OPTS} -jar ${APP_PKGS_HOME}/${JAR_FILE} \
    >> ${APP_HOME}/logs/catalina.out 2>&1
EOF
RUN chmod +x "${APP_HOME}/bin/launch.sh"
ENV PATH="${APP_HOME}/bin:${PATH}"

# ============================================================
# 10. 暴露端口 & 启动
# ============================================================
EXPOSE 8080

WORKDIR ${APP_HOME}

ENV APP_USER=appuser
ENV APP_UID=1000
ENV APP_GID=1000

RUN groupadd -g ${APP_GID} ${APP_USER} \
    && useradd -u ${APP_UID} -g ${APP_GID} -m -s /bin/bash ${APP_USER} \
    && mkdir -p /data \
    && chown -R ${APP_UID}:${APP_GID} ${APP_HOME}/logs /data

# apply only logs and /data directories for running (catalina.out, heap dump, built-in demo logback path)
USER ${APP_USER}

CMD ["launch.sh"]
