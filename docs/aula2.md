# Configurar github conectando ao nosso projeto local

## 1. Criar conta e novo repositório no github
    Uma vez que o repositório foi criado, ele sugere os seguintes comandos:

```sh
git remote add origin https://github.com/Yasx09/projeto-aula-git.git
git branch -M main
git push -u origin main
```
dando td certo, o seu repositório a nuvem(github) vai ter seus arquivos atualizados

## Dando errado
### Problema 1 - Repositórios com trabalhos desalinhados
Há trabalhos/arquivos/modificações no repositório remoto e não estão localmente.

Para trazer o trabalho do remoto, execute:

```sh
git pull origin main
```
Ainda assim, podem haver erros **FATAIS.** Que podem ser devido a um desalinhamento das branchs. Ele vai acusar que as branchs estão desalinhadas