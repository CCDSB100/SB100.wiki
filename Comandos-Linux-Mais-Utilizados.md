# 🛠️ Guia de Comandos Linux - Squad 3

Bem-vindo ao repositório de documentação da nossa squad! Este guia foi criado para centralizar e padronizar os comandos Linux mais utilizados no nosso dia a dia, facilitando o suporte, a administração de servidores e a integração de novos membros.

## 📋 Índice

1. [Acesso ao Servidor](#-acesso-ao-servidor)
2. [Gerenciamento de Senhas e Políticas](#-gerenciamento-de-senhas-e-políticas)

## 💻 Acesso ao Servidor

### Conexão Remota via SSH
Utilizado para estabelecer uma sessão segura no servidor da squad.

> [!IMPORTANT]
> O acesso só terá sucesso após entrar na rede do SB100, sendo autorizado pelo administrador.

* **Comando:**
  ```bash
  ssh usuario@10.147.20.52 ou ssh usuario@10.147.20.52
  ```
* **Descrição:** Conecta ao servidor remoto utilizando o usuário no endereço IP especificado.

## 🔑 Gerenciamento de Senhas e Políticas

### 1. Troca de Senha
Usado para atualizar ou definir a senha de um usuário no sistema.

* **Comando:**
  ```bash
  sudo passwd usuario
  ```
* **Descrição:** Solicita uma nova senha para o usuário informado com privilégios administrativos.

### 2. Expirar a Senha Atual
Utilizado para forçar a expiração imediata da senha de um usuário, exigindo a troca no próximo login.

* **Comando:**
  ```bash
  sudo chage -d 0 usuario
  ```
  *(Nota: O comando anterior duplicava a listagem. Para expirar a senha imediatamente, utilizamos o parâmetro `-d 0` para definir a última alteração para o dia zero).*

### 3. Verificar Expiração e Status da Senha
Utilizado para auditar as políticas de expiração e o status atual da conta de um usuário.

* **Comando:**
  ```bash
  sudo chage -l usuario
  ```
* **Descrição:** Exibe detalhes completos sobre a validade da senha, data da última alteração e dias restantes.

### 4. Acessar diretórios
Utilizado para acessar o diretório principal e o das squads.

* **Comando:**
  ```bash
  cd /home/sb100  
  ```
* **Descrição:** Acessa o diretório raiz do SB100.

* **Comando:**
  ```bash
  ls  
  ```
* **Descrição:** Lista todos os arquivos e pastas presente no diretório atual em que está.

## 💡 Contribuição
Encontrou um comando novo que usamos com frequência? Sinta-se à vontade para atualizar esta documentação!