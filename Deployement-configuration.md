# Déployement configuration

To deploy the application to the DMZ server, we created a github action to deploy the source code to the remote server and deploy it. To do this, we had to modify the configuration of Maven and tomcat.

## Manually connection to distant server
````bash
# Establish tunnels to DMZ Zone
ssh -f -N -L 23:10.0.1.20:22 -L 8082:10.0.1.20:8080 WORKINPROGRESS@16.170.194.237 -i ./AMT-DMZ-WORKINPROGRESS.pem

# Establish connection to the applicat server in the private subnet
ssh admin@localhost -p 23 -i ./AMT-WORKINPROGESS.pem
````
You need to have the 2 keys in your current folder to start this script

## settings.xml in Maven

````xml
<settings>
    <servers>
        <server>
            <id>tomcat9</id>
            <username>admin</username>
            <password>admin</password>
        </server>
    </servers>
</settings>
````

## tomcat-users.xml in tomcat9 configuration
````xml
<role rolename="tomcat"/>
  <role rolename="role1"/>
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <role rolename="manager-jmx" />
  <user username="admin" password="admin" roles="tomcat, role1, manager-gui, manager-script, manager-jmx"/>
</role>
````

## Maven depedency for deploy
````xml
<plugin>
     <groupId>org.apache.tomcat.maven</groupId>
     <artifactId>tomcat7-maven-plugin</artifactId>
     <version>2.0</version>
     <configuration>
         <url>http://localhost:8080/manager/text</url>
         <path>/workinprogress</path>
      </configuration>
 </plugin>
````

## Maven command for deploy
`mvn tomcat7:deploy`

## script

[Script github action](../tree/main/.github/workflows/CD.yml)