# Fenda em Perigo

Jogo de aventura submarina em HTML, CSS e JavaScript, sem dependências ou etapa de compilação.

## Como jogar

Abra `aventura_fundo_do_mar.html` em um navegador moderno. O progresso é salvo no armazenamento local do navegador.

### Controles

- **A / D** ou **← / →**: mover
- **Espaço** ou **↑**: pular
- **X**: lançar o objeto mais antigo da mochila
- **P**: pausar ou continuar
- Em telas sensíveis ao toque, use os botões exibidos abaixo do jogo.

## Publicar no GitHub

Coloque `README.md` e `aventura_fundo_do_mar.html` na mesma pasta. No terminal, nessa pasta, execute:

```bash
git init
git add README.md aventura_fundo_do_mar.html
git commit -m "Adiciona jogo Fenda em Perigo"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
```

Troque `SEU-USUARIO` e `SEU-REPOSITORIO` pelos dados do seu repositório. Se o repositório já existir e tiver um commit inicial, clone-o primeiro e copie os dois arquivos para a pasta clonada; então rode `git add`, `git commit` e `git push`.

## Observação

O progresso fica salvo no navegador usado para jogar; ele não é sincronizado automaticamente entre dispositivos nem com o GitHub.
