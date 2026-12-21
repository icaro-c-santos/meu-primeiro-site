# Meu primeiro site

Um site bem simples para praticar o fluxo do Git: **branch → commit → push → pull request → merge**.

## Como ver o site

### No ar

O site está publicado na internet pelo GitHub Pages. Para acessar, abra este endereço no computador ou no celular:

**https://icaro-c-santos.github.io/meu-primeiro-site/**

Ele mostra o que está na branch `main` deste repositório. Por isso, a sua mudança só aparece lá **depois do merge** do pull request. A atualização costuma levar alguns minutos; se ainda aparecer a versão antiga, recarregue a página com `Ctrl + F5`.

### No seu computador

Abra o arquivo `index.html` no navegador (dois cliques nele já funciona). Use esta opção para conferir a sua mudança **antes** de abrir o pull request.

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
