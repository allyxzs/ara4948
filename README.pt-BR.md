# Guia de Madeira e Marcenaria · ARA 4948

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4948/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4948/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Madeira e Marcenaria logo">

**Guia interativo de madeira e marcenaria com orientações educativas, mitos e verdades e perguntas frequentes.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia interativo de madeira e marcenaria com orientações educativas, mitos e verdades e perguntas frequentes. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Ensine o primeiro passo construível, não o cômodo inteiro: quem chega aprende terminando um encaixe bem feito, com o guia aberto ao lado da bancada.
- Madeira se move através da fibra, nunca ao longo dela: deixe folga em painéis e tampos, corte encaixes em retalhos primeiro e acabe uma amostra antes da peça.
- Progresso é informação, não pressão: uma semana de oficina mais lenta é dado para o plano, e o tempo de cura e o descanso de mãos e olhos vêm antes da pressa para a entrega.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, suas plantas, suas fotos da casa ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:49480> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Temas a aprender (projetos de marcenaria)** = `30.0`
- **Temas já cobertos** = `7.5`
- **Temas por semana** = `1.0`
- **Semanas de estudo** = `10.0`

Saídas:

- **Temas restantes**: `22.5`
- **Necessário por semana**: `2.25`
- **Projeção de cobertos**: `17.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4948 demo
Wood & Joinery Guide
{"agent": "ara4948", "name": "Wood & Joinery Guide", "inputs": [30.0, 7.5, 1.0, 10.0], "result": [22.5, 2.25, 17.5, 25.0]}
$ ./bin/ara4948 calculate 30.0 7.5 1.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4948","port":49480}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas plantas e fotos da casa nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e plantas e fotos da casa ficam só neste aparelho. Respeite direitos autorais de design; use plantas comerciais sob a licença delas. Estrutura, elétrica e gás são trabalho de profissionais habilitados. Madeira se move através da fibra, nunca ao longo dela: deixe folga em painéis e tampos, corte encaixes em retalhos primeiro e acabe uma amostra antes da peça.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (49xx · Design, Objetos & Interiores).
