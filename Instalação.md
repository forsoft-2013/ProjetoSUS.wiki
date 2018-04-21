# Instalação

### Requisitos

- Apache2
- MySQL
- PHP >= 7.1
    - php-curl
    - php-mysql
    - php-mbstring
    - php-xml
    - php-json
    - php-common
- GIT
- Node e NPM
- Composer

## Ubuntu/Debian

### Preparando ambiente

```bash
#!/bin/bash

# Checar se a distro é debian para incluir um repositório php e mysql-server mais atualizado
version=$(cat /proc/version)
if [[ $version = *"debian"* ]]; then
  sudo apt-get install apt-transport-https lsb-release ca-certificates
  sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
  echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list

  echo -e "deb http://repo.mysql.com/apt/debian/ stretch mysql-5.7\ndeb-src http://repo.mysql.com/apt/debian/ stretch mysql-5.7" > /etc/apt/sources.list.d/mysql.list
  wget -O /tmp/RPM-GPG-KEY-mysql https://repo.mysql.com/RPM-GPG-KEY-mysql --no-check-certificate
  apt-key add /tmp/RPM-GPG-KEY-mysql
fi

# Atualizar repositórios e aplicativos
sudo apt update && sudo apt upgrade

# Instalar dependências
sudo apt install curl git apache2 mysql-server php php-mysql php-mbstring php-xml php-curl php-common php-json php-cli --yes

## Instalação do Node e do NPM
# Obtendo a versão do Node mais recente
NODE_VERSION=$(curl 'https://nodejs.org/download/release/index.tab' --silent | awk 'NR==2 {print $1}')
FILE_NAME="node-${NODE_VERSION}-linux-x64"

# Baixando e extraindo o Node
wget "https://nodejs.org/dist/latest/${FILE_NAME}.tar.gz"
tar xvf "${FILE_NAME}.tar.gz"
cd "${FILE_NAME}/bin"

# Instalando Node e NPM
sudo mv node /usr/bin/
sudo ./npm i -g npm

# Excluindo arquivos de instalação
cd ../../
sudo rm -rf "${FILE_NAME}"
sudo rm "${FILE_NAME}.tar.gz"

## Instalação do composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer

echo -e "\n\nO ambiente está preparado!"
```

### Instalando o projeto

```bash
#!/bin/bash

# Checando se a chave ssh já foi gerada
SSHKEY=$(ssh-add -L)
if [[ ! $SSHKEY = "ssh-rsa"* ]]; then
  ssh-keygen
fi


# Clonando o repositório
git clone git@github.com:forsoft-2013/ProjetoSUS.git ProjetoSUS

cd ProjetoSUS

# Instalando dependências do PHP
composer install

# Permissão em storage e bootstrap/cache
sudo chmod 777 -R storage bootstrap/cache

# Instalando dependências do JavaScript
npm i

# Criando arquivo de configuração
cp .env.example .env

# Gerando chave de aplicação
php artisan key:generate

# Abrindo o arquivo .env para ser configurado
nano .env

echo -e "\n\nProjeto configurado com sucesso!"
echo -e "\nPara testar rode os seguintes comandos:"
echo -e "\n> cd ProjetoSUS"
echo -e "\n> php artisan serve"
echo -e "\n\nAcesse pelo Endereço: http://localhost:8000"
```