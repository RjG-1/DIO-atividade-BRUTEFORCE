# DIO-atividade-BRUTEFORCE
Atividade da DIO sobre brute force
# Documentação — Simulação de Ataques de Força Bruta com Kali Linux e Medusa

## 1. Conhecimentos adquiridos

Durante o desenvolvimento do laboratório, aprendi como funcionam os ataques de força bruta e suas principais variações:

- **Brute Force tradicional:** consiste em testar diversas combinações de senhas contra uma conta até encontrar uma credencial válida.
- **Dictionary Attack:** utiliza uma lista de senhas previamente conhecidas ou comuns para tentar identificar uma senha válida.
- **Password Spraying:** utiliza uma mesma senha em diferentes contas de usuário, procurando identificar contas que utilizam credenciais previsíveis.
- **Credential Stuffing:** utiliza combinações de usuários e senhas que foram expostas em vazamentos anteriores para verificar se foram reutilizadas em outros serviços.

Também aprendi que esses ataques podem ser realizados contra diferentes serviços, como FTP, SMB e aplicações web.

## 2. Ferramentas utilizadas

Durante o laboratório, foram estudadas e utilizadas as seguintes ferramentas:

- **Kali Linux:** sistema operacional utilizado para executar as ferramentas de auditoria.
- **Medusa:** ferramenta utilizada para estudar e realizar testes automatizados de autenticação.
- **VirtualBox:** utilizado para criar e executar as máquinas virtuais.
- **Metasploitable 2:** ambiente vulnerável utilizado para estudar serviços de rede.
- **DVWA:** aplicação web utilizada para estudar vulnerabilidades em formulários de autenticação.
- **Nmap:** utilizado para identificar serviços e portas disponíveis no ambiente de laboratório.

## 3. Preparação do ambiente

Inicialmente, configurei o ambiente virtual utilizando o VirtualBox, separando a máquina de auditoria da máquina utilizada nos testes.

O ambiente foi organizado da seguinte maneira:

- Kali Linux: máquina utilizada para executar as ferramentas.
- Metasploitable 2: máquina utilizada para estudar serviços vulneráveis.
- DVWA: aplicação utilizada para estudar autenticação web.

Foi configurada uma rede virtual isolada para permitir a comunicação entre os ambientes sem expor os serviços vulneráveis à rede externa.

Também foram estudados comandos básicos do Linux para verificar a conectividade e identificar os serviços disponíveis.

Exemplos de comandos utilizados:

```bash
ip addr
```

Utilizado para visualizar os endereços IP das interfaces de rede.

```bash
ping IP_DA_MAQUINA
```

Utilizado para verificar a comunicação entre as máquinas virtuais.

```bash
nmap -sV IP_DA_MAQUINA
```

Utilizado para identificar serviços e suas versões no ambiente autorizado.

## 4. Preparação e utilização do Medusa

Após configurar o ambiente, estudei a ferramenta Medusa e suas funcionalidades.

Para verificar se a ferramenta estava instalada:

```bash
medusa -h
```

Para visualizar os módulos disponíveis:

```bash
medusa -d
```

Também utilizei a consulta de opções dos módulos para identificar quais protocolos eram suportados:

```bash
medusa -M ftp -q
```

```bash
medusa -M smbnt -q
```

Durante essa etapa, aprendi a diferença entre os parâmetros utilizados pela ferramenta:

- `-h`: informa o endereço do host.
- `-u`: informa um usuário.
- `-U`: informa um arquivo contendo usuários.
- `-p`: informa uma senha.
- `-P`: informa um arquivo contendo senhas.
- `-M`: seleciona o módulo correspondente ao serviço.
- `-O`: permite salvar informações da execução em um arquivo.
- `-t`: controla a quantidade de autenticações simultâneas.

A estrutura dos parâmetros foi estudada para compreender como o Medusa recebe as informações necessárias para uma auditoria.

## 5. Simulação e estudo de Brute Force em FTP

Nesta etapa, estudei o funcionamento da autenticação FTP e como tentativas automatizadas podem ser utilizadas para identificar senhas fracas.

O objetivo foi compreender como o Medusa interage com o serviço FTP e como os resultados de autenticação podem ser analisados.

Para a documentação da simulação, foi utilizada a seguinte estrutura de comando, restrita ao endereço da máquina virtual de laboratório e a uma pequena lista de credenciais fictícias:

```bash
medusa -h IP_DO_LABORATORIO -u USUARIO_DE_TESTE -P wordlist.txt -M ftp -t 1 -O resultado-ftp.txt
```

O comando representa uma auditoria controlada de autenticação FTP.

Durante essa atividade, aprendi:

- Como funciona a autenticação FTP.
- Como o Medusa utiliza módulos específicos para cada serviço.
- Como funciona a utilização de wordlists.
- Como interpretar respostas de autenticação.
- Como identificar os riscos de senhas fracas.
- Como registrar os resultados de uma auditoria.

Após a atividade, os resultados devem ser registrados e comparados com as configurações de segurança do serviço.

## 6. Simulação de autenticação em aplicação web com DVWA

Nesta etapa, utilizei o DVWA para estudar vulnerabilidades relacionadas a formulários de login.

Aprendi como funcionam as requisições HTTP e como os dados de autenticação são enviados entre o navegador e o servidor.

Também estudei como aplicações sem mecanismos de proteção adequados podem estar sujeitas a tentativas automatizadas.

Para verificar a disponibilidade da aplicação, utilizei:

```bash
curl -I http://IP_DO_LABORATORIO/dvwa/
```

Também analisei as requisições realizadas pelo formulário utilizando as ferramentas de desenvolvedor do navegador.

Durante essa atividade, foram estudados:

- Funcionamento de formulários de autenticação.
- Requisições HTTP GET e POST.
- Envio de usuário e senha.
- Respostas do servidor.
- Diferenças entre níveis de segurança do DVWA.
- Mecanismos de proteção contra tentativas repetidas.

O Medusa possui um módulo específico chamado `web-form`, destinado à auditoria de formulários web. Sua configuração depende dos parâmetros do formulário e da resposta apresentada quando uma autenticação falha.

Para identificar as opções disponíveis no ambiente:

```bash
medusa -M web-form -q
```

A análise do formulário é importante para documentar corretamente os parâmetros e diferenciar uma autenticação válida de uma tentativa malsucedida.

## 7. Estudo de Password Spraying em SMB

Nesta etapa, estudei o funcionamento do protocolo SMB e os riscos relacionados à utilização de senhas previsíveis em diferentes contas.

Também aprendi a diferença entre Brute Force tradicional e Password Spraying.

Enquanto o Brute Force tradicional testa várias senhas contra uma conta, o Password Spraying utiliza uma senha comum para avaliar diferentes contas.

Para identificar os serviços SMB disponíveis no ambiente de laboratório, utilizei:

```bash
nmap -sV -p 139,445 IP_DO_LABORATORIO
```

Também estudei a utilização do módulo SMBNT do Medusa:

```bash
medusa -M smbnt -q
```

Durante essa etapa, foram analisados os conceitos de:

- Autenticação SMB.
- Compartilhamento de arquivos em rede.
- Enumeração de usuários.
- Password Spraying.
- Políticas de senhas.
- Monitoramento de autenticações.
- Riscos relacionados a credenciais previsíveis.

A simulação foi documentada considerando contas fictícias e um ambiente de laboratório autorizado, sem utilizar credenciais de terceiros.

## 8. Criação e utilização de wordlists

Durante o projeto, aprendi como funcionam as wordlists e sua importância nas auditorias de autenticação.

Criei uma pequena lista de senhas fictícias para compreender como ferramentas de auditoria organizam e interpretam diferentes possibilidades de credenciais.

Exemplo de conteúdo:

```text
senha123
teste123
admin123
laboratorio
```

Também aprendi que listas de senhas comuns podem demonstrar por que a utilização de credenciais previsíveis representa um risco para a segurança dos sistemas.

## 9. Análise dos resultados

Após estudar os diferentes cenários, compreendi a importância de analisar os resultados apresentados pelas ferramentas.

Durante uma auditoria, é necessário observar:

- Se o serviço está disponível.
- Se a autenticação está funcionando corretamente.
- Se existem limitações de tentativas.
- Se o sistema registra tentativas malsucedidas.
- Se existem mecanismos de bloqueio.
- Se as configurações de segurança são adequadas.

Os resultados específicos devem ser preenchidos conforme as evidências obtidas durante as simulações.

## 10. Medidas de prevenção aprendidas

Após estudar os ataques, também aprendi algumas medidas utilizadas para proteger sistemas contra tentativas automatizadas de autenticação:

- Utilização de senhas fortes e exclusivas.
- Implementação de autenticação multifator (MFA).
- Limitação de tentativas de login.
- Monitoramento de logs de autenticação.
- Identificação de comportamentos suspeitos.
- Bloqueio ou atraso progressivo após tentativas malsucedidas.
- Atualização dos serviços e sistemas.
- Restrição de permissões de usuários.
- Desativação de protocolos inseguros.

## 11. Conclusão

Com o desenvolvimento deste laboratório, aprendi como funcionam diferentes variações de ataques de força bruta e como ferramentas como o Medusa podem ser utilizadas em auditorias de autenticação.

Também adquiri conhecimentos sobre os protocolos FTP e SMB, autenticação em aplicações web, utilização de wordlists e identificação de serviços por meio do Nmap.

A prática permitiu compreender que a segurança de um sistema não depende apenas da utilização de senhas, mas também de mecanismos de proteção, monitoramento e controle de acesso.

Por fim, aprendi a importância de documentar testes, interpretar resultados e propor medidas de mitigação, conhecimentos importantes para atuar na área de segurança da informação, especialmente em atividades relacionadas ao Blue Team e SOC.

**Projeto desenvolvido para fins educacionais — DIO.**
