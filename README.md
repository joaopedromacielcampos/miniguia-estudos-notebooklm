# miniguia-estudos-notebooklm
# 🛡️ Miniguia de Estudos: Segurança em Aplicações .NET com NotebookLM

Bem-vindo ao repositório do meu projeto prático desenvolvido para a plataforma DIO! Este caderno temático foi construído utilizando o **Google NotebookLM** como ferramenta de aprendizagem ativa, focando na curadoria de fontes especializadas e engenharia de prompts voltada para a segurança de software.

---

## 🎯 1. Contexto e Objetivos

No cenário atual do desenvolvimento de software, escrever código funcional não é o suficiente; o código precisa ser seguro. Este caderno de estudos foca em **Segurança em Aplicações .NET**, alinhando os conceitos do **OWASP Top 10** (os dez riscos de segurança mais críticos em aplicações web) com as práticas recomendadas de implementação em **C#**.

**Objetivos de Estudo:**
* Compreender as principais vulnerabilidades que afetam sistemas web.
* Aprender a identificar e mitigar falhas como SQL Injection e Broken Authentication em ambientes .NET.
* Desenvolver um guia prático de consulta rápida para codificação segura em C#.

---

## 📚 2. Curadoria de Fontes

Para alimentar o NotebookLM e garantir respostas precisas e tecnicamente maduras, foram selecionadas as seguintes fontes oficiais e abertas:

1. **OWASP Top 10:2021 Document (PDF)**
   * *Link:* [OWASP Top 10 Official](https://owasp.org/www-project-top-ten/)
   * *Descrição:* O guia definitivo com as vulnerabilidades mais críticas do mundo.
2. **Microsoft Learn: Security practices for ASP.NET Core**
   * *Link:* [Microsoft Docs Security](https://learn.microsoft.com/en-us/aspnet/core/security/)
   * *Descrição:* Documentação oficial da Microsoft com boas práticas de proteção contra ataques na plataforma .NET.
3. **Cheat Sheet Series: .NET Security Cheat Sheet**
   * *Link:* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/DotNet_Security_Cheat_Sheet.html)
   * *Descrição:* Um guia rápido e focado em código C# para prevenção de falhas de segurança comuns.

---

## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Durante a interação com o NotebookLM, testei diferentes abordagens de prompts para extrair o melhor nível de detalhe técnico. Abaixo estão os registros dos testes e refinamentos:

### ❌ Prompt Inicial (Abordagem Direta - Zero-shot)
> *"Como evitar SQL Injection no C#?"*
* **Resultado:** O modelo trouxe uma resposta genérica dizendo para usar parâmetros, mas sem detalhar o ecossistema .NET modernos (como Entity Framework Core).
* **Dificuldade:** Faltou profundidade técnica e contextualização com as fontes fornecidas.

###  Prompt Refinado (Abordagem com Contexto e Restrições)
> *"Agindo como um especialista em Cybersecurity e Arquiteto .NET, analise as fontes fornecidas e explique como mitigar SQL Injection usando boas práticas de programação em C#. Diferencie a abordagem usando ADO.NET puro (comandos parametrizados) e Entity Framework Core (LINQ). Forneça exemplos curtos de código seguro e destaque cenários onde o EF Core ainda possa ficar vulnerável (como queries SQL cruas)."*
* **Resultado:** A resposta foi cirúrgica. O modelo separou os cenários por tópicos, trouxe exemplos práticos de código em C# e alertou corretamente sobre o perigo de usar `FromSqlRaw` de forma insegura no EF Core.
* **Lição Aprendida (Cicatriz):** Modelos de linguagem respondem de forma muito mais madura quando você define uma *Persona* clara (Cybersecurity Specialist) e impõe restrições comparativas (exigir a diferença entre ADO.NET e EF Core).

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### 📌 Resumos Estruturados do Assunto

#### A. Injeção de Código (SQL Injection no .NET)
A injeção de SQL ocorre quando dados fornecidos pelo usuário são concatenados diretamente em strings de comando SQL. No ecossistema C#, a mitigação padrão envolve:
* **Entity Framework Core:** Por padrão, consultas LINQ geram SQL parametrizado automaticamente, neutralizando ataques.
* **Atenção Máxima:** Ao utilizar métodos como `FromSqlRaw()` ou `ExecuteSqlRaw()`, o desenvolvedor deve obrigatoriamente usar interpolação de strings segura ou parâmetros formais (`SqlParameter`), evitando a concatenação direta de variáveis de texto.

#### B. Gerenciamento de Autenticação e Dados Sensíveis
* Nunca armazene senhas em texto plano. Utilize algoritmos de hash robustos como **BCrypt** ou **Argon2id**.
* Chaves de API, strings de conexão com bancos de dados e segredos do sistema jamais devem ser versionados no código-fonte (`appsettings.json`). Utilize soluções como **User Secrets** em desenvolvimento e **Azure Key Vault** ou variáveis de ambiente em produção.

### 🗂️ Glossário de Conceitos

* **OWASP:** *Open Web Application Security Project*. Uma comunidade online mundial que produz artigos, metodologias e documentações gratuitas no campo da segurança de aplicações web.
* **SQL Injection (SQLi):** Técnica de ataque onde o invasor insere comandos SQL maliciosos nos campos de entrada de uma aplicação, manipulando a execução das instruções no banco de dados.
* **Parametrização:** Prática de separar o código SQL dos dados fornecidos pelo usuário, garantindo que o banco de dados trate a entrada estritamente como texto, e nunca como comando executável.
* **Data Protection API (DPAPI):** Recurso nativo do ASP.NET Core usado para criptografar dados em repouso de forma simples (como tokens e cookies de sessão).

### 🔄 Prompts Reutilizáveis para Revisão Futura

Guarde estes prompts para usar no NotebookLM quando precisar revisar os conceitos antes de entrevistas ou auditorias de código:

1. **Revisão de Código Seguro:**
   > *"Aja como um revisor de código focado em segurança (Code Reviewer). Analise as fontes de boas práticas em .NET e liste os 3 principais pontos de atenção que um desenvolvedor júnior deve checar antes de subir um código em C# para produção."*
2. **Estudo de Caso Prático:**
   > *"Com base no documento do OWASP Top 10 presente nas fontes, crie um cenário fictício de uma falha de Broken Access Control em uma API construída em ASP.NET Core e explique, passo a passo, como corrigir a falha usando Roles ou Policies."*

---
