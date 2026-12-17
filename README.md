# Projeto: Simulação de ataques de força bruta com Medusa.

Repositório para a conclusão da atividade prática de brute force em senhas utilizando medusa e Kali do bootcamp de cibersegurança na plataforma da DIO.

---

## 1. Laboratório utilizado
Criação de uma rede interna (host-only) no VirtualBox entre as máquinas Kali Linux e Metaspoitable 2.

1. Kali Linux será a máquina estrela da atividade, é nela onde se encontra diversas ferramentas instaladas previamente para atividades de pentest.

2. O Metaspoitable 2 é uma máquina virtual com vulnerabilidades propositais com o objetivo de testar invasões e ferramentas.

3. A rede interna do tipo host-only é essencial por se tratar de uma rede privada e   isolada, sem acesso à internet.

---

## 2. Cenários de ataque
Antes de tudo, é necessário fazer uma verificação essencial: pingar.
Ao configurar na VB a rede interna entre as máquinas e mantê-las rodando, deve-se abrir o terminal no Kali e utilizar o comando:
`ping -c 4 [IP do Metaspoitable]`
Caso os pacotes sejam recebidos, está feita a  comunicação.

2.1 FTP (porta 21)
**Objetivo:** Demonstrar como serviços legados aceitam múltiplas tentativas de login sem bloqueio.

**Reconhecimento:** Deve verificar se a porta 21/tcp está aberta no alvo: `nmap -sV -p 21 [IP alvo]`

**Comando de exemplo no medusa:** `medusa -h [IP alvo] -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 5`

**Validação:** O medusa retornará o usuário e senha corretos aceitos pelo servidor e uma mensagem de sucesso.

**Mitigação:** Desativar o FTP e utilizar o FTPS, aplicar rate limiting, bloquear por firewall e usar credenciais fortes.


2.2 Formulário web
**Objetivo:** Demonstrar um ataque a um formulário web inseguro.

**Reconhecimento:** Mapear o formulário no navegador com inspecionar/devtools, identificando: URL, nomes dos parâmetros e mensagem de falha.

**Comando de exemplo no medusa:** `medusa -h [IP alvo] -U admin -P wordlists/passwords.txt -M web-form -m FORM:"/dvwa/login.php^username=^USER^&password=^PASS^&Login=Login^F:incorrect"`

**Ponto de atenção:** Em níveis mais elevados de segurança do DVWA, entram totens anti-CSRF, que é um valor dinâmico por requisição, isso quebra a tentativa de ataques que não capturam o token a cada POST.

**Validação:** A linha que não apresentar a mensagem de erro, será a bem sucedida, levando em conta o comando utilizado.

**Mitigação**: Rate limiting por IP e por conta, bloqueio temporário, CAPTCHA após falhas, MFA e tokens anti-CSRF.


2.3 SMB (porta 445) e password spraying
**Objetivo:** Demonstrar que, principalmente em ambientes corporativos, o password spraying (testar poucas senhas comuns em vários usuários) é uma tática muito eficiente e mais silenciosa, comparada ao brute force tradicional.

**Reconhecimento:** Conferir se a porta 445/tcp está aberta e fazer enumeração de usuários (identificando nomes válidos).

**Comando de exemplo no medusa:** `medusa -h [IP alvo] -U wordlists/users.txt -p "SenhaComum123" -M smbnt`

**Mitigação:** Política de bloqueio de conta inteligente, bloqueio de senhas comuns ou vazadas, monitoramento de eventos, MFA e restrição de exposição do SMB.

---

## Referências

- https://www.kali.org/
- https://github.com/jmk-foofus/medusa
- https://github.com/digininja/DVWA
- https://nmap.org/docs.html


