# 🎙️ Assistente de Voz Multi-Idiomas com Whisper e ChatGPT

Um assistente de voz completo desenvolvido em Python no Google Colab, que combina gravação de áudio, reconhecimento de fala, inteligência artificial e síntese de voz — tudo em um único notebook.

---

## 🚀 Demonstração do Fluxo

```
Usuário fala → Whisper transcreve → ChatGPT responde → gTTS sintetiza a resposta em voz
```

---

## 📋 Pré-requisitos

- Conta no [Google Colab](https://colab.research.google.com/)
- Chave de API da [OpenAI](https://platform.openai.com/account/api-keys)
- Microfone disponível no navegador

---

## 🧩 Estrutura do Notebook

O projeto é dividido em 4 etapas:

### 1. 🎤 Gravação de Áudio
Utiliza a **MediaStream Recording API** do navegador via JavaScript integrado ao Colab para capturar o áudio do usuário. O áudio é codificado em base64, decodificado em Python e salvo como arquivo `.wav`.

### 2. 🧠 Reconhecimento de Fala com Whisper
Usa o modelo **Whisper** da OpenAI para transcrever o áudio gravado para texto. O modelo `small` é carregado por padrão, mas pode ser substituído por outros conforme a necessidade de precisão e velocidade.

> Modelos disponíveis: `tiny`, `base`, `small`, `medium`, `large`  
> Referência: [Whisper no GitHub](https://github.com/openai/whisper#available-models-and-languages)

### 3. 💬 Integração com a API do ChatGPT
Envia a transcrição para a API de **Chat Completions** da OpenAI usando o modelo `gpt-4`, e obtém uma resposta inteligente em linguagem natural.

### 4. 🔊 Síntese de Voz com gTTS
Converte a resposta do ChatGPT em áudio usando a biblioteca **gTTS (Google Text-to-Speech)**, reproduzindo a resposta diretamente no Colab.

---

## ⚙️ Como Usar

1. Abra o notebook no Google Colab.
2. Defina o idioma desejado na primeira célula:
   ```python
   language = 'pt'  # 'en' para inglês, 'es' para espanhol, etc.
   ```
3. Insira sua chave da API OpenAI na célula correspondente:
   ```python
   os.environ['OPENAI_API_KEY'] = 'sua-chave-aqui'
   ```
4. Execute as células em ordem e permita o acesso ao microfone quando solicitado pelo navegador.

---

## 📦 Dependências

As bibliotecas são instaladas automaticamente pelo notebook:

| Biblioteca | Finalidade |
|---|---|
| `openai/whisper` | Reconhecimento de fala |
| `openai` | Integração com ChatGPT |
| `gTTS` | Síntese de voz |
| `IPython` | Exibição de áudio e execução de JavaScript no Colab |

---

## 🌍 Idiomas Suportados

O assistente suporta qualquer idioma compatível com o Whisper e o gTTS. Basta alterar a variável `language` no início do notebook com o código do idioma desejado (ex.: `'pt'`, `'en'`, `'es'`, `'fr'`, `'de'`).

---

## ⚠️ Observações

- O notebook foi desenvolvido para rodar exclusivamente no **Google Colab**, pois depende da integração JavaScript/Python do ambiente.
- A gravação de áudio requer **permissão de microfone** no navegador.
- A API da OpenAI é paga. Verifique as condições do [período gratuito](https://help.openai.com/en/articles/4936830) e os custos de uso antes de executar.
- **Nunca compartilhe sua API Key publicamente.** Considere usar variáveis de ambiente ou o recurso de Secrets do Colab.

---

## 📄 Licença

Este projeto está disponível para fins educacionais. Sinta-se à vontade para usar, modificar e distribuir.
