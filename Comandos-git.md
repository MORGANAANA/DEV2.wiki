##  Usados Com mais Frequencia
### 1.Sempre antes de iniciar os trabalhos, verifique se seu projeto esta alinhado com a Master:

  GIT STATUS

###  2.Fez alterações? Beleza, para colocá-las no repositório adicionando um arquivo OU vários

          git add nomeDoArquivo  Adiciona um arquivo especifico.

          git add .   Adiciona tudo que tu modificou.

### 3.Agora, deve ser feito o commit.

         git commit -m "mensagem explicando o motivo do commit"

### 4.Atualizando os arquivos com as últimas alterações

           git pull
###  5.baguncei meu repositório, o q eu faço?(desfaz as alterações locais e atualizar com as
últimas versões do servidor)

        git fetch origin
        git reset --hard origin/master

#PARA CRIAR UM BRANCH

### 1.Criando um Branch

     git branch<nome_do_branch>

### 1.2 Caso queira alterar entre diferentes branchs

    git checkout <nome_do_branch>

###  1.3 Merge do branch para a master (dangerZone)

    git checkout master
    git merge nome_branch


###  1.4 Voltar para master (dangerZone)

    git checkout master

### 1.5 Deletar o branch

   git branch -d <nome_do_branch> 













