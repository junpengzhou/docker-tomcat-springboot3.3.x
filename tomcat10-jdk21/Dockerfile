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
# 2.1 配置常用 shell 别名（ll, la 等）
# ============================================================
RUN cat > /etc/profile.d/aliases.sh <<EOF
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
# 4. 安装 Tomcat 10.1.x（适配 Spring Boot 3.3.x / Jakarta EE 10）
# ============================================================
ENV CATALINA_HOME=/opt/tomcat
ENV CATALINA_BASE="${CATALINA_HOME}"
ENV PATH="${CATALINA_HOME}/bin:${PATH}"

COPY tomcat.tar.gz /tmp/tomcat.tar.gz

RUN set -eux; \
    mkdir -p "${CATALINA_HOME}" \
    && tar -zxf /tmp/tomcat.tar.gz --strip-components=1 -C "${CATALINA_HOME}" \
    && rm -f /tmp/tomcat.tar.gz \
    && rm -rf "${CATALINA_HOME}/webapps/ROOT" \
               "${CATALINA_HOME}/webapps/docs" \
               "${CATALINA_HOME}/webapps/examples" \
               "${CATALINA_HOME}/webapps/host-manager" \
               "${CATALINA_HOME}/webapps/manager" \
               "${CATALINA_HOME}/temp/"* \
    && chmod +x "${CATALINA_HOME}/bin/"*.sh

# ============================================================
# 4.1 reinforcement conf/web.xml
#     - Prohibit access to JSP/JSPX (servlet-mapping to keep jsp: delete will leave the request
#       DefaultServlet, spit out .jsp as static resource, leaking source code)
#     - Enable httpheadSecurity filter
#     - Cookie, open HttpOnly, Ssession just go Cookie
#     the anchor relies on the structure of conf/web.xml in tomcat.tar.gz, and the wk directly fails when it is modified
# ============================================================
RUN cat > /tmp/hardening-filters.xml <<'EOF'
    <filter>
        <filter-name>httpHeaderSecurity</filter-name>
        <filter-class>org.apache.catalina.filters.HttpHeaderSecurityFilter</filter-class>
        <init-param>
            <param-name>antiClickJackingOption</param-name>
            <param-value>SAMEORIGIN</param-value>
        </init-param>
        <async-supported>true</async-supported>
    </filter>
    <filter-mapping>
        <filter-name>httpHeaderSecurity</filter-name>
        <url-pattern>/*</url-pattern>
        <dispatcher>REQUEST</dispatcher>
    </filter-mapping>
EOF

RUN cat > /tmp/hardening-session.xml <<'EOF'
        <cookie-config>
            <http-only>true</http-only>
        </cookie-config>
        <tracking-mode>COOKIE</tracking-mode>
EOF

RUN cat > /tmp/hardening-jsp.xml <<'EOF'
    <security-constraint>
        <web-resource-collection>
            <web-resource-name>Disable JSP Access</web-resource-name>
            <url-pattern>*.jsp</url-pattern>
            <url-pattern>*.jspx</url-pattern>
        </web-resource-collection>
        <auth-constraint/>
    </security-constraint>
EOF

RUN cat > /tmp/harden.awk <<'AWK'
{
    if ($0 ~ /<servlet>/ && !f) {
        while ((getline l < "/tmp/hardening-filters.xml") > 0) print l
        f = 1
    }
    if ($0 ~ /<\/session-config>/ && !s) {
        while ((getline l < "/tmp/hardening-session.xml") > 0) print l
        s = 1
    }
    if ($0 ~ /<welcome-file>index\.jsp<\/welcome-file>/) {
        w = 1
        next
    }
    if ($0 ~ /<\/web-app>/ && !c) {
        while ((getline l < "/tmp/hardening-jsp.xml") > 0) print l
        c = 1
    }
    print
}
END {
    if (!f || !s || !c || !w) {
        print "hardening failed: anchor not found in conf/web.xml" > "/dev/stderr"
        exit 1
    }
}
AWK

RUN set -eux; \
    awk -f /tmp/harden.awk "${CATALINA_HOME}/conf/web.xml" > /tmp/web.xml.new \
    && mv /tmp/web.xml.new "${CATALINA_HOME}/conf/web.xml" \
    && rm -f /tmp/harden.awk /tmp/hardening-filters.xml /tmp/hardening-session.xml /tmp/hardening-jsp.xml \
    && grep -q "HttpHeaderSecurityFilter" "${CATALINA_HOME}/conf/web.xml" \
    && grep -q "http-only" "${CATALINA_HOME}/conf/web.xml" \
    && grep -q "Disable JSP Access" "${CATALINA_HOME}/conf/web.xml" \
    && ! grep -q "index.jsp" "${CATALINA_HOME}/conf/web.xml"

# ============================================================
# 5. 优化 server.xml
#    - 使用 NIO2 协议（高性能非阻塞 I/O）
#    - 调整线程池、连接超时、Keep-Alive 等参数
#    - 禁用 AJP 连接器
#    - 关闭自动部署（生产环境安全加固）
#    - Close 805 AND close port (default password SHUTDOWN IS public)
#    - The anomaly page does not output stack and Tomcat versions
# ============================================================
RUN cat > "${CATALINA_HOME}/conf/server.xml" <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!-- port="-1"：不监听关停端口，容器里用 docker stop 即可，catalina.sh stop 将不可用 -->
<Server port="-1">

  <Listener className="org.apache.catalina.startup.VersionLoggerListener" />
  <Listener className="org.apache.catalina.core.AprLifecycleListener" />
  <Listener className="org.apache.catalina.core.JreMemoryLeakPreventionListener" />
  <Listener className="org.apache.catalina.mbeans.GlobalResourcesLifecycleListener" />
  <Listener className="org.apache.catalina.core.ThreadLocalLeakPreventionListener" />

  <Service name="Catalina">

    <!-- HTTP/1.1 NIO2 Connector: 高性能非阻塞 -->
    <!-- serverRemoveAppProvidedValues：剥掉应用自己写入的 Server 响应头 -->
    <Connector port="8080"
               protocol="org.apache.coyote.http11.Http11Nio2Protocol"
               maxThreads="1000"
               minSpareThreads="50"
               acceptCount="1000"
               connectionTimeout="15000"
               keepAliveTimeout="30000"
               maxKeepAliveRequests="200"
               maxConnections="10000"
               enableLookups="false"
               URIEncoding="UTF-8"
               serverRemoveAppProvidedValues="true"
               compression="on"
               compressionMinSize="2048"
               compressibleMimeType="text/html,text/xml,text/plain,text/css,text/javascript,application/javascript,application/json,application/xml"
               relaxedQueryChars="[]"
               />

    <Engine name="Catalina" defaultHost="localhost">

      <!-- Access Log -->
      <Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="false" deployXML="false">

        <Valve className="org.apache.catalina.valves.ErrorReportValve"
               showReport="false"
               showServerInfo="false"
        />

        <Valve className="org.apache.catalina.valves.AccessLogValve"
               directory="logs"
               prefix="access_log"
               suffix=".log"
               pattern="%h %l %u %t &quot;%r&quot; %s %b %D"
               rotatable="true"
               maxDays="7"
        />
      </Host>
    </Engine>
  </Service>
</Server>
EOF

# ============================================================
# 6. 优化 JVM 参数（适用于容器化部署的 JDK 21）
# ============================================================
ENV JAVA_OPTS="-Dfile.encoding=UTF-8 \
-Dstdout.encoding=UTF-8 \
-Dstderr.encoding=UTF-8 \
-Xms512m \
-XX:MaxRAMPercentage=60.0 \
-XX:MetaspaceSize=256m \
-XX:MaxMetaspaceSize=600m \
-XX:+UseG1GC \
-XX:+UseStringDeduplication \
-XX:AutoBoxCacheMax=100000 \
-Djava.security.egd=file:/dev/./urandom \
-XX:+HeapDumpOnOutOfMemoryError \
-XX:HeapDumpPath=${CATALINA_HOME}/logs/heap_dump.hprof \
-XX:FlightRecorderOptions=repository=${CATALINA_HOME}/logs/jfr"

# Extra JVM options appended at runtime, e.g. -XX:StartFlightRecording=...
# Later options win, so this can also override the defaults above
ENV EXT_JAVA_OPTS=""

# 写入 setenv.sh（Tomcat 启动时自动加载）
# 注意：使用 <<SETENV（无引号）让变量在构建时展开，heredoc的用法
RUN cat > "${CATALINA_HOME}/bin/setenv.sh" <<'EOF'
#!/bin/bash
export JAVA_OPTS="${JAVA_OPTS} ${EXT_JAVA_OPTS}"
export CATALINA_PID="${CATALINA_HOME}/tomcat.pid"
export CATALINA_OUT="${CATALINA_HOME}/logs/catalina.out"
EOF
RUN chmod +x "${CATALINA_HOME}/bin/setenv.sh"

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
    ${CATALINA_HOME}/logs/catalina.out {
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
RUN cat > "${CATALINA_HOME}/bin/launch.sh" <<EOF
#!/bin/bash

# 1. Background logrotate trigger loop (check every 1 hour)
(
    while true; do
        sleep 3600
        /usr/sbin/logrotate /etc/logrotate.d/catalina --state ${CATALINA_HOME}/logs/.logrotate.state
    done
) &

# 2. Start Tomcat, write logs to catalina.out, and run as PID 1
exec catalina.sh run >> ${CATALINA_HOME}/logs/catalina.out 2>&1
EOF
RUN chmod +x "${CATALINA_HOME}/bin/launch.sh"

# ============================================================
# 10. 暴露端口 & 启动
# ============================================================
EXPOSE 8080

WORKDIR ${CATALINA_HOME}

ENV APP_USER=appuser
ENV APP_UID=1000
ENV APP_GID=1000

RUN groupadd -g ${APP_GID} ${APP_USER} \
    && useradd -u ${APP_UID} -g ${APP_GID} -m -s /bin/bash ${APP_USER} \
    && chown -R ${APP_UID}:${APP_GID} ${CATALINA_HOME}

# Tomcat Starts read-only conf: application cannot be modified by RCE conf/ web.xml to remove JSP limit
RUN chown -R root:root "${CATALINA_HOME}/conf" \
    && chmod -R a+rX "${CATALINA_HOME}/conf"

# Tomcat needs to write logs/work/temp/webapps, loglotate also write status files under logs
USER ${APP_USER}

CMD ["launch.sh"]
