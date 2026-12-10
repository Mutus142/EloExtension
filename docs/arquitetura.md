# Elo — Arquitetura e responsabilidades

> Assistente de ajuda para usuários do Tasy EMR, em forma de extensão de navegador (Chrome e Edge).
> Responde dúvidas de uso do sistema com base nos manuais e POPs do hospital, sempre citando a fonte.

**Status:** protótipo
**Meta:** apresentação até 29/12/2026

---

## 1. Visão geral

O Elo é dividido em duas partes:

| Parte | Linguagem | Onde roda | Papel |
|---|---|---|---|
| **Extensão** (`elo-extensao/`) | JavaScript, HTML e CSS | No navegador do usuário (Chrome / Edge) | A "cara" do Elo: mostra o chat, descobre a tela do Tasy, envia a pergunta e exibe a resposta |
| **Backend** (`elo-backend/`) | Python | Num servidor (no protótipo, na máquina local) | O "cérebro": guarda os manuais, busca os trechos certos e conversa com a IA |

Analogia: a extensão é o **garçom** (atende, anota e traz o prato) e o backend é a **cozinha** (onde o trabalho de verdade acontece).

```
 PREPARAÇÃO (roda quando os manuais mudam)
 ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
 │ Manuais/POPs │ →  │  Indexação   │ →  │Banco vetorial│
 │  (PDF etc.)  │    │ (trechos +   │    │   (Chroma)   │
 └──────────────┘    │  vetores)    │    └──────┬───────┘
                     └──────────────┘           │
 A CADA PERGUNTA                                ↓
 ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
 │   Extensão   │ →  │   Backend    │ →  │    Busca     │ →  │      IA      │
 │ pergunta +   │    │  (FastAPI)   │    │   trechos    │    │ responde e   │
 │    tela      │    └──────────────┘    └──────────────┘    │  cita fonte  │
 └──────▲───────┘                                            └──────┬───────┘
        └──────────────── resposta volta ao painel ─────────────────┘
```

---

## 2. Extensão (`elo-extensao/`) — JavaScript

Roda no computador do usuário, dentro do navegador. **Não tem inteligência própria.**

### O que faz
1. **Mostra o painel lateral do chat**: caixa de texto, botão "Enviar", histórico da conversa e botões "ajudou / não ajudou".
2. **Descobre em que tela do Tasy o usuário está**: lê o título da tela ou o menu (ex.: "Prescrição Eletrônica").
3. **Envia a pergunta ao backend**: pergunta + nome da tela.
4. **Exibe a resposta** formatada, com as fontes.
5. **Envia o feedback** ("ajudou / não ajudou") ao backend.

### O que NÃO faz
- Não fala com a IA diretamente.
- Não guarda manuais nem faz busca.
- **Não guarda a chave da API.**
- **Não lê nem envia dados de paciente.**

### Arquivos previstos
| Arquivo | Função |
|---|---|
| `manifest.json` | "Ficha" da extensão: nome, versão, permissões e em quais sites roda (endereço do Tasy). Manifest V3. |
| `content.js` | Roda dentro da página do Tasy. Lê apenas o nome da tela atual. |
| `sidepanel.html` / `sidepanel.css` / `sidepanel.js` | O painel lateral: interface do chat. |
| `background.js` | Service worker: abre o painel ao clicar no ícone e faz a ponte entre as partes. |
| `config.js` | Endereço do backend (ex.: `http://localhost:8000`). |

### Compatibilidade
- **Chrome** e **Edge** (ambos Chromium), com o mesmo código. O painel lateral usa a API `chrome.sidePanel`, que funciona nos dois.
- **Não funciona no "Tasy Native"** (navegador embutido). O Tasy precisa ser aberto no Chrome ou Edge normal.

### Como carregar para testar
- Chrome: `chrome://extensions` → ligar "Modo do desenvolvedor" → "Carregar sem compactação" → escolher a pasta `elo-extensao/`.
- Edge: `edge://extensions` → ligar "Modo de desenvolvedor" → "Carregar descompactada" → mesma pasta.

---

## 3. Backend (`elo-backend/`) — Python

Roda num servidor (no protótipo, na máquina de desenvolvimento). É onde fica toda a lógica.

### O que faz
1. **Indexa os manuais**: lê os arquivos, divide em trechos e grava no banco vetorial.
2. **Recebe perguntas** da extensão por uma API HTTP.
3. **Busca os trechos mais relevantes**, dando prioridade à tela informada.
4. **Chama a IA** com a pergunta e os trechos, seguindo regras fixas (ver seção 5).
5. **Devolve a resposta com as fontes** (manual e página).
6. **Registra perguntas e feedback** para melhorar a base depois.

### Tecnologias
| Item | Escolha no protótipo | Observação |
|---|---|---|
| Linguagem | Python 3.11+ | |
| API | FastAPI + Uvicorn | Documentação automática em `/docs` |
| Banco vetorial | **Chroma** (arquivo local) | Em produção: PostgreSQL + pgvector |
| Embeddings | Modelo multilíngue (ex.: `paraphrase-multilingual-MiniLM-L12-v2`, via sentence-transformers) | O modelo padrão do Chroma é focado em inglês; para português, usar um multilíngue |
| IA | API do Claude (Anthropic) | Chave guardada no `.env` |
| Leitura de PDF | `pypdf` | |
| Configuração | `python-dotenv` | Lê o `.env` |

### Estrutura prevista
```
elo-backend/
├── app/
│   ├── main.py          # API FastAPI (rotas)
│   ├── busca.py         # consulta ao banco vetorial
│   ├── ia.py            # chamada à IA e regras do prompt
│   └── config.py        # lê variáveis do .env
├── scripts/
│   └── indexar.py       # lê manuais/ e grava em chroma_db/
├── manuais/             # PDFs (NÃO vai para o Git)
├── chroma_db/           # banco gerado (NÃO vai para o Git)
├── requirements.txt
├── .env                 # chave da API (NÃO vai para o Git)
└── .env.exemplo         # modelo do .env, sem a chave real
```

---

## 4. Contrato da API (extensão ↔ backend)

### `POST /perguntar`
Requisição:
```json
{
  "pergunta": "Como suspendo um medicamento?",
  "tela": "Prescrição Eletrônica"
}
```
Resposta:
```json
{
  "id": "a1b2c3",
  "resposta": "Para suspender um medicamento, ...",
  "fontes": [
    { "documento": "Manual de Prescrição", "pagina": 34 }
  ]
}
```

### `POST /feedback`
```json
{
  "id": "a1b2c3",
  "ajudou": true
}
```

### `GET /saude`
Retorna `{ "status": "ok" }`. Usado para a extensão saber se o backend está no ar.

---

## 5. Regras da IA

O prompt enviado à IA deve garantir que ela:
1. Responda **somente** com base nos trechos encontrados.
2. **Cite a fonte** (documento e página) de cada resposta.
3. Diga claramente quando não souber: *"Não encontrei isso nos manuais. Procure o suporte."*
4. Responda em português, de forma curta e em passos numerados quando for um procedimento.
5. Não dê orientação clínica (diagnóstico, conduta, dose). O Elo ajuda a **usar o sistema**, não a tratar pacientes.

---

## 6. Segurança e privacidade

- **Sem dados de paciente**: a extensão envia apenas a pergunta digitada e o nome da tela. Isso simplifica muito a questão da LGPD.
- **Chave da API só no backend**, no arquivo `.env`, que nunca vai para o Git.
- **Repositório privado.**
- **Manuais fora do Git** (`elo-backend/manuais/`): são material da Philips e do hospital. Confirmar no contrato com a Philips o uso dos manuais numa base interna.
- **Nome sem "Tasy"**: é marca da Philips. Na descrição, usar "assistente para usuários do Tasy".

### `.gitignore`
```
# Python
.venv/
__pycache__/
*.pyc

# Segredos
.env

# Gerados / material protegido
elo-backend/chroma_db/
elo-backend/manuais/
```

---

## 7. Cronograma do protótipo

| Período | Etapa | Entrega |
|---|---|---|
| 10–13/12 | Ambiente + indexação | Script indexa 3–5 manuais; busca funciona pelo terminal |
| 14–20/12 | Backend | `/perguntar` responde com fontes em `localhost:8000/docs` |
| 21–27/12 | Extensão | Painel lateral funcionando no Chrome e no Edge, ligado ao backend |
| 28–29/12 | Polimento + ensaio | Perguntas de demonstração testadas + vídeo da demo (plano B) |

**Escopo da demo:** 2 ou 3 módulos bem cobertos (ex.: Prescrição e Evolução), em vez do sistema inteiro.

---

## 8. Fora do escopo do protótipo

- Leitura de dados do prontuário ou de pacientes.
- Login de usuários e controle de acesso.
- Publicação na Chrome Web Store ou na Edge Add-ons (distribuição interna via TI, se aprovado).
- Integração oficial com a Philips (APIs do Tasy).
- Migração para pgvector e hospedagem em servidor do hospital.

---

## 9. Decisões registradas

| Decisão | Motivo |
|---|---|
| RAG em vez de treinar um modelo | Mais barato, atualiza em minutos e permite citar a fonte |
| Extensão em vez de alterar o Tasy | Não mexe no sistema; funciona no Tasy HTML5 pelo navegador |
| JavaScript só na extensão, Python no backend | O navegador só executa JavaScript; o Python concentra a lógica e as bibliotecas de IA |
| Chroma no protótipo | Zero configuração; trocar por pgvector depois sem reescrever o resto |
| Não enviar dados de paciente | Reduz o risco de LGPD e facilita a aprovação pela TI e pelo DPO |
