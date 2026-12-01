ï»¿# medidor-de-limite

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![Quem comeu seu limite](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

> Seu limite acabou na quarta? Veja quem comeu.

## O que êÂ©

Um medidor que lêÂª os registros que o Claude Code e o Codex jêÂ¡ gravam no seu computador e mostra para onde foi o limite da sua assinatura. Serve para quem roda muitas sessêÂµes, robêÂ´s e timers (`claude -p`, `codex exec`) e bate o limite da semana sem saber quem gastou. Ele mostra um ponteiro verde, amarelo ou vermelho, os projetos e rotinas que mais gastam e as execuêÂ§êÂµes repetidas que dava para juntar. Precisa sêÂ³ de Python 3; nêÂ£o usa internet, chave nem API, e nêÂ£o apaga nem pausa nada.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## ComeêÂ§o rêÂ¡pido

```bash
git clone https://github.com/linnoff88-dev/medidor-de-limite.git
cd medidor-de-limite
python3 medir.py relatorio
```

```bash
python3 medir.py calibrar --salvar
python3 medir.py html --saida medidor.html
```

## O que ele lêÂª

| Ferramenta | Onde | O que soma |
|---|---|---|
| Claude Code | `~/.claude/projects/**/*.jsonl` (inclui subagentes) | `usage` de cada resposta: `input_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens`, `output_tokens`. A mesma resposta aparece em vêÂ¡rias linhas: conta uma vez sêÂ³ (pelo `message.id`). |
| Codex | `$CODEX_HOME/sessions` e `~/.codex*/sessions` (uma pasta por conta) | `total_token_usage` dos eventos `token_count`, em diferenêÂ§a. No Codex o `input_tokens` jêÂ¡ inclui o cache lido; o medidor separa. |

Agrupa por **dia**, **projeto** (a pasta onde a sessêÂ£o rodou; a primeira pasta dentro de `~/projetos`, `~/projects`, `~/code`ê¢â¬Â¦), **sessêÂ£o** e **rotina**: sessêÂµes sem pessoa no teclado (Claude `entrypoint=sdk-cli`, ou seja `claude -p` e bots pelo SDK; Codex `codex exec`) agrupadas pela primeira mensagem, com nêÂºmeros e datas trocados por `#`. Rotina êÂ© o que rodou 2 vezes ou mais na janela.

## Duas medidas, sem esconder nada

- **Tokens processados**: tudo o que passou pelo modelo (novos + cache lido + cache escrito + saêÂ­da). êâ° o nêÂºmero grande, e quase todo ele êÂ© cache lido.
- **Peso**: os mesmos tokens com o peso que o preêÂ§o pêÂºblico dêÂ¡ a cada tipo (Claude: novos 1, cache escrito 1,25, cache lido 0,1, saêÂ­da 5; Codex: novos 1, cache lido 0,1, saêÂ­da 8). O ponteiro usa o peso, porque ler cache custa bem menos que escrever resposta. Os pesos estêÂ£o no config e vocêÂª pode trocar.

## O teto êÂ© seu, nêÂ£o do plano

O plano **nêÂ£o publica o limite em tokens**. Por isso o teto êÂ© calibrado com os seus prêÂ³prios registros:

- `python3 medir.py calibrar` procura nos registros a mensagem "You've hit your weekly limit êÂ· resets ê¢â¬Â¦". Achou: soma o peso desde o inêÂ­cio daquela semana (7 dias antes do reset) atêÂ© o corte, e esse êÂ© o teto. TambêÂ©m guarda o dia e a hora do reset, para o ponteiro medir a semana corrente.
- NêÂ£o achou: `python3 medir.py calibrar --estourou-em "2026-10-26 18:00" --salvar` (estimativa por cima: 7 dias antes do corte) ou `--teto N` êÂ  mêÂ£o.
- Uso no site, no app ou em outra mêÂ¡quina conta no limite, mas nêÂ£o estêÂ¡ nos registros daqui. O teto calibrado jêÂ¡ embute isso, desde que o seu jeito de usar nêÂ£o mude muito.
- O ponteiro da semana precisa que a janela cubra desde o êÂºltimo reset: com `--dias` menor, ele avisa e volta para a projeêÂ§êÂ£o.
- O Codex quase nunca grava o corte nos registros; o teto dele costuma ficar êÂ  mêÂ£o.

O ponteiro fica **verde** abaixo de 70% do teto, **amarelo** de 70% a 90% e **vermelho** acima, sempre com o rêÂ³tulo escrito.

## Repetidos

Duas ou mais sessêÂµes de robêÂ´ com o pedido inicial parecido (similaridade ê¢â°Â¥ 0,85, ajustêÂ¡vel) que comeêÂ§aram **no mesmo dia, a menos de 60 minutos uma da outra**. Timer diêÂ¡rio que roda uma vez por dia nêÂ£o entra. Para cada grupo o medidor mostra duas economias:

- **pelo menos** (n ê¢Ëâ 1) êâ a menor execuêÂ§êÂ£o: o custo fixo de abrir cada sessêÂ£o (instruêÂ§êÂµes, ferramentas, contexto);
- **atêÂ©** o total menos a maior execuêÂ§êÂ£o, se as execuêÂ§êÂµes faziam o mesmo trabalho.

O medidor sêÂ³ sugere. Quem decide juntar ou pausar o timer êÂ© vocêÂª (`systemctl --user list-timers`, `crontab -l`).

## Exemplo real (mêÂ¡quina do ARCKHÉ, 08/11/2026)

Em `exemplos/`: `relatorio.txt`, `relatorio.json`, `medidor.html` e prints em 1440 px e 390 px. Ao vivo: https://linnoff88-dev.github.io/arckhe-/exemplos/medidor.html. Gerado com `--anonimo`: pastas de projetos privados viram `privado-N` e os pedidos delas nêÂ£o aparecem.

- Claude Code: 4,3 bilhêÂµes de tokens processados em 7 dias (96% cache lido), 1.059 sessêÂµes, 999 de robêÂ´s e timers.
- Codex: 189 milhêÂµes de tokens, 1.039 sessêÂµes, todas `codex exec`.
- Ponteiro do Claude: **amarelo, 81,9% do teto** na semana que comeêÂ§ou segunda 21h; no ritmo dos dias com uso, a semana fecha em 103%.
- Uma sêÂ³ pasta respondeu por 60% do peso dos 7 dias.
- 91 grupos de repetidos (699 execuêÂ§êÂµes); juntar cada grupo economiza pelo menos 8,6% do peso.

## OpêÂ§êÂµes

```bash
python3 medir.py relatorio --dias 14
python3 medir.py relatorio --json resumo.json
python3 medir.py html --anonimo --publicos publicos.txt --saida medidor.html
python3 medir.py relatorio --codex-home ~/.codex-2
python3 medir.py relatorio --janela 30 --similar 0.9
```

Config em `~/.config/arckhe-medidor-de-limite/config.json` (tetos, pesos, `raizes` das pastas de projeto, `publicos`, `codex_homes`).

## O processo, do inêÂ­cio ao fim

| # | Passo | Comando | Quem faz |
|---|---|---|---|
| 1 | Baixar | `git clone https://github.com/linnoff88-dev/medidor-de-limite.git` | ê°Å¸Â§Â  vocêÂª |
| 2 | Primeira leitura (7 dias) | `python3 medir.py relatorio` | ê¢Å¡â¢ê¯Â¸Â script |
| 3 | Achar o teto na semana que estourou | `python3 medir.py calibrar --salvar` | ê¢Å¡â¢ê¯Â¸Â script (vocêÂª confere) |
| 4 | Ver o ponteiro e as barras | `python3 medir.py html` e abrir `medidor.html` | ê¢Å¡â¢ê¯Â¸Â script |
| 5 | Ler o top 10 e os repetidos | ê¢â¬â | ê°Å¸Â§Â  vocêÂª |
| 6 | Juntar ou pausar timers repetidos | `systemctl --user list-timers` | ê°Å¸Â§Â  vocêÂª (o medidor nunca mexe) |
| 7 | Repetir toda semana (opcional) | timer seu que roda o passo 4 | ê¢Å¡â¢ê¯Â¸Â timer |

## Testes

```bash
python3 -m unittest discover tests
```

Com o pytest instalado (`pip install pytest`), `python3 -m pytest -q` tambêÂ©m roda.

Sem rede, com registros JSONL sintêÂ©ticos: soma de usage (sem duplicar e sem as mensagens de erro), Codex com cache dentro do input, rotina pela primeira mensagem, repetidos êâ timer diêÂ¡rio, projeêÂ§êÂ£o e cor do ponteiro, calibragem pela semana do corte.

## Privacidade

SêÂ³ leitura. NêÂ£o imprime o conteêÂºdo das conversas: sêÂ³ nêÂºmeros e o inêÂ­cio do pedido (atêÂ© 80 caracteres, sem e-mail, URL nem caminho pessoal). Nada sai do seu computador.

---

Feito pelo [ARCKHÉ AI](https://ARCKHÉ AI) êÂ· conteêÂºdo aberto e gratuito êÂ· licenêÂ§a MIT

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>