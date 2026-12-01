# Atividade 10 - RAG com HuggingFace

Atividade semanal 10 (sala e laboratório). Tópico escolhido: RAG (Retrieval Augmented Generation).

## Integrantes

- Lucas Moreira Da Silva - RA 8157077
- Juan Zaia Alberdi - RA 8161261
- Pedro Borges Carvalho - RA 8164939

## O que fizemos

Criamos um manual interno de uma empresa fictícia e fizemos perguntas sobre ele para um LLM pequeno (Qwen2.5-1.5B-Instruct), primeiro sem RAG e depois com RAG.

Sem RAG o modelo inventou as respostas (prazo errado, nome de arquivo errado etc). Com RAG ele primeiro busca os 2 trechos do manual mais parecidos com a pergunta usando embeddings (paraphrase-multilingual-MiniLM-L12-v2) e responde com base neles. Assim acertou as 4 perguntas do teste, e quando perguntamos algo que não estava no manual ele disse que não encontrou.

Os dois modelos são baixados do Hugging Face Hub e usamos as bibliotecas `transformers` e `sentence-transformers`.

## Arquivos

- `rag_huggingface.ipynb` - código, já executado (as saídas estão salvas)
- `slides_rag_huggingface.pdf` - apresentação (3 slides)
- `requirements.txt`

## Como rodar

No Colab é só abrir o notebook e descomentar o `pip install` da primeira célula. Localmente:

```
pip install -r requirements.txt
jupyter notebook rag_huggingface.ipynb
```

Na primeira vez ele baixa uns 3,5 GB de modelos. Roda em CPU, cada resposta levou de 10 a 20 segundos aqui.

## Referências

- Lewis et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. https://arxiv.org/abs/2005.11401
- Reimers e Gurevych (2019). Sentence-BERT. https://arxiv.org/abs/1908.10084
- Documentação do Transformers (pipelines): https://huggingface.co/docs/transformers/main_classes/pipelines
- Sentence Transformers, semantic search: https://sbert.net/examples/sentence_transformer/applications/semantic-search/README.html
- Hugging Face Cookbook, RAG: https://huggingface.co/learn/cookbook/rag_zephyr_langchain
- Modelo de embeddings: https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
- Modelo de geração: https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct
- Claude (Anthropic), LLM usado para montar o código, como pedido no passo 2 da atividade
