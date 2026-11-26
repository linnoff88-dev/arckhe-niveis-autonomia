ï»¿# NêÂ­veis de autonomia

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![NêÂ­veis de autonomia](guia/assets/banner.jpg)](https://inematds.github.io/niveis-autonomia/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Kit para medir quanta liberdade vocêÂª deu êÂ  IA em cada tarefa, na escada **AL1 a AL5**: do AL1 (vocêÂª faz sozinho) ao AL5 (a IA roda sozinha, com horêÂ¡rio, regra e alarme). êâ° a mesma escada do kit [nivel-ia](https://inematds.github.io/nivel-ia/guia/); este aqui olha a liberdade: modo de permissêÂ£o, o que a IA mexeu fora da mêÂ¡quina e onde precisa existir o gatilho de chamar humano. Serve para quem usa IA no trabalho e quer saber o que ainda faz na mêÂ£o e o que jêÂ¡ pode entregar. VocêÂª comeêÂ§a com uma ficha de papel; quem usa o Claude Code liga um registro automêÂ¡tico que lêÂª as prêÂ³prias sessêÂµes, classifica cada uma e anota toda conexêÂ£o usada. Precisa de Python 3 e, para o registro automêÂ¡tico, de histêÂ³rico do Claude Code.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/niveis-autonomia/guia/**

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/watch?v=IBnQDJF2eXw

## A escada AL1 a AL5

| Degrau | Nome | A IA faz | VocêÂª faz |
|---|---|---|---|
| AL1 | VocêÂª faz sozinho | Nada | Tudo |
| AL2 | A IA ajuda | Responde e sugere | Decide e executa |
| AL3 | A IA colabora | Trabalha junto, passo a passo | Conduz cada passo |
| AL4 | A IA conduz, vocêÂª revisa | Prepara tudo | Confere antes de sair |
| AL5 | A IA roda sozinha | Roda o processo com horêÂ¡rio, regra e alarme | LêÂª o resumo e atende a exceêÂ§êÂ£o |

**AL5 tem gatilho de chamar humano?** Tem, e precisa ter: o alarme chama vocêÂª quando a tarefa sai da regra. O relatêÂ³rio lista as sessêÂµes AL5 que mexeram fora da mêÂ¡quina (publicaram, enviaram, subiram) para vocêÂª conferir se cada uma tem regra, teto e alarme.

Detalhe e critêÂ©rios em [NIVEIS.md](NIVEIS.md).

## O processo, do inêÂ­cio ao fim

1. ê°Å¸Â§Â  **Entender a escada** (10 min): leia [NIVEIS.md](NIVEIS.md) ou o guia.
2. ê°Å¸Â§Â  **Imprimir a ficha**: `kit/ficha-papel.html` (tambêÂ©m `.en.html` e `.es.html`), A4 deitado.
3. ê°Å¸Â§Â  **Anotar por 5 dias**: uma linha por tarefa (data, tarefa, degrau AL1 a AL5, conexêÂ£o, corrigi?, erro grave?).
4. ê°Å¸Â§Â  **Fechar a sexta (5 min)**: roteiro em [kit/ficha-papel.md](kit/ficha-papel.md).
5. ê¢Å¡â¢ê¯Â¸Â **Varrer os registros**: `python3 medir/autonomia.py varrer --desde AAAA-MM-DD`.
6. ê¢Å¡â¢ê¯Â¸Â **Ver o relatêÂ³rio**: `python3 medir/autonomia.py relatorio` (degraus por semana, tarefas repetidas, AL5 que mexeu fora da mêÂ¡quina).
7. ê¢Å¡â¢ê¯Â¸Â **Listar as conexêÂµes**: `python3 medir/autonomia.py conexoes` e `inventario`.
8. ê¢Å¡â¢ê¯Â¸Â **Deixar rodando**: `sh systemd/instalar.sh` (timer diêÂ¡rio êÂ s 06:10, grava `registro/ultimo-relatorio.md`).
9. ê°Å¸Â§Â  **Conferir o gatilho de chamar humano**: cada linha de "AL5 que mexeu fora da mêÂ¡quina" precisa de regra, teto e alarme.
10. ê°Å¸Â§Â  **Subir uma tarefa um degrau**: a mais repetida e mais segura, pelo critêÂ©rio do [NIVEIS.md](NIVEIS.md); medir de novo na semana seguinte.
11. ê°Å¸Â§Â  **Descer quando errar**: 1 erro grave ou 3 correêÂ§êÂµes grandes nas êÂºltimas 10 vezes ê¢â â volta um degrau. Tarefa crêÂ­tica para no AL4.

ê°Å¸Â§Â  sessêÂ£o com a pessoa êÂ· ê¢Å¡â¢ê¯Â¸Â script ou timer.

## Testes

```bash
python3 -I -m unittest discover -s tests
```

## Privacidade

Tudo roda local, sem chamar API. O registro fica em `registro/` (fora do git). O inventêÂ¡rio lista sêÂ³ nomes, nunca chaves nem endereêÂ§os. O arquivo `exemplo/` traz sêÂ³ nêÂºmeros agregados.

## Limites

NêÂ£o vêÂª se vocêÂª aprovou no prompt (sêÂ³ o modo de permissêÂ£o); chamadas de API dentro de scripts aparecem como `bash:python3`; nêÂ£o lêÂª o Codex (o [nivel-ia](https://inematds.github.io/nivel-ia/guia/) lêÂª); AL1 sêÂ³ existe na ficha; o degrau mede liberdade, nêÂ£o acerto.

---
Parte do [INEMA.CLUB](https://inema.club). ConteêÂºdo aberto e gratuito.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>