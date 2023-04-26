Provisionamento de um servidor web apache 


#/mkdir scripts2
#/cd/scripts2
/scripts2# nano script-iac2.sh

#!/bin/bash
echo "Atualizando o servidor"
apt-get update
apt-get upgrade -y
apt-get install apache2 -y
apt-get install unzip -y

echo "baixando e copiando os arquivos da instalação
cd /tmp
wget <inserir a cópia do link da aplicação no github qué está em main.zip>
unzip main.zip
cd linux-site-dio-main 
cp - R * /var/www/html/

/scripts2# chmod +x script-iac2.sh

/scripts2# ./script-iac2.sh

/scripts2# cd /var/www/html/
/var/www/html# ls