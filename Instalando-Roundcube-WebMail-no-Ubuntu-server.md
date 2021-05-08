**1ª** **Roundcube** é o servidor de webmail que você usará para gerenciar e-mails em seu servidor, tem uma interface web simples para fazer o trabalho, pode ser personalizado instalando mais módulos e temas. Para fazer o download utilize o seguinte comando.

`$ wget https://github.com/roundcube/roundcubemail/releases/download/1.4.8/roundcubemail-1.4.8.tar.gz`


![baixarRoundcube](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/baixar%20roundcube.png?raw=true)

**2ª** depois de baixado extrair o arquivo compactado em `.tar` usando os seguintes comandos.

`$ tar -xvf roundcubemail-1.4.8.tar.gz`

![extrairRoundcube](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/extrairroundcube.png?raw=true)


**3ª** Move a pasta que foi extraida para o caminho `/var/www/html/`

`$ sudo mv roundcubemail-1.4.8 /var/www/html/roundcubemail`

![movePasta](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/moverPastaRoudcube.png?raw=true)

**4ª** De as seguintes permissoes a pasta.

`$ sudo chown -R www-data:www-data /var/www/html/roundcubemail/`

![permissoesPasta](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/mudarPermissoesRoudcube.png?raw=true)

`$ sudo chmod 755 -R /var/www/html/roundcubemail/`

![permissoesPasta](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/Captura%20de%20tela%20de%202021-05-01%2000-10-49.png?raw=true)

**5ª** Feito esses passos, será necessário criarmos nosso banco de dados e um usuário pra administrar o banco.

`CREATE DATABASE roundcube DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;`

![createDatabase](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/createdatabase.png?raw=true)

**6ª** crie o usuario e uma senha

`CREATE USER roundcube@localhost IDENTIFIED BY 'senha';`

![usuariosenha](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/criando%20user%20senha.png?raw=true)

**7ª** De previlegios ao usuario do banco de dados roundcube.

`GRANT ALL PRIVILEGES ON roundcube.* TO roundcube@localhost;`

![previlegiosusuario](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/Captura%20de%20tela%20de%202021-05-01%2000-17-37.png?raw=true)

**8ª** Importe as tabelas para o banco de dados que acabamos de criar

`$ sudo mysql roundcube < /var/www/html/roundcubemail/SQL/mysql.initial.sql`

**9ª** Agora vamos criar um host virtual apache para o WebMail Roundcube

`$ sudo nano /etc/apache2/sites-available/roundcube.conf`

Adicione as seguintes configurações nele.

![configuração](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/roundconf.png?raw=true)

**10ª** habilite o host virtual e restart o apache;

`$ sudo a2ensite roundcube.conf`

![habilitar](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/habilitar%20roundcube.png?raw=true)

`$ sudo systemctl reload apache2`

**11ª** Agora você pode acessar o webmail em `https://seuDominio/roundcubemail/installer/.` no meu caso utilizei o endereço ip do servidor. Note que ficou faltando algumas coisa pra ser instalado como o `php-ldap` e o `php-imageagick`

![installando roudcube](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/insttalando%20roudcube.png?raw=true)

**12ª** faça uma pesquisa `apt-cache search php-ldap` e instale o `php-ldap`.

![searchLDAP](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/searchldap.png?raw=true)

`$ sudo apt install php-ldap`

![installando php-ldap](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/install-LDAP.png?raw=true)

Em seguida restarta o apache `systemctl restart apache2.service` e Atualize a pagina do Roundcube, você irá notar que o `LDAP` ficou OK.


![LDAP OK](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/LDAP%20instalado.png?raw=true)

**13ª** No final da pagina ainda está faltando Net_IDNA2, note que ele está `NOT OK`, isso impede de continuamos na instalação.

![semNET_IDNA2](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/semNet_IDNA2.png?raw=true)

**14ª** Clique no Link que ele está sugerindo, para instalar o `NET_IDNA2`, digite no terminal o seguinte comando para começa a instalação,
`sudo pear install NET_IDAN2` 

![NET_IDAN2](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/Net_IDNA2.png?raw=true)

-------------------------------------------------------------------------------------------------------------------------------------------

![install falie](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/failed%20download.png?raw=true)

**15ª** Se por acaso aparece uma menssagem de failed na instalação, pode ser que o seu `pear` esteja desatualizado, então digite o seguinte comando no terminal `sudo pear channel-update pear.php.net`.

![atualizando](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/atualizando%20pear.php.net.png?raw=true)

**16ª** Pronto!! com o pear atualizado continue a instalação do `sudo pear install NET_IDNA2-0.2.0` e restarta o apache `systemctl restart apache2.service`

![install](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/install%20Net_IDNA.png?raw=true)

**17ª** atualiza a pagina e veja que o `NOT OK` do `NET_IDNA2` agora está OK.

![NET_IDAN2](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/roundcube/notokokok.png?raw=true)
