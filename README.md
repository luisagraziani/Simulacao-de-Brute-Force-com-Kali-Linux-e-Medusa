# Simulacao-de-Brute-Force-com-Kali-Linux-e-Medusa
Laboratório prático do curso de cybersegurança da DIO em parceria com o Santander Open Academy.

# Desafio: Brute Force utilizando Kali Linux e Medusa

## Sobre o desafio
Em vez de atacar o alvo sugerido (Metasploitable2) com os serviços originais (FTP, formulário web, SMB), optei por montar meu próprio servidor Ubuntu como alvo e focar o ataque de Brute Force no serviço SSH, testando também o impacto de uma medida de defesa real.

OBS: Todos os testes foram realizados em ambiente de laboratório isolado (rede host-only, máquinas virtuais próprias), apenas para fins educacionais.


OBS²: Sei que, por se tratar de VMs locais, não seria necessário censurar os IPs e outras informações sensíveis nos prints. Ainda assim, optei por fazer isso para manter o hábito de tratar esse tipo de dado como sensível, independente do contexto.

## Ambiente de teste
- **Atacante:** Kali Linux + Medusa
- **Alvo:** Servidor Ubuntu criado por mim, com SSH ativo.
- **Rede:** host-only, VirtualBox
- **Ferramentas:** Medusa e Fail2ban
  
**Passo a passo:**
# 1. Configurando o SSH:
Utilizei o comando **sudo apt install openssh-server** no server Ubuntu para verificar se o SSH já estava instalado. Feito isso:


**sudo systemctl enable --now ssh** para iniciar o serviço.


**sudo systemctl status ssh** para verificar se o serviço estava ativo.


![Configurando o SSH](images/config-ssh.jpg)

## 2. Criando os usuários e as senhas
Para este cenário fictício, simulei o sistema de uma pequena empresa com 5 funcionários. No server Ubuntu criado, adicionei 5 usuários e forneci uma senha para cada. Desses 5, 2 possuíam nomes de usuário e senhas muito comuns. Para os outros 3, adicionei senhas fortes e nomes de usuário mais atípicos.


## 3. Criando as wordlists no Kali
Agora, vamos utilizar a outra VM com Kali Linux para criar as wordlists e realizar o ataque. Para isso, por se tratar de uma simulação demonstrativa, é possível apenas criar uma lista contendo os logins/senha corretos. Porém, para adicionar um toque de realidade ao desafio, pesquisei pelas senhas mais comuns no Brasil, encontrei um ranking da NordPass (https://nordpass.com/most-common-passwords-list/) e utilizei-o para montar a wordlist de senhas.
Para os nomes de usuário, utilizei palavras curtas e simples, comumente vistas em ambientes corporativos.

Aqui, há diversas formas possíveis de criação das listas. Nas aulas teóricas, foi ensinado o comando **echo -e "user01\nuser02\nuser03" > users.txt**


Pessoalmente, optei por usar o nano, por achar mais simples e viável quando o arquivo possui muitas linhas. Então, executei os comandos:


**nano users.txt** - Digitei 10 nomes de usuários comuns (Em um cenário real, usaríamos mais. Por se tratar de uma pequena demonstração, limitei a 10).


**nano passwords.txt** - Digitei 10 senhas comuns baseando-me no ranking da Nordpass.


## 4. Executando o ataque
Para executar o ataque, utilizei o comando: **medusa -h {ip alvo} -U users.txt -P passwords.txt -M ssh -t 6**


O resultado: account found nos dois usuários com a senha fraca:
![Account found1](images/account-found.jpg)
![Account found2](images/account-found2.jpg)

Também foi possível observar as tentativas de login bem sucedidas nos logs do server Ubuntu com o comando **sudo tail -f /var/log/auth.log**:
![Logs server](images/logs-ubuntu.jpg)

## 5. Utilizando o fail2ban
Para tentar mitigar meu próprio ataque, implementei o fail2ban no server Ubuntu para testar se a mesma tentativa de Brute Force funcionaria.
Criei um arquivo para configuração local com **sudo nano /etc/fail2ban/jail.local** e utilizei os seguintes valores de teste:
![Configuracoes fail2ban](images/fail2ban-config.jpg)

Executando exatamente o mesmo comando de ataque utilizado anteriormente, começa a aparecer uma mensagem de "failed to connect". ![Falha de conexão](images/fail-port22.jpg).


Nos logs do server Ubuntu, conseguimos ver o filtro do fail2ban em ação:  ![Logs filtro fail2ban](images/fail2filter.jpg)

O que mostra que, nesse cenário simulado, o fail2ban obteve êxito em proteger o server de um ataque de Brute Force e banir o IP do atacante.


## 6. Limitações

Vale clarificar que essa experiência se trata apenas de um pequeno laboratório prático para demonstração, e por isso possui algumas limitações. 


- O teste foi feito em um ambiente totalmente isolado (rede host-only, VMs próprias), que não reproduz a complexidade de uma rede real com firewall, IDS/IPS e segmentação.
- O Fail2ban foi configurado com tempos reduzidos (bantime e findtime curtos) para acelerar a demonstração.
- O ataque partiu de um único IP de origem. Um atacante real poderia distribuir as tentativas entre várias máquinas ou usar um proxy/VPN para trocar de IP, contornando o bloqueio do Fail2ban, que age só por IP.
- Foi testado apenas um vetor de ataque (SSH) e uma única camada de defesa. Outras medidas (autenticação por chave SSH em vez de senha, 2FA, mudança da porta padrão, allowlist de IPs) não foram utilizadas neste cenário.
- O teste foi pontual e de curto prazo, sem avaliar o Fail2ban sob uso prolongado ou tráfego legítimo concorrente, cenário em que falsos positivos (bloquear um usuário legítimo que errou a senha algumas vezes) também são um risco a considerar.




## Conclusão

Essa experiência me mostrou, na prática, como um ataque de Brute Force funciona e a importância de se utilizar senhas fortes e adicionar camadas extras de segurança em qualquer serviço aparentemente inofensivo. Ao configurar o Fail2ban, foi possível observar diretamente o antes e o depois da adição de uma medida de segurança. Com a ferramenta ativa, o mesmo ataque foi interrompido já na terceira tentativa, o que deixou claro como uma medida simples de defesa (bloqueio automático de IP após poucas falhas) já dificulta um ataque desse tipo. A criação do meu próprio servidor para ataque/defesa também ajudou a compreender os dois lados de uma invasão.


## Referências
- https://www.dio.me/en
- https://nordpass.com/most-common-passwords-list/
