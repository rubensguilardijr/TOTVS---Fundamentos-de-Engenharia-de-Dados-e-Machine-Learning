# 📊 Projeto: Pipeline ETL com IA Generativa (Google Colab)

Este projeto demonstra um pipeline simples de **ETL (Extract, Transform, Load)** utilizando Python e IA generativa para personalizar mensagens de marketing com base em dados de usuários.

---

## 🚀 Objetivo

A partir de um arquivo CSV contendo usuários:

1. Extrair os dados
2. Transformar os dados com auxílio de IA (Gemini)
3. Gerar um novo CSV com mensagens personalizadas

---

## 🧩 Etapas do Projeto

### 1. 🔍 Extract (Extração)

Nesta etapa, os dados são lidos de um arquivo CSV e convertidos em uma estrutura manipulável (lista de dicionários).

```python
import pandas as pd

# Lê o CSV e converte para uma lista de dicionários
users = pd.read_csv('SDW2023.csv').to_dict(orient='records')

# Garante a estrutura esperada
for user in users:
    user['news'] = []

print(users)
```

📌 Exemplo de saída:

```python
[
  {'id': 1, 'nome': 'Ana Silva', 'news': []},
  {'id': 2, 'nome': 'Bruno Souza', 'news': []},
  ...
]
```

---

### 2. 🤖 Transform (Transformação com IA)

Utilizamos o modelo **Gemini** para gerar mensagens personalizadas de marketing bancário para cada usuário.

#### Instalação da biblioteca:

```bash
pip install -U google-generativeai
```

#### Geração das mensagens:

```python
from google import genai
from google.genai import types

client = genai.Client(api_key="SUA_API_KEY")

def generate_ai_news(user):
    completion = client.models.generate_content(
        model="gemini-2.5-flash-lite",
        config=types.GenerateContentConfig(
            system_instruction="Você é um especialista em marketing bancário."
        ),
        contents=f"Crie uma mensagem para {user['nome']} sobre a importância dos investimentos (máximo de 100 caracteres)"
    )
    return completion.candidates[0].content.parts[0].text.strip('"')

for user in users:
    news = generate_ai_news(user)
    print(news)
    user['news'].append({
        "icon": "https://digitalinnovationone.github.io/santander-dev-week-2023-api/icons/credit.svg",
        "description": news
    })
```

📌 Exemplos gerados:

* "Invista no seu futuro! 💰"
* "Pequenos passos hoje, grandes conquistas amanhã!"

---

### 3. 💾 Load (Carga)

Após enriquecer os dados, salvamos o resultado em um novo arquivo CSV.

```python
# Converter de volta para DataFrame
df = pd.DataFrame(users)

# Salvar em CSV
df.to_csv('SDW2023_updated.csv', index=False)
```

---

## 📁 Estrutura do Projeto

```
📦 projeto-etl-colab
 ┣ 📄 SDW2023.csv
 ┣ 📄 SDW2023_updated.csv
 ┗ 📄 README.md
```

---

## ⚙️ Tecnologias Utilizadas

* Python
* Pandas
* Google Generative AI (Gemini)
* Google Colab

---

## 🔐 Observações

* Substitua `"SUA_API_KEY"` pela sua chave válida da API do Gemini.
* Certifique-se de que o arquivo `SDW2023.csv` está no diretório correto.
* O limite de caracteres nas mensagens ajuda a manter o conteúdo objetivo.

---

## 💡 Possíveis Melhorias

* Integração com API real de usuários
* Armazenamento em banco de dados
* Personalização mais avançada (perfil financeiro, idade, etc.)
* Interface web para visualização dos resultados

---

## 📌 Conclusão

Este projeto exemplifica como combinar **ETL + IA generativa** para criar soluções simples e eficazes de personalização em escala, algo muito útil em contextos como marketing, CRM e fintechs.

---
