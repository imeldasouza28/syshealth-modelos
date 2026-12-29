# syshealth-modelos

Repositório separado e exclusivo para os arquivos redistribuíveis do classificador do SYSHEALTH (modelo E5-small quantizado e tokenizador, licença MIT). Contém somente esses arquivos e os avisos de licença.

## Conteúdo permitido (somente)
| Arquivo (asset da Release `e5-small-int8-v1`) | O que é |
|---|---|
| `model.onnx` | E5-small multilíngue quantizado (int8), derivado de `intfloat/multilingual-e5-small` (MIT) |
| `tokenizer.json` | Tokenizador (XLM-RoBERTa/SentencePiece) distribuído com o modelo |
| `MANIFESTO.json` | Versões, hashes SHA-256, tamanhos, procedência e parâmetros de quantização |
| `LICENSE-MODELO.txt`, `ATRIBUICOES.md` | Licença MIT e atribuições obrigatórias |

## Nunca incluir
Cabeça classificadora, código do SYSHEALTH, dados de treinamento, credenciais, informações clínicas, arquivos internos de desenvolvimento.

## Como o app usa
Download **somente por ação explícita** do médico (nunca na abertura), com verificação de tamanho e SHA-256 fixados no catálogo do app. Nenhum dado do app é enviado ao repositório.
