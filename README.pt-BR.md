# Curador de Limpeza e Coleta · ARA 6055

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6055/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6055/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Limpeza e Coleta logo">

**Organizador de mutirão de limpeza da rua.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de mutirão de limpeza da rua. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Luvas, sacos e água primeiro, fotos depois: o mutirão funciona quando a rua se reconhece no antes e depois.
- Convide a mercearia da esquina e a turma da porta da escola; dez vizinhos terminam um trecho antes de o café esfriar.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60550> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Trechos da rua a limpar** = `36.0`
- **Já limpos** = `9.0`
- **Trechos por dia de mutirão** = `3.0`
- **Dias de mutirão planejados** = `6.0`

Saídas:

- **Trechos que faltam limpar**: `27.0`
- **Necessário por dia de mutirão**: `4.5`
- **Projeção de trechos limpos**: `27.0`
- **Progresso da limpeza (%)**: `25.0`

```console
$ ./bin/ara6055 demo
Cleaning & Collection Curator
{"agent": "ara6055", "name": "Cleaning & Collection Curator", "inputs": [36.0, 9.0, 3.0, 6.0], "result": [27.0, 4.5, 27.0, 25.0]}
$ ./bin/ara6055 calculate 36.0 9.0 3.0 6.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Rota | Descrição |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6055","port":60550}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Dias de coleta, ecopontos e manejo de árvores seguem os serviços da sua cidade: confira os horários oficiais antes de agir. Luvas, sacos e água primeiro, fotos depois: o mutirão funciona quando a rua se reconhece no antes e depois.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, exportar/importar local, página trilíngue, exemplo de acessibilidade - link de pulo, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## License

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
