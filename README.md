# ValidaMed

Aplicação desktop desenvolvida em **Java**, com interface gráfica construída
em **Java Swing** e banco de dados **MySQL**. O desenvolvimento foi feito no
**Apache NetBeans**.

O ValidaMed é um projeto de faculdade para **cadastrar e acompanhar receitas
médicas**. Cada paciente cria sua conta, faz login e passa a ver, na tela
principal, todas as receitas que cadastrou, com a indicação de quais ainda
estão válidas e quais precisam ser renovadas.

## Funcionalidades

-   **Login** com nome e senha.
-   **Cadastro de usuário (paciente):** nome, idade, sexo e senha (com
    confirmação).
-   **Tela principal** com a tabela das receitas e dos medicamentos do
    paciente logado.
-   **Indicação de validade** de cada receita, com cores e uma coluna de
    situação: `OK` ou `PRECISA RENOVAR` (veja a regra abaixo).
-   **Cadastro de receita**, com:
    -   data de emissão;
    -   CRM do médico;
    -   indicação de receita carimbada;
    -   um ou mais medicamentos, cada um com nome, quantidade de comprimidos
        por dia e quantidade de dias.

### Regra de validade da receita

Uma receita é considerada **válida (`OK`)** somente se:

-   estiver **carimbada**; e
-   tiver sido emitida há **no máximo 6 meses**.

Caso contrário, ela aparece como **`PRECISA RENOVAR`**. A situação é calculada
a cada abertura da tela e não é gravada no banco, por isso se atualiza sozinha
com o passar do tempo.

## Tecnologias utilizadas

-   **Java** (JDK 26.0.2.1)
-   **Java Swing** — interface gráfica
-   **MySQL** — banco de dados
-   **JDBC** — conexão entre a aplicação e o banco
-   **Apache NetBeans 31** — ambiente de desenvolvimento

## Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

-   **JDK 26.0.2.1**
-   **Apache NetBeans 31**
-   **MySQL** instalado e em execução no computador (por exemplo, com o
    MySQL Workbench ou outro cliente para criar a conexão e executar scripts)

## Configuração

### 1. Clonar o repositório

``` bash
git clone https://github.com/Otavio-AMP/ValidaMed.git
```

### 2. Criar o banco de dados

1.  Com o MySQL em execução, crie uma **conexão** com o seu servidor local
    no cliente MySQL de sua preferência.
2.  Execute o script **`scriptSQL/schemaValidamed.sql`** nessa conexão. Ele
    cria o banco de dados e as tabelas usadas pela aplicação.

### 3. Configurar o arquivo `.env`

A aplicação lê os dados de conexão com o banco a partir de um arquivo `.env`
na raiz do projeto. Use o arquivo **`.env.example`** como modelo:

1.  Copie o `.env.example` e renomeie a cópia para `.env`:

    ``` bash
    # Linux / macOS
    cp .env.example .env

    # Windows (Prompt de Comando)
    copy .env.example .env
    ```

2.  Abra o `.env` e preencha cada variável com as informações da **sua**
    conexão MySQL (os campos estão indicados no `.env.example`).

> **Atenção:** o arquivo `.env` contém dados de acesso ao seu banco e **não
> deve ser enviado ao repositório**. Confira se ele está listado no
> `.gitignore`.

## Como executar

1.  Abra o **Apache NetBeans 31**.
2.  Selecione **File (Arquivo) → Open Project (Abrir Projeto)** e escolha a
    pasta do projeto clonado.
3.  Aguarde o NetBeans carregar o projeto e confira se ele está usando o
    **JDK 26.0.2.1** (clique com o botão direito no projeto →
    **Properties → Libraries / Build**).
4.  Verifique se o MySQL está em execução e se o `.env` está preenchido.
5.  Execute com **Run Project (Executar Projeto)**.

> **Observação:** os passos podem variar conforme a estrutura do projeto e a
> versão do NetBeans.

## Fluxo de telas

1.  **Tela de login:** se o usuário já tem cadastro, informa nome e senha e
    entra no sistema.
2.  **Tela de cadastro:** se ainda não tem conta, clica em **"Não tem
    Cadastro? Clique aqui!"** e preenche nome, idade, senha, confirmação de
    senha e sexo. Ao cadastrar, volta para a tela de login.
3.  **Tela principal:** após o login, mostra a tabela com as receitas e os
    medicamentos cadastrados pelo paciente, com a situação de cada receita
    (`OK` ou `PRECISA RENOVAR`).
4.  **Cadastro de receita:** ao clicar em **"Adicionar Receita"**, abre uma
    janela onde o usuário preenche os dados da receita (data de emissão, CRM
    e carimbo) e adiciona um ou mais medicamentos. Ao salvar, a janela fecha e
    a tabela da tela principal é atualizada com a nova receita.

## Objetivo do projeto

O projeto tem como objetivo praticar o desenvolvimento de aplicações desktop
em Java, a criação de interfaces gráficas com Swing, a integração com banco de
dados MySQL via JDBC e a organização de classes e telas em uma aplicação com
fluxo completo (login, cadastro e consulta de dados).

## Aviso

O ValidaMed é um projeto acadêmico e **não substitui** a avaliação de
profissionais de saúde nem sistemas clínicos validados. Utilize **dados
fictícios** durante testes e desenvolvimento.

Nesta versão as senhas dos usuários **não são criptografadas** no banco.
Caso sejam armazenados dados reais de pacientes, é necessário implementar
medidas adequadas de segurança, privacidade e controle de acesso (como o
armazenamento de senhas em formato de hash).

## Autor

Desenvolvido por [Otavio-AMP](https://github.com/Otavio-AMP).
