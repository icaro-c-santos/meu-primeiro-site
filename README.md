# Meu primeiro site

Um site bem simples para praticar o fluxo do Git: **branch → commit → push → pull request → merge**.

## Como ver o site

Abra o arquivo `index.html` no navegador (dois cliques nele já funciona).

## Como fazer cada tarefa

1. Atualize a main: `git switch main` e `git pull`
2. Crie uma branch: `git switch -c nome-da-tarefa`
3. Faça a mudança e confira no navegador
4. `git add .` e `git commit -m "Descreve o que mudou"`
5. `git push -u origin nome-da-tarefa`
6. Abra o pull request no GitHub e espere o review
7. Depois do merge, volte para o passo 1

## Tarefas

- [ ] **Tarefa 1** (branch `troca-nome`): troque "Seu nome aqui" pelo seu nome no `index.html`.
- [ ] **Tarefa 2** (branch `muda-cor-fundo`): mude a cor de fundo da página no `style.css`.
- [ ] **Tarefa 3** (branch `adiciona-gostos`): adicione pelo menos 3 itens na lista "Coisas que eu gosto".
- [ ] **Tarefa 4** (branch `cria-botao`): crie um botão "Diga olá" que chama a função `dizerOla()`, que já está pronta no `script.js`.
- [ ] **Tarefa 5** (branch `desfaz-cor`): desfaça a Tarefa 2 com `git revert` e abra um PR com o revert.
