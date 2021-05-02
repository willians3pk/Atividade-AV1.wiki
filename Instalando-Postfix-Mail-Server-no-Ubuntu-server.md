**1ª** defina um nome pro host dns

`-sudo hostnamectl set-hostname mail.willianalmeida.com`

**2ª** como ja instalamos o apache2, mariadb, php e configuramos esses serviços, o proximo passo é instalar o postfix. Mas se Você não instalou esses serviços, será necessario instala-los.

Use o comando `-sudo apt-get install postfix` para começar a instalação do `postfix`, nas seguintes telas de configuração selecione `Site Internet`.

![ConfigPostfix](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/postfix/postfixconfig.png?raw=true)


Digite o nome do hostname que você escolheu.

![ConfigPostfix](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/postfix/config.png?raw=true)

**3ª** para verificar se o servidor de email está funcionando na porta 25 tente-se conectar usando o seguinte comando `telnet <ipDoServidor> <portaDoServiço>`(utilize o comando em outra maquina que nao seja o proprio servido) o seu terminal ficara mais ou menos igual o imagem abaixo.


![testandoConexao](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/postfix/testantoconexaopostfix.png?raw=true)