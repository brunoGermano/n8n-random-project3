# n8n Custom Node - Gerador de Números Aleatórios 🎲

Bem-vindo a este projeto! O objetivo aqui é criar um conector (nó) personalizado para a fantástica plataforma de automação [n8n](https://n8n.io).

## 🤔 Por que n8n?

No mundo do desenvolvimento, estamos constantemente conectando APIs, movendo dados e criando lógicas complexas. O n8n simplifica tudo isso transformando tarefas de código em fluxos de trabalho visuais e intuitivos. Para um desenvolvedor, isso significa menos tempo escrevendo código repetitivo de integração e mais tempo focando em soluções de alto nível. Automatizar e integrar se torna fácil, rápido e até divertido! 🚀

Este projeto demonstra como estender o poder do n8n, criando uma nova ferramenta para a sua "caixa de ferramentas" de automação: um nó que busca números verdadeiramente aleatórios da API `Random.org`.

## Tecnologias Utilizadas 🛠️

Para rodar este projeto, você precisará ter familiaridade e instalar as seguintes ferramentas:

* **[n8n](https://n8n.io/)**: A plataforma de automação que será instalada localmente.
* **[Node.js (v20+)](https://nodejs.org/en)**: O ambiente de execução para o n8n e nosso nó customizado.
* **[TypeScript](https://www.typescriptlang.org/)**: Para um código mais limpo, seguro e manutenível.
* **[Git](https://git-scm.com/)**: Para controle de versão.

## Pré-requisitos 📋

Antes de começar, garanta que você tenha os seguintes softwares instalados na sua máquina:

1.  **Git**: Para clonar o repositório.
2.  **Node.js**: A forma mais recomendada de instalar é através de um gerenciador de versões.

    * **🐧 Para Ubuntu/Linux e macOS (Recomendado: NVM):**
        ```bash
        # Instala o NVM (Node Version Manager)
        curl -o- [https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh](https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh) | bash
        # Após instalar, feche e reabra o terminal e então execute:
        nvm install 20
        nvm use 20
        ```

    * **🪟 Para Windows (Recomendado: NVM for Windows):**
        Siga o [**guia de instalação do NVM for Windows**](https://github.com/coreybutler/nvm-windows#installation--upgrades) para instalar e depois use os comandos `nvm install 20` e `nvm use 20` no seu terminal (CMD ou PowerShell).

## Como Rodar o Projeto 🏎️

Siga estes passos para configurar e executar o ambiente completo na sua máquina local. Este guia foi criado com foco no **Ubuntu**, mas os comandos `npm` são universais.

### 1. Clone o Repositório

Primeiro, clone este repositório para a sua máquina.

```bash
git clone [https://github.com/brunoGermano/n8n-random-project3.git](https://github.com/brunoGermano/n8n-random-project3.git)
cd n8n-random-project3
```
### 2. Instale as Dependências

Este passo instala todas as bibliotecas necessárias para o nó customizado funcionar.

```bash
npm install
```
### 3. Compile o Nó Customizado

Com as dependências instaladas, compile o código TypeScript para JavaScript, que é o que o n8n irá executar.

```bash
npm run build
```
### 4. Instale o n8n Globalmente
Este comando instala a ferramenta de linha de comando do n8n na sua máquina, permitindo que você o inicie localmente.

```bash
npm install -g n8n@1.85.4
```
### 5. Vincule seu Nó ao n8n (npm link)
Este é o passo mágico que conecta o seu projeto local com a sua instalação do n8n.

```bash
# 1. Cria um "atalho" global para o seu projeto
npm link

# 2. Navega até a pasta de extensões do n8n e coloca o "atalho" lá
mkdir -p ~/.n8n/custom && cd ~/.n8n/custom
npm link n8n-nodes-random
```
### 🪟 ** Dica para usuários Windows**: A pasta de usuário (~/) geralmente corresponde a C:\Users\SeuUsuario. O comando mkdir pode ser substituído por md.

### **Como Testar o Nó** ✅
Com tudo configurado, agora é hora de testar!

**1. Inicie o n8n**:
Execute este comando em qualquer lugar no seu terminal.

```bash
n8n start
```
**2. Acesse o n8n no seu navegador:** http://localhost:5678.

**3 .Configure sua conta de administrador** no primeiro acesso.

4. Clique em "Add workflow" para criar um novo fluxo de trabalho.

5. Clique no ícone + para adicionar um novo nó. Na barra de busca, digite Random.

6. Seu nó customizado deverá aparecer, com o ícone de dado! 🎉

7. Arraste-o para a área de trabalho, preencha os campos "Min" e "Max" e execute o workflow para ver a mágica acontecer.

### **Informações Adicionais** ✨
* **Parar o n8n:** Para parar a instância local do n8n que está rodando, simplesmente volte ao terminal onde você executou n8n start e pressione Ctrl+C.

* **Desenvolvimento Contínuo:** Se você fizer alterações no código do seu nó (Random.node.ts), basta rodar npm run build novamente na pasta do projeto. O npm link garante que o n8n pegue a versão mais recente na próxima vez que for iniciado.
