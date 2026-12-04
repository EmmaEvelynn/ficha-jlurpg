# Ficha de Herói – JLURPG

Gerador de fichas de personagem para o RPG **Justice League Unlimited: The Roleplaying Game (JLURPG)**.
Não oficial, feito por fã. Funciona 100% no navegador: um único arquivo `index.html`, sem instalação.

## Recursos
- Várias fichas salvas no navegador, com backup por código (copiar e colar)
- Cálculo automático de PAX, Determinação, Defesa, Iniciativa, Ataque, Dano e RD, com bônus de poderes, traços, armaduras, origens e artefatos
- Registro de PAX ganhos por Edição, Pontos de Roteiro e Dado de Crise
- Abas: Personagem, Combate, Defesa, Habilidades, Inventário e Notas
- Resumos de regras (testes, combate, ações, Status, Resgate, Interlúdio)
- **Homebrews**: poderes, habilidades e itens próprios, com bônus automáticos em atributos, Defesa, RD, Iniciativa, Determinação, Ataque e Dano
- **Foto do personagem**: um espaço no cabeçalho; ao clicar, abre uma janela para enviar arquivo ou usar link da internet (aparece também na ficha em PDF)
- Modo claro e escuro
- **Salvar em PDF**: botão que abre a ficha completa em layout A4 (2 páginas) para salvar como PDF pelo navegador

## Como publicar no GitHub Pages (sem usar linha de comando)
1. No GitHub, clique em **New repository**, dê um nome (ex.: `ficha-jlurpg`) e crie.
2. Clique em **Add file → Upload files** e envie `index.html` e `README.md`. Faça o **Commit**.
3. Vá em **Settings → Pages**. Em *Build and deployment*, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em um ou dois minutos o site fica em `https://SEU-USUARIO.github.io/ficha-jlurpg/`.

## Pela linha de comando (opcional)
```bash
git init
git add index.html README.md
git commit -m "Ficha de Heroi JLURPG"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/ficha-jlurpg.git
git push -u origin main
```

## Importante
- As fichas ficam salvas no **navegador e no endereço (domínio)** onde foram criadas. Ao mudar de endereço, use **Notas → Backup → Gerar código** na ficha antiga e **Carregar código** na nova.
- JLURPG e seu conteúdo pertencem aos respectivos detentores de direitos (DC, Warner Bros. Discovery e D20 Culture). Este projeto contém apenas nomes, custos e resumos próprios, e **não inclui o livro**. Não envie o PDF do livro ao repositório. Para divulgar publicamente, considere pedir autorização aos detentores ou manter o repositório privado.
