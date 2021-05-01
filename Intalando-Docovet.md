**1ª** Pronto agora que sabemos que nosso servidor de e-mail está funcionando iremos baixar o dovecot

`-sudo apt-get install dovecot-imapd dovecot-pop3d`

**2ª** Restarta o serviço dovecot

`sudo systemctl restart dovecot`

**3ª** verifique o status do dovecot.

`sudo systemctl status dovecot.service`

![StatusDocovet](https://github.com/willians3pk/Atividade-AV1/blob/main/imagens/docovet/status_dovecot.png?raw=true)