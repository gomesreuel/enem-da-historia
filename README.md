# ENEM da História

![ENEM da História](icons/icon-512.png)

**Trilha gamificada com 300 questões de História no estilo ENEM, para alunos do Ensino Médio.**

ENEM da História é um jogo web gratuito para revisar conteúdos de História (Ciências Humanas): 3 séries × 5 fases × 20 questões, com XP, moedas, sequência de acertos, vidas, conquistas e mapa de trilha. Ao concluir as 100 questões da série, o resultado do aluno é enviado ao(à) professor(a) via Google Forms, sem servidor próprio.

As fases seguem a distribuição sugerida pelo livro *Do Seu Jeito – História* (PNLD 2026, volume único): 1º ano — Introdução e Unidades 1 a 3; 2º ano — Unidades 4 a 6; 3º ano — Unidades 7 a 9. As questões são inéditas, elaboradas a partir dos temas do livro.

Acesse: https://gomesreuel.github.io/enem-da-historia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25165039.svg)](https://doi.org/10.5281/zenodo.25165039)

## Instalar no celular, tablet ou computador

O ENEM da História funciona como app (PWA): abre em tela cheia, tem ícone próprio e funciona sem internet depois da primeira visita.

- **Android (Chrome):** abra o site e toque em **Instalar o app**, ou no menu ⋮ → **Instalar app**.
- **iPhone e iPad (Safari):** toque em **Compartilhar** → **Adicionar à Tela de Início**.
- **Computador (Chrome/Edge):** clique no ícone de instalação (⊕) na barra de endereço.
- Se o link foi aberto no WhatsApp ou no Instagram, abra-o primeiro no navegador.

## O que o app faz

- 300 questões inéditas de História, todas diferentes, em 15 fases, com texto-base, fonte, comando, 5 alternativas, dica e comentário.
- Gabarito equilibrado: em cada fase, 4 questões têm resposta em cada letra (A a E).
- Progresso, XP, moedas, vidas e conquistas salvos no navegador do aluno (sem login).
- Modo livre (vidas infinitas) e modo normal com vidas limitadas.
- Nota da série (cada acerto = 0,1; máximo 10,0) enviada ao(à) professor(a), com a nota de cada fase.

## Tecnologia

Aplicativo 100% client-side (HTML, Tailwind CSS e JavaScript puro). Os dados dos alunos ficam no navegador (localStorage), e o envio de resultados usa o Google Forms.

## Como citar

Consulte o arquivo [`CITATION.cff`](CITATION.cff).
