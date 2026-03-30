# Voice Chat — Whisper + ChatGPT + gTTS

Projeto do lab da DIO. Você fala, o Whisper transcreve, o ChatGPT responde, o gTTS lê em voz alta.

---

## Como funciona

São quatro etapas em sequência:

**Gravação** — JavaScript captura o áudio do microfone via MediaStream API e salva como `.wav` no Colab.

**Transcrição** — Whisper converte o áudio em texto. O modelo `small` já funciona bem em português sem nenhuma configuração extra.

**Resposta** — O texto vai para a API do ChatGPT como prompt. A resposta volta como string.

**Voz** — gTTS converte a resposta em áudio e reproduz automaticamente.

---

## Antes de rodar

O projeto roda no **Google Colab**. A gravação usa JavaScript integrado ao ambiente do notebook — fora do Colab não funciona sem adaptação.

Você precisa de uma API Key da OpenAI:
1. Crie uma conta em [platform.openai.com](https://platform.openai.com)
2. Acesse API Keys e gere uma chave
3. Substitua `'SUA_API_KEY_AQUI'` no `main.py`

---

## Como rodar

Instale as dependências:

```bash
!pip install openai gTTS git+https://github.com/openai/whisper.git -q
```

Execute o `main.py` célula por célula. Quando o navegador pedir permissão de microfone, aceite. Fale sua pergunta e aguarde.

---

## Stack

| Ferramenta | O que faz |
|------------|-----------|
| Whisper (OpenAI) | Transcreve o áudio para texto |
| ChatGPT API (gpt-4) | Gera a resposta |
| gTTS | Sintetiza a resposta em voz |
| MediaStream API (JS) | Captura o áudio no Colab |

---

## O que aprendi

O Whisper em português é mais preciso do que eu esperava — modelo `small`, sem ajuste de parâmetros, já entrega transcrições limpas. A parte menos óbvia do projeto é a gravação: não é Python puro, é uma ponte entre o notebook e o microfone do navegador via JavaScript, o que explica por que o código não roda fora do Colab diretamente.

---

## Referências

- [Código original do Lab — Google Colab](https://bit.ly/41XfKaM)
- [Documentação do Whisper](https://github.com/openai/whisper)
- [Documentação da API OpenAI](https://platform.openai.com/docs)
- [Documentação do gTTS](https://gtts.readthedocs.io)

---

## Autor

**Cauã Pereira da Silva**
Engenharia de Software — FIAP (2º semestre)

[![GitHub](https://img.shields.io/badge/GitHub-cauabackend-181717?style=flat&logo=github)](https://github.com/cauabackend)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-cauajava-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/cauajava/)