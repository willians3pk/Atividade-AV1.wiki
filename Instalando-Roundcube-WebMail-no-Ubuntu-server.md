**1ª** **Roundcube** é o servidor de webmail que você usará para gerenciar e-mails em seu servidor, tem uma interface web simples para fazer o trabalho, pode ser personalizado instalando mais módulos e temas. Para fazer o download utilize o seguinte comando.

`$ wget https://github.com/roundcube/roundcubemail/releases/download/1.4.8/roundcubemail-1.4.8.tar.gz`




$ tar -xvf roundcubemail-1.4.8.tar.gz
$ sudo mv roundcubemail-1.4.8 /var/www/html/roundcubemail
$ sudo chown -R www-data:www-data /var/www/html/roundcubemail/
$ sudo chmod 755 -R /var/www/html/roundcubemail/