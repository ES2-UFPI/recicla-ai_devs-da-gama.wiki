# Visão Geral

O **ReciclaAI** é uma plataforma web responsiva que conecta **produtores**, **coletores** e **receptores** de resíduos recicláveis. Seu propósito é incentivar a reciclagem por meio de **recompensas**, **transparência no processo** e **métricas de impacto socioambiental**.

A arquitetura do sistema foi projetada para ser **modular**, **escalável** e de **fácil manutenção**, organizada em uma abordagem **top-down**, contemplando a divisão em **módulos/subsistemas** e as regras de comunicação entre eles.

---
```mermaid
%% Diagrama de Arquitetura Otimizado para o ReciclaAI
graph TD
    %% Bloco 1: Cliente
    subgraph Cliente [Cliente / Navegador]
        U[Usuário]
        V(View)
    end

    U -- Interage com --> V

    %% Bloco 2: Backend, agora contendo a Service Layer
    subgraph Backend [Backend API]
        C(Controller)
        S(Service)
        M(Model - ODM)

        %% A Service Layer agora vive DENTRO do Backend, que é seu lugar lógico
        subgraph SL [Service Layer]
            direction LR
            ModUsuarios[Módulo de Usuários]
            ModResiduos[Módulo de Resíduos]
            ModLogistica[Módulo de Logística]
            ModRecompensas[Módulo de Recompensas]
            ModRelatorios[Módulo de Relatórios]
        end

        %% Definindo o fluxo interno do Backend
        C -- Chama Funções --> S
        S -- Contém e Orquestra --> SL
        S -- Utiliza --> M
    end

    %% Bloco 3: Dependências Externas
    subgraph Persistencia [Banco de Dados]
        DB[(MongoDB)]
    end
    
    subgraph SE [Serviços Externos]
        GeoAPI(API de Mapas/Geo)
        NotifyAPI(API de Notificações)
    end

    %% Conexões com as dependências externas
    M -- Executa Queries --> DB
    S -- Integra --> SE
    
    %% Ligação principal do Cliente para o Backend
    V -- "Requisições HTTPS <br> (REST API com JWT)" --> C
```
---

## Padrão Arquitetural

O sistema adota uma **adaptação do padrão MVC (Model-View-Controller)**, expandido para **View - Controller - Service - Model**.  

Essa variação transforma o MVC clássico em uma **arquitetura em camadas**, separando de forma clara a responsabilidade de cada parte:  

- **View**: camada de apresentação, responsável pela interface com o usuário (web responsiva).  
- **Controller**: camada de orquestração, que recebe as requisições da View, valida dados de entrada e delega o processamento para a camada de serviços.  
- **Service**: camada adicional criada para conter a **lógica de negócios** do sistema, evitando que os Controllers fiquem sobrecarregados (“controllers gordos”). Essa camada promove **reutilização**, **desacoplamento** e **clareza** no fluxo de regras do domínio.  
- **Model**: camada responsável pela persistência de dados e interação com o banco de dados.  

Essa adaptação garante **maior organização** e prepara o sistema para futuras integrações com outros módulos ou serviços externos.

---

## Organização em Módulos/Subsistemas

O ReciclaAI é dividido em módulos principais, cada um encapsulando responsabilidades específicas:

- **Módulo de Usuários**: cadastro, autenticação e gerenciamento de perfis (produtores, coletores, receptores).  
- **Módulo de Resíduos**: registro, categorização e acompanhamento dos resíduos recicláveis.  
- **Módulo de Logística**: intermediação entre coletores e receptores, incluindo agendamento de coletas.  
- **Módulo de Recompensas**: atribuição e controle de pontos/recompensas aos usuários.  
- **Módulo de Relatórios e Métricas**: geração de indicadores socioambientais e dashboards.  

> Nem todos os módulos estarão disponíveis para todos os usuários. O acesso será controlado de acordo com o perfil (ex.: coletores não terão acesso ao módulo de recompensas de gestão, receptores não terão acesso ao gerenciamento de logística).

---

## Comunicação entre Camadas

A comunicação entre as camadas internas do sistema seguirá o princípio da **separação de responsabilidades**, ocorrendo de forma **unidirecional**:  

`View → Controller → Service → Model`

Todas as comunicações HTTP entre camadas internas e serviços de terceiros ocorrerão de forma **segura via HTTPS**, garantindo confidencialidade e integridade dos dados.  
A autenticação e autorização de usuários será realizada por meio de **tokens JWT**, mantendo o controle de acesso seguro a cada módulo.

---

## Bibliotecas e Integrações de Terceiros

Ainda estamos avaliando o conjunto de bibliotecas e serviços de terceiros que serão utilizados. Entre as opções consideradas:  

- **Framework de Interface**: [React](https://react.dev/) para a camada **View**.  
- **Serviços de Notificação**: e-mail, push ou WhatsApp Business API para comunicação com usuários.  
- **Serviços de Geolocalização/Mapas**: Google Maps API ou Mapbox para facilitar a logística de coleta.  
- **ODM (Object Document Mapper)**: como **Beanie** (baseado em Pydantic e Motor) para abstração da persistência de dados no **MongoDB**.  

A definição final será registrada na documentação assim que consolidada pela equipe.

# Detalhamento dos Módulos
* Autenticação e Autorização

# Diagrama de Implantação

# Definição Tecnológica
O projeto do ReciclaAI será implementado com as seguintes tecnologias:

| Camada                | Tecnologia | Linguagem / Modelo de Dados       |
|-----------------------|------------|-----------------------------------|
| **Frontend (Cliente)**| React      | TypeScript                        |
| **Backend (API)**     | FastAPI    | Python                            |
| **Banco de Dados**    | MongoDB    | NoSQL (orientado a documentos)    |
