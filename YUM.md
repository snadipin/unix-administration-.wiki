

YUM:

 *  yum search  # to search for a package
*      - yum search httpd  
*   yum info  # to see information related to package
*      - yum info httpd
*  
*   yum insatll  # to install the package
*      - yum install httpd
*   yum list installed # to check the installed package

*      - yum list installed httpd

* [root@shilpakavirayani3 ~]# yum list insatlled httpd
* Loaded plugins: fastestmirror
* Loading mirror speeds from cached hostfile
*  * base: centos.usonyx.net
*  * epel: mirror.smartmedia.net.id
*  * extras: centos.usonyx.net
*  * nux-dextop: li.nux.ro
*  * updates: centos.usonyx.net
* Installed Packages
* httpd.x86_64                                                        2.4.6-67.el7.centos.6                                                        @updates
* [root@shilpakavirayani3 ~]# 
*    
*    yum  deplist # to see the dependencies 

*     - yum deplist httpd
*    yum remove # to remove software

*     - yum remove httpd
*    yum autoremove #	to remove completely and its insatlled dependencies also
*      - yum autoremove httpd
* (some lines above) 
* Removed:
* httpd.x86_64 0:2.4.6-67.el7.centos.6                                                                                                                   
* Dependency Removed:
*   apr.x86_64 0:1.4.8-3.el7_4.1      apr-util.x86_64 0:1.5.2-6.el7      httpd-tools.x86_64 0:2.4.6-67.el7.centos.6      mailcap.noarch 0:2.1.41-2.el7     
*      
*    which # to check wheather unstilled or not

*     - which httpd
* [root@shilpakavirayani3 ~]# which httpd
* /usr/bin/which: no httpd in (/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/root/bin)
* [root@shilpakavirayani3 ~]# 

*      yum list installed # hero alos we can check wheather any package insatlled or not

*         - yum list installed httpd 
*      yum repolist # it will lsit all th erepositries that system have 

*        - yum repolist
*   In redhat and centOS systems , the repositary infotrmation is present in cd /etc/yum.repos.d directory
* to clean the local yum database to see the new updates use 
* yum clean all
* yum update - it will check locally installed packages with available online packages.


