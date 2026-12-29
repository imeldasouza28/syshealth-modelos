# Atribuições e licenças

- **multilingual-e5-small** — Liang Wang, Nan Yang, Xiaolong Huang, Linjun Yang, Rangan Majumder, Furu Wei ("Multilingual E5 Text Embeddings: A Technical Report"). Licença declarada no cartão do modelo: **MIT**. Revisão de origem: `614241f622f53c4eeff9890bdc4f31cfecc418b3` (Hugging Face `intfloat/multilingual-e5-small`).
- **XLM-RoBERTa** (base de inicialização do E5; origem do vocabulário/tokenizador) — Conneau et al., Facebook AI. Licença: **MIT**.
- **`model.onnx` (int8)** é **obra derivada** do fp32 acima por quantização dinâmica de pesos (`onnxruntime.quantization.quantize_dynamic`, QInt8, onnxruntime 1.32.0). O aviso de licença MIT e as atribuições acima devem acompanhar o arquivo.
- **ONNX Runtime** (Microsoft, MIT) é biblioteca do aplicativo, **não** é redistribuída neste repositório.
- Esta nota não é parecer jurídico. O titular exato do copyright não consta no cartão do modelo; a licença declarada é MIT.
