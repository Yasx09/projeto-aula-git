## Como iniciar um projeto no git:
git init --initial-branch=main

## O que é:
é um parametro opcional que informa o git a utilizar a branch inicial sendo a main e não mais a master. O nome é um nome em desuso.

## Branch:
sao ramos de trabalho. Linhas, versoes para sereme implementadas.

## Trabalhando com novos arquivos(Commitando):
1. crie arquivos, ex:
    a. criar arquivo index.js
    b. criar pasta docs e dentro da pasta criar um arquivo aula1.md, aula2.md

2. dados que os arquivos foram apenas criados mas ainda não foram rastreados pelo git. Logo, são identificados como não rastreáveis(Não controlado). Vamos adicionar eles ao rastreio com o comando. 
```sh
git add *
```
3. Finalizando trabalho(parcialmente) local -- 
Uma vez que foram adicionado, estão aptos a serem incluídos em um **commit**

## Comando para commitar:
```
git commit -m 'mensagem do commit'
```

## Segue os trabalhos
git add *
git commit -m 'add mensagem' 

git config --local user.name "Yas"
git config --local user.email "yfs8@aluno.ifal.edu.br"

git config user.name
git config user.email

git push -u origin main