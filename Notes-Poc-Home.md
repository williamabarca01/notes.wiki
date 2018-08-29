Welcome to the notes wiki!

Java en Profile
sudo nano /etc/profile

export JAVA_HOME="/usr/bin/"
#export PATH=$JAVA_HOME/bin:$PATH


Para crear almacen
export JAVA_HOME=$(update-alternatives --query java | grep Value: | awk -F'Value: ' '{print $2}' | awk -F'/bin/java' '{print $1}')