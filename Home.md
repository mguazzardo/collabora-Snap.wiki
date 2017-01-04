
Script
Based in: https://help.nextcloud.com/t/tutorial-collabora-2-0-without-using-docker/2546


    apt-get  -y install snapd
    snap install --candidate nextcloud
    echo "net.ipv6.conf.all.disable_ipv6 = 1"  >> /etc/sysctl.conf
    echo "net.ipv6.conf.default.disable_ipv6 = 1"  >> /etc/sysctl.conf
    echo "net.ipv6.conf.lo.disable_ipv6 = 1"  >> /etc/sysctl.conf
    sleep 10

    apt-get -y install docker.io
    docker pull collabora/code
    docker run -t -d -p 0.0.0.0:9980:9980 --restart always --cap-add MKNOD collabora/code

    CONTENER_ID=$(docker ps | grep colla | awk '{print $1}')
    docker cp $CONTENER_ID:/opt/collaboraoffice5.1/ /opt/
    docker cp $CONTENER_ID:/usr/bin/loolforkit /usr/bin/
    docker cp $CONTENER_ID:/usr/bin/loolmap /usr/bin/
    docker cp $CONTENER_ID:/usr/bin/loolmount /usr/bin/
    docker cp $CONTENER_ID:/usr/bin/looltool /usr/bin/
    docker cp $CONTENER_ID:/usr/bin/loolwsd /usr/bin/
    docker cp $CONTENER_ID:/usr/bin/loolwsd-systemplate-setup /usr/bin/
    docker cp $CONTENER_ID:/etc/loolwsd/ /etc/
    docker cp $CONTENER_ID:/usr/share/loolwsd/ /usr/share/
    docker cp $CONTENER_ID:/usr/lib/libPocoCrypto.so.45 /usr/lib/
    docker cp $CONTENER_ID:/usr/lib/libPocoFoundation.so.45 /usr/lib/
    docker cp $CONTENER_ID:/usr/lib/libPocoJSON.so.45 /usr/lib/
    docker cp $CONTENER_ID:/usr/lib/libPocoNet.so.45 /usr/lib/
    docker cp $CONTENER_ID:/usr/lib/libPocoNetSSL.so.45 /usr/lib/
    docker cp $CONTENER_ID:/usr/lib/libPocoUtil.so.45 /usr/lib/
    docker cp $CONTENER_ID:/usr/lib/libPocoXML.so.45 /usr/lib/
    docker stop $CONTENER_ID
    docker rm $CONTENER_ID

    apt-get -y install libcups2 libgl1-mesa-glx libsm6 libpixman-1-0 libxcb-shm0 libxcb-render0 libxrender1 libcairo2-dev sudo


    cat <<  EOT > /etc/loolwsd/lool.bkp
    <config>
    <!-- Note: 'default' attributes are used to document a setting's default value as well as to use as fallback. -->
    <!-- Note: When adding a new entry, a default must be set in WSD in case the entry is missing upon deployment. -->
    <tile_cache_path desc="Path to a directory where to keep the tile cache." type="path" relative="false" default="/var/cache/loolwsd"></tile_cache_path>
    <sys_template_path desc="Path to a template tree with shared libraries etc to be used as source for chroot jails for child processes." type="path" relative="true" default="systemplate"></sys_template_path>
    <lo_template_path desc="Path to a LibreOffice installation tree to be copied (linked) into the jails for child processes. Should be on the same file system as systemplate." type="path" relative="false" default="/opt/collaboraoffice5.1"></lo_template_path>
    <child_root_path desc="Path to the directory under which the chroot jails for the child processes will be created. Should be on the same file system as systemplate and lotemplate. Must be an empty directory." type="path" relative="true" default="jails"></child_root_path>
     <server_name desc="Hostname:port of the server running loolwsd. If empty, it's derived from the request." type="string" default=""></server_name>
    <file_server_root_path desc="Path to the directory that should be considered root for the file server. This should be the directory containing loleaflet." type="path" relative="true" default="../loleaflet/../"></file_server_root_path>
    <num_prespawn_children desc="Number of child processes to keep started in advance and waiting for new clients." type="uint" default="1">1</num_prespawn_children>
    <per_document desc="Document-specific settings, including LO Core settings.">
        <max_concurrency desc="The maximum number of threads to use while processing a document." type="uint" default="4">4</max_concurrency>
      </per_document>
      <loleaflet_html desc="Allows UI customization by replacing the single endpoint of loleaflet.html" type="string" default="loleaflet.html">loleaflet.html</loleaflet_html>
     <logging>
        <color type="bool">true</color>
        <level type="string" desc="Can be 0-8, or none (turns off logging), fatal, critical, error, warning, notice, information, debug, trace" default="warning">warning</level>
        <file enable="false">
            <property name="path" desc="Log file path.">/var/log/loolwsd.log</property>
            <property name="rotation" desc="Log file rotation strategy. See Poco FileChannel.">never</property>
            <property name="archive" desc="Append either timestamp or number to the archived log filename.">timestamp</property>
            <property name="compress" desc="Enable/disable log file compression.">true</property>
            <property name="purgeAge" desc="The maximum age of log files to preserve. See Poco FileChannel.">10 days</property>
            <property name="purgeCount" desc="The maximum number of log archives to preserve. Use 'none' to disable purging. See Poco FileChannel.">10</property>
            <property name="rotateOnOpen" desc="Enable/disable log file rotation on opening.">true</property>
            <property name="flush" desc="Enable/disable flushing after each entry. May harm performance.">false</property>
        </file>
    </logging>
    <trace desc="Dump commands and notifications for replay" enable="true">
        <path desc="Output file path" compress="true">/tmp/looltrace.gz</path>
        <filter>
            <message desc="Regex pattern of messages to exclude"></message>
        </filter>
        <outgoing>
            <record desc="Whether or not to record outgoing messages" default="false">false</record>
        </outgoing>
    </trace>

    <ssl desc="SSL settings">
        <enable type="bool" default="true">false</enable>
        <termination desc="Connection via proxy where loolwsd acts as working via https, but actually uses http." type="bool" default="true">false</termination>
        <cert_file_path desc="Path to the cert file" relative="false">/etc/loolwsd/cert.pem</cert_file_path>
        <key_file_path desc="Path to the key file" relative="false">/etc/loolwsd/key.pem</key_file_path>
        <ca_file_path desc="Path to the ca file" relative="false">/etc/loolwsd/ca-chain.cert.pem</ca_file_path>
    </ssl>

    <storage desc="Backend storage">
        <filesystem allow="false" />
        <wopi desc="Allow/deny wopi storage. Mutually exclusive with webdav." allow="true">
            <host desc="Regex pattern of hostname to allow or deny." allow="true">localhost</host>
            <host desc="Regex pattern of hostname to allow or deny." allow="true">10\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}</host>
            <host desc="Regex pattern of hostname to allow or deny." allow="true">172\.1[6789]\.[0-9]{1,3}\.[0-9]{1,3}</host>
            <host desc="Regex pattern of hostname to allow or deny." allow="true">172\.2[0-9]\.[0-9]{1,3}\.[0-9]{1,3}</host>
            <host desc="Regex pattern of hostname to allow or deny." allow="true">172\.3[01]\.[0-9]{1,3}\.[0-9]{1,3}</host>
            <host desc="Regex pattern of hostname to allow or deny." allow="true">192\.168\.[0-9]{1,3}\.[0-9]{1,3}</host>
            <host desc="Regex pattern of hostname to allow or deny." allow="false">192\.168\.1\.1</host>
            <max_file_size desc="Maximum document size in bytes to load. 0 for unlimited." type="uint">0</max_file_size>
        </wopi>
        <webdav desc="Allow/deny webdav storage. Mutually exclusive with wopi." allow="false">
            <host desc="Hostname to allow" allow="false">localhost</host>
        </webdav>
    </storage>

    <admin_console desc="Web admin console settings.">
        <username desc="The username of the admin console. Must be set."></username>
        <password desc="The password of the admin console. Must be set."></password>
    </admin_console>

    </config>
    EOT


    cp /etc/loolwsd/loolwsd.xml /etc/loolwsd/loolwsd.ori
    cp /etc/loolwsd/lool.bkp /etc/loolwsd/loolwsd.xml

    useradd lool
    sudo setcap cap_fowner,cap_mknod,cap_sys_chroot=ep /usr/bin/loolforkit
    sudo setcap cap_sys_admin=ep /usr/bin/loolmount
    mkdir /var/cache/loolwsd/ -p
    mkdir /opt/lool/child-roots/ -p
    chown -R lool:lool /var/cache/loolwsd/
    chown -R  lool:lool /opt/lool/child-roots/
    sudo /usr/bin/loolwsd-systemplate-setup /opt/lool/systemplate /opt/collaboraoffice5.1
    sudo chown -R lool:lool /opt/lool/systemplate



     cat << EOF > /etc/systemd/system/loolwsd.service

     [Unit]
     Description=loolwsd as a service

     [Service]
     User=lool
     ExecStart=/usr/bin/loolwsd --o:sys_template_path=/opt/lool/systemplate --o:lo_template_path=/opt/collaboraoffice5.1 --o:child_root_path=/opt/lool/child-roots --o:file_server_root_path=/usr/share/loolwsd
     ExecReload=/bin/kill -HUP $MAINPID
     KillMode=process
     Restart=on-failure

     [Install]
     WantedBy=multi-user.target

     EOF


     systemctl enable /etc/systemd/system/loolwsd.service
     systemctl daemon-reload
     systemctl start loolwsd.service


