# gitflow-labs

1. Criar uma feature e deixar aberta enquanto não finalizar todos os testes.
``` 
git flow feature start funcao_1
```
2. Quando for testar online, commitar as modificações e criar tag dentro da feature. Como cada "rc" poderá conter funções diferentes, se faz necessário explicitar no comentário qual feature você está trabalhando.
```
 git add .
 git commit -m "funcao 1"
 git tag -a v1.0.1-rc01 -m "feature 1 - pronto para teste"
 git push --tags
```
3. Se precisar parar o desenvolvimento de uma feature e ir para outra, é necessário mudar a branch.
```
git checkout feature/{nome da feature}
```
4. Para finalizar uma feature que foi testada e aprovada para a produção.
```
git flow feature finish funcao_1
git flow release start v1.0.1
git flow release finish v1.0.1
git push --tags
```