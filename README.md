# Genesis Roleplay: data do app

Arquivos do jogo usados pelo app Genesis Roleplay (Android).
Esta data é separada da data do launcher v6.

## Para jogadores

Não precisa baixar nada por aqui. Abra o app e toque em **Baixar dados do Genesis**.

## O que tem no pacote

O arquivo `genesis-data.zip` fica na aba **Releases**.

| Pasta | Conteúdo |
|---|---|
| `files/data`, `files/SAMP` | Mapa, veículos, armas e configurações |
| `files/texdb` | Modelos do jogo e do SA-MP (`.img`) |
| `files/audio`, `files/anim` | Sons e animações |
| `files/models`, `files/fonts` | Colisões, efeitos e fontes |
| `files/mods` | Carros, motos, skins, texturas dos prédios (`objetos/`) e o mapa preto (`radar/`) do Genesis |

As texturas base do motor não fazem parte deste pacote.

## Versões

| Versão | Mudanças |
|---|---|
| `romp-v1.00` | Primeira versão, feita a partir da data v1.03 do launcher v6 |
| `romp-v1.01` | Mapa preto do Genesis no radar e no mapa grande |
| `romp-v1.02` | Prédios do Genesis (objetos 15100 a 15107): loja 24/7, hospital, concessionária, posto e favela |
| `genesis-v1.02` | Mesmos arquivos da `romp-v1.02`, com o nome novo |

## Como publicar uma atualização

1. Mantenha a pasta `files/` na raiz do ZIP e os mesmos nomes de arquivo.
2. Crie uma release nova com outra versão. Não troque o arquivo de uma release já publicada.
3. No app, atualize `DATA_ZIP_URL` e `MODS_VERSION` em `GenesisConfig.java`.

SHA-256 de `romp-v1.00`: `27376DB6C281C06422341DC7601610C1C1047DC072214D1174B286D28612098A`

SHA-256 de `romp-v1.01`: `3CEC66C81AEE30FED5AEB948F9EFFE8B577B914248EC012EAA9761C7078B7A1E`

SHA-256 de `romp-v1.02` e `genesis-v1.02`: `A82A08DCC08D281052EE01E6C59423C95419246C799A3BDA1632AF7C0DB9F54B`
