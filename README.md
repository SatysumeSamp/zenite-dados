# Zênite Roleplay — dados do jogo

Arquivos que o launcher do **Zênite** baixa sozinho (atualizador / patch).
Ficam na raiz deste repositório (servidos pelo CDN do `raw.githubusercontent.com`):

| arquivo | o que é |
|---|---|
| `atualizacao.txt` | manifesto: build do mundo, tamanhos, SHA-256, versão mínima do app |
| `atualizacao.txt.sig` | assinatura ECDSA P-256 do manifesto (o app recusa manifesto sem assinatura válida) |
| `mundo-B.zpk` | mundo base (build B), criptografado |
| `mundo-B-P.zpk` | patch acumulado: só os arquivos que mudaram do build B até o P |

O endereço que vai no app (`config.json` → `atualizacao.manifesto`):

    https://raw.githubusercontent.com/SatysumeSamp/zenite-dados/main/atualizacao.txt

Não edite os arquivos à mão: eles são gerados e assinados por `tools/gerar_atualizacao.py`
e publicados por `tools/publicar_github.sh` (no projeto do cliente).

São só dados próprios do Zênite (mapa, modelos, texturas e colisão feitos para o projeto).
Nenhum arquivo do GTA ou do SA-MP é distribuído aqui.

Se um dia o GitHub ficar pequeno, os `.zpk` podem ir para outro CDN sem APK novo:
o manifesto aceita `base_url=` / `patch_url=` (o tamanho e o SHA-256 assinados continuam valendo).
