# Olá, eu sou o Mateus

### Desenvolvedor .NET | C# • ASP.NET Core • .NET MAUI

Desenvolvedor focado no ecossistema **.NET**, atuando na construção de APIs RESTful e aplicações desktop nativas para Windows. Priorizo código limpo, regras de negócio bem isoladas, arquitetura em camadas desacopladas e testes automatizados que garantem segurança para evoluir o software em produção.

> **Minha trajetória:** Antes de migrar para o desenvolvimento, atuei por mais de 6 anos com implantação, análise de sistemas ERP e suporte técnico avançado. Essa vivência direta com operação crítica, infraestrutura de cliente e usuário final me dá facilidade para traduzir regras de negócio reais em sistemas estáveis, bem modelados e práticos de usar no dia a dia.

---

### Com o que trabalho no dia a dia

* **Backend & APIs (.NET / C#):** Construção de Web APIs com **ASP.NET Core** em **Clean Architecture** (`Domain`, `Application`, `Infrastructure` e `API`), repositórios segregados, *Unit of Work*, mapeamento com **Mapster** e validações com **FluentValidation**.
* **Desktop Windows (.NET MAUI / WinUI 3):** Aplicações desktop com padrão **MVVM**, navegação fluida por teclado e foco, controle nativo de janelas/instância única (`Mutex`), operação cliente-servidor em rede local e distribuição standalone com **Inno Setup**.
* **Banco de Dados, Concorrência & Segurança:** Modelagem relacional e migrations com **Entity Framework Core** e consultas com **Dapper** em **MySQL** e **SQL Server**, controle de concorrência distribuído, autenticação **JWT / Argon2id** e proteção local de credenciais via **Windows DPAPI**.
* **Observabilidade, Backup & Documentos:** Logs estruturados e rastreamento de performance com **Serilog** (`ILogger<T>`), rotinas automatizadas de backup/restauração e geração de relatórios corporativos em PDF com **QuestPDF**.
* **Qualidade & Testes Automatizados:** Suítes de testes de unidade e de integração ponta a ponta com **xUnit**, **Moq**, **Bogus**, **Shouldly** e banco real em containers via **Testcontainers**.
* **Engenharia Assistida por IA:** Uso estratégico de **engenharia de contexto/prompt**, **MCP** (*Model Context Protocol*) e **RAG** (*Retrieval-Augmented Generation*) para acelerar ciclos de desenvolvimento, revisão arquitetural, automação de testes e integrações aplicadas ao ecossistema .NET.

---

### Projeto em Destaque

### [WestmarchBook - Sistema de Gestão Bibliotecária](https://github.com/m4tc0des/WestmarchBook)

Sistema em produção desenvolvido para informatizar o acervo, controle de exemplares, leitores, empréstimos, devoluções e relatórios da **Biblioteca Comunitária Filarmônica 30 de Junho**, composto por uma Web API em **.NET 10** e um cliente desktop Windows em **.NET MAUI**.

* **Arquitetura, MySQL & Interoperabilidade em Rede:** Estruturado em **Clean Architecture** com *Use Cases* isolados e persistência em **MySQL**. Suporta operação simultânea multi-terminal na rede local (**Servidor + Terminais**) com locks distribuídos no banco (`GET_LOCK` / `RELEASE_LOCK`) para impedir empréstimos concorrentes do mesmo exemplar físico e cadastros duplicados.
* **Engenharia Desktop & Segurança Operacional:** Interface projetada para agilidade no atendimento de balcão, busca paginada, gerador padronizado de Número de Registro com `RandomNumberGenerator`, compartilhamento centralizado de imagens via SMB com tolerância a falhas de rede, bloqueio rápido de estação (`F2`), trava de instância única no Windows e cofre de credenciais via **DPAPI** (sem senhas expostas em arquivos de configuração).
* **Backup Automatizado, Relatórios & Observabilidade:** Central própria de backup (`mysqldump` integrado ao Agendador de Tarefas do Windows com cópia para múltiplos destinos), pré-visualização e emissão de 4 relatórios filtráveis em PDF via **QuestPDF**, além de logs rotativos estruturados com **Serilog**.
* **Qualidade & Implantação Automatizada:** Mais de **840 testes automatizados** cobrindo validadores, casos de uso, ViewModels e integração real com MySQL via **Docker / Testcontainers**. Distribuído em instalador **Inno Setup** que provisiona silenciosamente o serviço MySQL, regras de Firewall, compartilhamento de rede, importação de base (`.zip`/`.sql`) e configuração de máquinas Terminais.

---

### Stack Principal

| Categoria | Tecnologias |
| :--- | :--- |
| **Linguagens & Frameworks** | ![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white) ![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![.NET MAUI](https://img.shields.io/badge/.NET_MAUI-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) |
| **Dados & Relatórios** | ![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![Dapper](https://img.shields.io/badge/Dapper-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white) ![QuestPDF](https://img.shields.io/badge/QuestPDF-1E3A8A?style=for-the-badge) |
| **Qualidade & Observabilidade** | ![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Shouldly](https://img.shields.io/badge/Shouldly-239120?style=for-the-badge) ![FluentValidation](https://img.shields.io/badge/FluentValidation-00599C?style=for-the-badge) ![Serilog](https://img.shields.io/badge/Serilog-222222?style=for-the-badge) |
| **Ferramentas & Infra** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Inno Setup](https://img.shields.io/badge/Inno_Setup-2C3E50?style=for-the-badge) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white) |
| **IA & Integrações** | ![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-412991?style=for-the-badge) ![RAG](https://img.shields.io/badge/RAG-0F766E?style=for-the-badge) ![MCP](https://img.shields.io/badge/MCP-1F2937?style=for-the-badge) |

---

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)]([https://www.linkedin.com/in/SEU_LINKEDIN](https://www.linkedin.com/in/mateus-silva-98a16b269/))
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/m4tc0des)
