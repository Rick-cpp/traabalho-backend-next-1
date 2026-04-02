# GovData API (BrasilAPI Proxy)

Este projeto é uma **API RESTful** desenvolvida como parte de um trabalho acadêmico para a disciplina de Backend. A API atua como um intermediário (proxy) para a **BrasilAPI**, facilitando o acesso a dados governamentais e financeiros do Brasil.

## Funcionalidades

- **Consulta de Feriados**: Obtenha a lista de feriados nacionais fornecendo apenas o ano desejado.
- **Listagem de Bancos**: Recupere informações detalhadas sobre as instituições bancárias brasileiras.
- **Documentação Integrada**: Explore e teste os endpoints diretamente pelo navegador com Swagger UI.
- **Cache Inteligente**: (Opcional/Se implementado) Respostas rápidas e otimizadas.

## Tecnologias Utilizadas

- **[Node.js](https://nodejs.org/)**: Motor JavaScript assíncrono para o servidor.
- **[Express](https://expressjs.com/)**: Framework web minimalista para roteamento.
- **[Swagger](https://swagger.io/)**: Padrão para definição e documentação de APIs REST.
- **[Morgan](https://github.com/expressjs/morgan)**: Middleware de log para monitoramento de tráfego.
- **CORS**: Habilitação de requisições de diferentes origens.

## Estrutura do Projeto

A organização segue os padrões de escalabilidade de projetos MVC (Model-View-Controller) simplificado:

```text
src/
├── controllers/    # Funções que processam as requisições e retornam respostas
├── docs/           # Configuração da especificação OpenAPI/Swagger
├── middlewares/    # Filtros de segurança e tratamento global de erros
├── routes/         # Definição hierárquica das rotas da API
├── services/       # Lógica direta de consumo da BrasilAPI
├── app.js          # Configuração e instanciamento do servidor Express
└── server.js       # Ponto de entrada que liga o servidor na porta definida
```

## Instalação e Execução

Para rodar este projeto localmente, siga os passos abaixo:

1. **Clonar o repositório**:
   ```bash
   git clone <link-do-repositorio>
   ```

2. **Navegar até a pasta do projeto**:
   ```bash
   cd trabalho-backend-next-1
   ```

3. **Instalar as dependências necessárias**:
   ```bash
   npm install
   ```

4. **Iniciar a aplicação**:
   ```bash
   npm start
   ```

O servidor estará rodando em: `http://localhost:3000`

## Endpoints Principais

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| **GET** | `/api/v1/feriados/:ano` | Retorna feriados do ano selecionado |
| **GET** | `/api/v1/bancos` | Lista todos os bancos brasileiros |
| **GET** | `/docs` | Acessa a documentação interativa (Swagger) |

---
   
### Contexto Acadêmico
Este repositório foi criado para fins didáticos, aplicando conceitos de consumo de APIs externas, roteamento avançado e padronização de respostas JSON em ambientes Node.js.

---
