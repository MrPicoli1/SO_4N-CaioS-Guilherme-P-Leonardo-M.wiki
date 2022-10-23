# Cola de Comandos Importantes

## Git:

* git init ->Cria um novo repositório local
* git config --global user.email "email_do_git"
* git config --global user.name "nome_do_git"
* git clone <caminho_ssh> ->Cria uma copia do repositório remoto no repositório local
* git remote -v ->Pode ser usado para verificar em qual o repositório remoto está sendo trabalhado
* git branch ->Lista todas as branchs do repositório
* git branch -d <nome_da_branch> ->Apaga a branch
* git checkout <nome_da_branch> ->Troca para a branch digitada
* git checkout -b <nome_da_branch> ->Cria uma nova branch e troca para ela
* git pull ->Atualiza a branch local com as alterações da branch origem
* git merge <nome_da_branch> ->Faz um merge de uma branch com a branch ativa
* git status ->Lista todas as mudanças feitas na branch ativa
* git add * ->Adiciona as modificações no stagin
* git commit -m "mensagem_do_commit" ->Faz o commit das alterações
* git push origin <nome_da_branch> ->Faz o push da branch local para o repositório origem
* git reset --hard ->Remove todas as alterações e commits locais

### Git - SSH:

* ssh-keygen -t ed25519 -C "email_do_git"
* eval "$(ssh-agent -s)"
* ssh-add ~/.ssh/id_ed25519
* cat ~/.ssh/id_ed25519.pub
* ssh -T [git@github.com](mailto:git@github.com)

## GCC, C e Novos Arquivos:

* touch nome_arquivo.extensao_arquivo ->Cria um novo arquivo
* mkdir nome_da_pasta ->Cria uma nova pasta
* vi nome_arquivo.extensao_arquivo ->Abre o arquivo no VIM
* gcc nome_arquivo.extensao_arquvio -o nome_arquivo.bin ->Compila o arquivo em um programa
* gcc -g -Wall nome_arquivo.extensao_arquvio -o nome_arquivo.bin -Ipthread ->Compila o arquivo em um programa com Pthreads
* ./nome_arquivo.bin <posiveis_parametros> ->Executa o programa

## AWS

* ssh -i .ssh/labsuser.pem ubuntu@<ip_da_instância> ->Conecta o terminal à instância em execução

## Instalar compilador C++ GCC e Rodar

* sudo apt install g++ ->Instala o compilador de c++
* g++ -o nome_arquivo nome_arquivo.cpp ->Compila o arquivo
* ./main ->Roda o arquivo

### VIM:

* i ->Inicia o modo INSERT para editar o arquivo
* Botão ESC ->Sai do modo INSERT
* :wq ->Escreve/Modifica o arquivo e sai
* :q ->Sai sem salvar