$ sudo vi /etc/init.d/character-api-server

#!/bin/sh

SERVICE_NAME=character-api-server
PATH_TO_JAR=/var/lib/jenkins/workspace/character-api-server/target/swagger-spring-1.0.0.jar
PID_PATH=/tmp/character-api-server.pid

case $1 in
    start)
        echo "Starting $SERVICE_NAME ..."
        if [ ! -f $PID_PATH ]; then
            nohup /usr/java/jdk1.8.0_92/bin/java -jar $PATH_TO_JAR /tmp 2>> /dev/null >> /dev/null &
                echo $! > $PID_PATH
            echo "$SERVICE_NAME started ..."
        else
            echo "$SERVICE_NAME is already running ..."
        fi
    ;;
    stop)
        if [ -f $PID_PATH ]; then
            PID=$(cat $PID_PATH);
            echo "$SERVICE_NAME stoping ..."
            kill $PID
            echo "$SERVICE_NAME stopped ..."
            rm $PID_PATH
        else
            echo "$SERVICE_NAME is not runngin ..."
        fi
    ;;
    restart)
        if [ -f $PID_PATH ]; then
            PID=$(cat $PID_PATH);
            echo "$SERVICE_NAME stoping ..."
            kill $PID
            echo "$SERVICE_NAME stopped ..."
            rm $PID_PATH
            echo "Starting $SERVICE_NAME ..."
            nohup /usr/java/jdk1.8.0_92/bin/java -jar $PATH_TO_JAR /tmp 2>> /dev/null >> /dev/null &
                echo $! > $PID_PATH
            echo "$SERVICE_NAME started ..."
        else
            echo "$SERVICE_NAME is not runngin ..."
        fi
    ;;
esac




  
$ sudo chmod 755 /etc/init.d/character-api-server