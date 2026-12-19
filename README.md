# Captura-de-dados-em-python-curso-Santander-Cyberseguranca
O conteúdo a seguir foi gerado para estudo para o curso Santander - Cibersegurança do Zero a prática.

## Ransomware
Com o script de exemplo, é possível criptografar os arquivos de uma determinada pasta, para isso, sendo primero criada uma chave de criptografia, ela é então lida, e os arquivos da pasta desejada são identificados. 
A partir disso, cada arquivo é enviado para uma função que irá ler os conteúdos do arquivo, criptografá-lo, e então o arquivo original será substituído.
Por fim, será gerado um arquivo texto de exemplo para simular um aviso de que os dados foram criptografados.

Existe tabém o arquivo para fazer o caminho contrário, sendo que ele deverá obter a chave que foi utilizada para criptografar os arquivos, depois lerá os arquivos da pasta escolhida.
Assim, os arquivos serão lidos, descriptografados, e então eles serão substituídos pelos arquivos sem criptografia.

## Keylogger
Nesse arquivo, as teclas digitadas serão lidas, e caso seja uma tecla válida(pois há um tratamento de erros para teclas específicas, para evitar que o programa dê problema), será registrada em uma variável, até que após 60 segundos, essas informações serão enviadas por e-mail.
Para que o programa funcione corretamente, é preciso que ele esteja rodando o tempo todo, usando a extensão .pyw no windows.

## ❓ Formas de prevenção
Para evitar ser afetado por esse tipo de malware, é importante proteger sua rede e dispositivos, seja com antivírus ou firewalls, assim como tomar cuidado com arquivos ou links suspeitos ou utilizar máquinas virtuais em ambiente isolado. Também é possível observar comportamentos estranhos nos seus dispositivos, ou observar se não há processos desconhecidos rodando neles. 
