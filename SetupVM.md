Install Mongo
--------------------

(1) Create a /etc/yum.repos.d/mongodb-org-4.2.repo file so that you can install MongoDB directly using yum:

[mongodb-org-4.2]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc


(2) sudo yum install -y mongodb-org

(3) Install Java

     sudo yum install java-1.8.0-openjdk


(3) sudo mkdir /app

(4) Copy the binary to /app
      cd /app
      sudo gsutil cp gs://temp_anu/withweather/Copy of ausiotrest-0.0.1-SNAPSHOT.jar .

(5) Open port 8080

    Go to google cloud console and add **open8080** network tag to the VM

(6) Start mongodb

      sudo service mongod start

(7) Create following tables in mongo
        unitdetails
        roles

(6) Start the backend

   nohup java -Dlogging.level.org.springframework=DEBUG -jar ausiotrest-0.0.1-SNAPSHOT.jar &

