    apt-get install dpkg-dev build-essential autoconf automake bison build-essential checkinstall flex 
    apt-get install gawk gperf libiodbc2 libiodbc2-dev libssl-dev libtool python-dev 
    apt-get install odbcinst1debian2
    apt-get install unixodbc
    git clone https://github.com/openlink/virtuoso-opensource.git
    cd virtuoso-opensource/
    ./autogen.sh 
    ./configure --with-layout=debian
    make
    make install
    cp debian/init.d /etc/init.d/virtuoso
    chmod ugo+rx /etc/init.d/virtuoso

After this, service virtuoso start should get the server started initially, then test by connecting on http://localhost:8890/sparql

See notes at
http://answers.semanticweb.com/questions/3800/transforming-sparql-query-result - basically edit /var/lib/virtuoso/db/virtuoso.ini and uncomment the line relating to XSLT

For how to enable XSLT to transform query results - Important for direct piping into google charts.

Neato CORS trick when fronting /sparql with apache httpd

    <LocationMatch "/sparql">
      ProxyPass http://localhost:8890/sparql
      ProxyPassReverse http://localhost:8890/sparql
      Header add "Access-Control-Allow-Origin" "*"
    </LocationMatch>


## AWS EBS mount
    fdisk -l
    mkfs -t ext4 /dev/xvdb
    fdisk -l
    mkdir /bwddata
    vi /etc/fstab
    # Add       /dev/xvdb       /bwddata   auto    defaults,nobootwait     0       0
    mount -a
    df
    history 
