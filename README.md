# 🐾 Extinction Animals API

> **"Tornando a catalogação de animais em extinção cada vez menos complexa\!"**

Esta API foi desenvolvida em .NET utilizando o modelo de *Minimal APIs*. O objetivo principal é fornecer uma plataforma centralizada para o gerenciamento e catalogação de animais em risco de extinção, além de integrar dados de Unidades Organizacionais do Governo Federal através de uma API pública externa.

## 🚀 Funcionalidades

  - **Catalogação de Animais (CRUD):** Criação, Leitura, Atualização e Exclusão de registros de animais.
  - **Detalhamento Biológico:** Suporte a dados como nome científico, família, ordem, dieta, habitat, tendências populacionais e status de conservação.
  - **Integração Governamental:** Conexão com a API de Dados Abertos (`estruturaorganizacional.dados.gov.br`) para consultar informações detalhadas sobre Órgãos e Unidades Governamentais (ex: Ministérios, Secretarias que cuidam do meio ambiente).
  - **Documentação Automática:** Interface Swagger integrada para testes e visualização de endpoints.

## 🛠️ Tecnologias Utilizadas

  - **[.NET 6/7/8](https://dotnet.microsoft.com/)** (C\#)
  - **Entity Framework Core** (ORM)
  - **SQLite** (Banco de dados leve e portátil)
  - **HttpClient** (Para consumo de APIs externas)
  - **Swagger/OpenAPI** (Documentação)

-----

## 🔌 Endpoints da API

### 🐢 Gerenciamento de Animais

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/animais` | Retorna a lista de todos os animais catalogados. |
| `GET` | `/animal/{id}` | Busca os detalhes de um animal específico pelo ID. |
| `POST` | `/animal` | Cadastra um novo animal na base de dados. |
| `PUT` | `/animal/{id}` | Atualiza os dados de um animal existente. |
| `DELETE` | `/animal/{id}` | Remove um animal do catálogo. |

**Exemplo de Objeto JSON (Animal):**

```json
{
  "nome": "Onça-pintada",
  "nomeCientifico": "Panthera onca",
  "familia": "Felidae",
  "statusConservacao": "Vulnerável",
  "populacaoEstimada": 4000
}
```

### 🏛️ Integração Governamental

Esta API consome dados externos para validar ou buscar informações sobre órgãos responsáveis.

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/governmentAPI/{codigoUnidade}` | Busca dados de uma Unidade Organizacional (SIORG) na API do Governo Federal. |

**Fonte dos dados:** [Dados Abertos - Estrutura Organizacional](https://estruturaorganizacional.dados.gov.br)

-----

## ⚙️ Configuração e Instalação

### Pré-requisitos

  * [SDK do .NET](https://dotnet.microsoft.com/download) instalado.
  * Um editor de código (VS Code ou Visual Studio).

### Passo a passo

1.  **Clone o repositório:**

    ```bash
    git clone https://github.com/seu-usuario/AnimaisExtincaoAPI.git
    cd AnimaisExtincaoAPI
    ```

2.  **Restaure as dependências:**

    ```bash
    dotnet restore
    ```

3.  **Configuração do Banco de Dados:**
    A aplicação utiliza SQLite. A string de conexão padrão está configurada em `appsettings.json` ou diretamente no `Program.cs` como:
    `"Data Source=Animais.db"`

    *Nota: Certifique-se de executar as migrações do Entity Framework se necessário para criar o arquivo `.db`.*

    ```bash
    dotnet ef database update
    ```

4.  **Execute a aplicação:**

    ```bash
    dotnet run
    ```

5.  **Acesse a documentação:**
    Abra o navegador e vá para o endereço indicado no terminal (geralmente `https://localhost:7000` ou similar) e adicione `/swagger` ao final:

    `https://localhost:XXXX/swagger`

-----

## 📂 Estrutura do Projeto

  * **Program.cs:** Ponto de entrada, configuração de injeção de dependência e definição das rotas (Endpoints).
  * **Data/AppDbContext.cs:** Contexto do banco de dados (EF Core).
  * **Models:**
      * `Animal.cs`: Modelo de domínio para o catálogo.
      * `Servico.cs`, `Unidade.cs`, `ApiResponse.cs`: Modelos para mapeamento da API governamental externa.
  * **Services/GovernmentApiService.cs:** Lógica de consumo da API externa via `HttpClient`.
