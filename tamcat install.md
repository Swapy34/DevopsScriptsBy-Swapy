step 1--->

To install Tomcat 

firstly install java latest version

---->

dnf install java-17-amazon-corretto -y



step 2----->

download Tomcat 

&nbsp;yum install -y wget



wget https://downloads.apache.org/tomcat/tomcat-11/v11.0.12/bin/apache-tomcat-11.0.12.tar.gz



step 3----->

Extract tar file

---> tar -zxvf apache-tomcat-11.0.12.tar.gz





step 4---->

configure user and password

cd apache-tomcat-11.0.12/conf/

vi tomcat-users.xml

add new files---->copy 3 lines and paste ,line 56



<role rolename="manager-gui"/>

<role rolename="manager-script"/>

<user username="Tomcat" password="root1234" roles="manager-gui,manager-script"/>



step 5---->

you need to go to context.xml file and delete last  2 line (dd command to delete)

how to go there ---->cd conf/  

&nbsp;                    vi tomcat user.xml

&nbsp;                    cd webapps/

&nbsp;                    cd manager/

&nbsp;                    cd META-INF/

edit the file using --->vi context.xml



then go to the bin directory ----> cd../../../



inside the bin directory here is the file **startup.sh**





cd tomcat11/bin



sh Jenkins.sh



chmod +x \*.sh



./startup.sh











tomcat users edit this lines :- <role rolename="manager-gui"/>





save and restart the tomcat --->

cd /opt/tomcat9/bin

./shutdown.sh

./startup.sh

