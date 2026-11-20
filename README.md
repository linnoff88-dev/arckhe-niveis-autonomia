# NÃ­veis de autonomia

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![NÃ­veis de autonomia](guia/assets/banner.jpg)](https://inematds.github.io/niveis-autonomia/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

Kit para medir quanta liberdade vocÃª deu Ã  IA em cada tarefa, na escada **AL1 a AL5**: do AL1 (vocÃª faz sozinho) ao AL5 (a IA roda sozinha, com horÃ¡rio, regra e alarme). Ã‰ a mesma escada do kit [nivel-ia](https://inematds.github.io/nivel-ia/guia/); este aqui olha a liberdade: modo de permissÃ£o, o que a IA mexeu fora da mÃ¡quina e onde precisa existir o gatilho de chamar humano. Serve para quem usa IA no trabalho e quer saber o que ainda faz na mÃ£o e o que jÃ¡ pode entregar. VocÃª comeÃ§a com uma ficha de papel; quem usa o Claude Code liga um registro automÃ¡tico que lÃª as prÃ³prias sessÃµes, classifica cada uma e anota toda conexÃ£o usada. Precisa de Python 3 e, para o registro automÃ¡tico, de histÃ³rico do Claude Code.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/niveis-autonomia/guia/**

ðŸŽ¬ VÃ­deo: https://www.youtube.com/watch?v=IBnQDJF2eXw

## A escada AL1 a AL5

| Degrau | Nome | A IA faz | VocÃª faz |
|---|---|---|---|
| AL1 | VocÃª faz sozinho | Nada | Tudo |
| AL2 | A IA ajuda | Responde e sugere | Decide e executa |
| AL3 | A IA colabora | Trabalha junto, passo a passo | Conduz cada passo |
| AL4 | A IA conduz, vocÃª revisa | Prepara tudo | Confere antes de sair |
| AL5 | A IA roda sozinha | Roda o processo com horÃ¡rio, regra e alarme | LÃª o resumo e atende a exceÃ§Ã£o |

**AL5 tem gatilho de chamar humano?** Tem, e precisa ter: o alarme chama vocÃª quando a tarefa sai da regra. O relatÃ³rio lista as sessÃµes AL5 que mexeram fora da mÃ¡quina (publicaram, enviaram, subiram) para vocÃª conferir se cada uma tem regra, teto e alarme.

Detalhe e critÃ©rios em [NIVEIS.md](NIVEIS.md).

## O processo, do inÃ­cio ao fim

1. ðŸ§  **Entender a escada** (10 min): leia [NIVEIS.md](NIVEIS.md) ou o guia.
2. ðŸ§  **Imprimir a ficha**: `kit/ficha-papel.html` (tambÃ©m `.en.html` e `.es.html`), A4 deitado.
3. ðŸ§  **Anotar por 5 dias**: uma linha por tarefa (data, tarefa, degrau AL1 a AL5, conexÃ£o, corrigi?, erro grave?).
4. ðŸ§  **Fechar a sexta (5 min)**: roteiro em [kit/ficha-papel.md](kit/ficha-papel.md).
5. âš™ï¸ **Varrer os registros**: `python3 medir/autonomia.py varrer --desde AAAA-MM-DD`.
6. âš™ï¸ **Ver o relatÃ³rio**: `python3 medir/autonomia.py relatorio` (degraus por semana, tarefas repetidas, AL5 que mexeu fora da mÃ¡quina).
7. âš™ï¸ **Listar as conexÃµes**: `python3 medir/autonomia.py conexoes` e `inventario`.
8. âš™ï¸ **Deixar rodando**: `sh systemd/instalar.sh` (timer diÃ¡rio Ã s 06:10, grava `registro/ultimo-relatorio.md`).
9. ðŸ§  **Conferir o gatilho de chamar humano**: cada linha de "AL5 que mexeu fora da mÃ¡quina" precisa de regra, teto e alarme.
10. ðŸ§  **Subir uma tarefa um degrau**: a mais repetida e mais segura, pelo critÃ©rio do [NIVEIS.md](NIVEIS.md); medir de novo na semana seguinte.
11. ðŸ§  **Descer quando errar**: 1 erro grave ou 3 correÃ§Ãµes grandes nas Ãºltimas 10 vezes â†’ volta um degrau. Tarefa crÃ­tica para no AL4.

ðŸ§  sessÃ£o com a pessoa Â· âš™ï¸ script ou timer.

## Testes

```bash
python3 -I -m unittest discover -s tests
```

## Privacidade

Tudo roda local, sem chamar API. O registro fica em `registro/` (fora do git). O inventÃ¡rio lista sÃ³ nomes, nunca chaves nem endereÃ§os. O arquivo `exemplo/` traz sÃ³ nÃºmeros agregados.

## Limites

NÃ£o vÃª se vocÃª aprovou no prompt (sÃ³ o modo de permissÃ£o); chamadas de API dentro de scripts aparecem como `bash:python3`; nÃ£o lÃª o Codex (o [nivel-ia](https://inematds.github.io/nivel-ia/guia/) lÃª); AL1 sÃ³ existe na ficha; o degrau mede liberdade, nÃ£o acerto.

---
Parte do [INEMA.CLUB](https://inema.club). ConteÃºdo aberto e gratuito.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>