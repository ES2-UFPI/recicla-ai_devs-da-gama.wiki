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
- **Módulo de Recompensas e Gamificação**: atribuição e controle de pontos/recompensas aos usuários.  
- **Módulo de Comunicação e Notificações**: chat em tempo real, notificações de coleta e denúncias.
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

O detalhamento dos módulos trás descrição e definição das funcionalidade providas por cada módulo.

## Módulo de Usuários

Esse módulo é responsável pelo cadastro, autenticação e gerenciamento de perfis (produtores, coletores, receptores).

### Diagrama de Classe 

```mermaid
classDiagram
    direction LR

    %% DTOs
    class UserCreateDTO {
        +name: str
        +email: str [0..1]
        +phone: str [0..1]
        +password: str
        +role: "producer|collector|receiver"
    }

    class UserResponseDTO {
        +id: str
        +name: str
        +role: str
    }

    class LoginDTO {
        +email_or_phone: str
        +password: str
    }

    class TokenDTO {
        +access_token: str
        +refresh_token: str
        +expires_in: int
    }

    %% Entidade de domínio
    class User {
        +id: str
        +name: str
        +email: str
        +phone: str
        +password_hash: str
        +role: str
        +profile: dict
    }

    %% Builders
    class UserBuilder {
        -dto: UserCreateDTO
        +normalize_common()
        +build() User
    }

    class ProducerBuilder {
        +address: str
        +is_business: Optional [bool]
        +cnpj: Optional [str]
        +build() User
    }

    class CollectorBuilder {
        +license_plate: Optional [str]
        +accepted_material: Optional [list [str] ]
        +build() User
    }

    class ReceiverBuilder {
        +address: str
        +accepted_material: Optional [list [str] ]
        +build() User
    }

    class UserFactory {
        +get_builder(dto: UserCreateDTO) UserBuilder
    }

    %% Repositório e serviços
    class UserRepository {
        +insert(user: User) User
        +exists(email/phone): bool
        +find_by_credentials(email_or_phone, password): User
    }

    class UserService {
        +create_user(dto: UserCreateDTO) User
        +get_user(id: str) User
    }

    class AuthService {
        +login(dto: LoginDTO) TokenDTO
        +validate_token(token: str) User
    }

    %% Relações
    UserService --> UserFactory : usa
    UserFactory --> UserBuilder : retorna
    UserBuilder <|-- ProducerBuilder
    UserBuilder <|-- CollectorBuilder
    UserBuilder <|-- ReceiverBuilder
    UserService --> UserRepository : persiste
    AuthService --> UserRepository : consulta
    UserService --> UserCreateDTO : recebe
    UserService --> UserResponseDTO : retorna
    AuthService --> LoginDTO : recebe
    AuthService --> TokenDTO : retorna
    UserRepository --> User
    UserBuilder --> User
```

### Funcionalidade: Cadastro

### Funcionalidade: Login/Autenticação

## Módulo de Logística

O **Módulo de Logística** organiza e intermedeia o processo de coleta entre **Produtores** (quem cadastra os resíduos), **Coletores** (quem recolhem os resíduos) e **Receptores** (quem recebem os resíduos).

Principais responsabilidades:
- **Agendamento de coleta** pelo Produtor, vinculado a resíduos cadastrados.
- **Escolha de coleta** pelo Coletor, que visualiza pontos disponíveis e aceita a coleta.
- **Execução e rastreamento da coleta**, com mudança de estados (Pendente → Em Andamento → Concluída) modelada pelo padrão **State**.
- **Histórico de coletas**, consultável por Produtores e Coletores.
- **Notificações em tempo real**, aplicando o padrão **Observer** (via um serviço externo de notificações).

Interações externas importantes:
- **Módulo de Usuários** (referência a produtor/coletor/receptor).
- **Módulo de Resíduos** (referência aos resíduos envolvidos).
- **Serviço externo de notificações** (API para push/e-mail/alertas).

---

### Funcionalidades 
- Agendamento de Coleta (Produtor).
- Escolhimento/Reserva de Coleta (Coletor).
- Início / Finalização da Coleta (Coletor) e registro do rastreamento.
- Histórico de Coletas (Produtor e Coletor).
- Notificações em eventos relevantes (novo agendamento, coleta aceita, coleta concluída).

---

### Diagrama de Classe

```mermaid
---
config:
  layout: elk
---
classDiagram
    direction LR
    class Agendamento {
        +id: string
        +dataHora: datetime
        +status: string
        +criar()
        +cancelar()
    }
    class Coleta {
        +id: string
        +dataHora: datetime
        +local: string
        +status: string
        +iniciar()
        +finalizar()
        +cancelar()
        +notificarMudanca()
    }
    class EstadoColeta {
        <<interface>>
        +iniciar(coleta)
        +finalizar(coleta)
        +cancelar(coleta)
    }
    class Pendente
    class EmAndamento
    class Concluida
    class Residuo {
        +id: string
    }
    class User {
        +id: string
        +role: string  // producer | collector | receiver
    }
    class NotificationService {
        +enviarNotificacao(destinatarioId, mensagem)
    }
    Agendamento --> User : criadoPor (role=producer)
    Agendamento --> Residuo : refere-se a
    Agendamento "1" --> "0..1" Coleta : gera
    Coleta --> User : executadaPor (role=collector)
    Coleta --> User : entreguePara (role=receiver)
    Coleta --> Residuo : contém
    Coleta --> EstadoColeta : estado atual
    EstadoColeta <|-- Pendente
    EstadoColeta <|-- EmAndamento
    EstadoColeta <|-- Concluida
    Coleta ..> NotificationService : notifica

```

O diagrama apresenta os elementos principais do módulo e suas interações:

- **Agendamento** representa a intenção inicial de coleta, criada por um *usuário com papel de Produtor*.  
  Ele referencia o **Residuo** a ser coletado e pode gerar uma **Coleta** quando um *Coletor* a aceita.  

- **Coleta** encapsula o processo em execução. Ela é associada:  
  - a um **Coletor**, responsável por executá-la;  
  - a um **Receptor**, que recebe os resíduos;  
  - e a um ou mais **Resíduos** incluídos no processo.  

- O ciclo de vida da coleta é controlado por diferentes estados (`Pendente`, `EmAndamento`, `Concluida`), que implementam a interface **EstadoColeta**.  
  Essa modelagem aplica o **padrão State**, permitindo que cada estado defina comportamentos específicos para iniciar, finalizar ou cancelar uma coleta.  

- Sempre que ocorre uma mudança de status, a **Coleta** aciona o **NotificationService**, que é responsável por enviar mensagens aos usuários envolvidos.  
  Essa comunicação representa o uso do **padrão Observer**, adaptado para a arquitetura do sistema, em que o serviço de notificações desempenha o papel de observador/dispatcher.  

---

### Funcionalidade: Agendar Coleta (Produtor)


***


### Funcionalidade: Fluxo de Execução da Coleta (Coletor)

---

Em resumo, o módulo organiza a logística de coletas com separação clara de responsabilidades:  
- *Agendamento* como ponto de partida,  
- *Coleta* como processo em execução,  
- *EstadoColeta* garantindo consistência no ciclo de vida,  
- *NotificationService* garantindo que todos os usuários envolvidos sejam informados de forma reativa.


# Diagrama de Implantação

O diagrama de implantação mostra como cada componente do sistema ReciclaAI é mapeado fisicamente e como eles se comunicam, garantindo requisitos funcionais e não funcionais.

## Descrição textual

1. **Frontend (App React)**  
   - Build estático do React hospedado em uma plataforma como **Vercel**, entregue via **CDN**.  
   - Executado no navegador do usuário, renderizando a interface e fazendo requisições HTTPS ao backend.

2. **Backend (API FastAPI)**  
   - Containerizado com **Docker**, hospedado em serviços como **Render** ou equivalentes.  
   - Recebe requisições do frontend, processa lógica de negócio e interage com banco de dados e APIs externas.

3. **Banco de Dados (MongoDB Atlas)**  
   - Banco NoSQL orientado a documentos.  
   - Armazena usuários, resíduos, coletas, recompensas e histórico.  
   - O backend se conecta de forma segura (TLS/SSL).

4. **Serviços de Terceiros**  
   - **API de Mapas**: para exibir pontos de coleta.  
   - **API de Notificações**: para alertas e push notifications.

> Nota: o backend será containerizado para facilitar deploy; frontend e MongoDB não precisam necessariamente estar em container para produção.

## Diagrama Mermaid

```mermaid
graph LR
    %% Bloco 1: O cliente que acessa a aplicação
    subgraph user_device [Dispositivo do Usuário]
        browser["Navegador Web <br> Executa o App React"]
    end

    %% Bloco 2: Plataforma que serve o Frontend
    subgraph fe_platform [Plataforma de Frontend]
        react_app["</> Arquivos Estáticos <br> Build do React"]
    end

    %% Bloco 3: Plataforma que executa o Backend
    subgraph be_platform [Plataforma de Backend]
        api_container["Container API (FastAPI)"]
    end

    %% Bloco 4: Plataforma de Banco de Dados (DBaaS)
    subgraph db_platform [Banco de Dados]
        db_cluster["MongoDB Atlas"]
    end

    %% Bloco 5: Serviços externos que a API consome
    subgraph third_party [Serviços de Terceiros]
        maps_api["API de Mapas"]
        notifications_api["API de Notificações"]
    end

    %% Conexões e fluxo de comunicação
    browser <-- "1. Carrega o site via CDN <br> (HTTPS)" --> react_app
    browser -- "2. Faz requisições à API <br> (HTTPS/REST)" --> api_container
    api_container -- "3. Conexão Segura <br> (TLS)" --> db_cluster
    api_container -- "4. Requisições <br> (HTTPS)" --> maps_api
    api_container -- "4. Requisições <br> (HTTPS)" --> notifications_api
```

# Definição Tecnológica

Nesta seção são descritas as tecnologias escolhidas para o desenvolvimento do **ReciclaAI**, bem como a justificativa de sua adoção frente aos requisitos funcionais e não funcionais do sistema.

| Camada                | Tecnologia | Linguagem / Modelo de Dados       |
|-----------------------|------------|-----------------------------------|
| **Frontend (Cliente)**| React      | TypeScript                        |
| **Backend (API)**     | FastAPI    | Python                            |
| **Banco de Dados**    | MongoDB    | NoSQL (orientado a documentos)    |

---

## Cliente — React + TypeScript

A camada de apresentação será construída com **React**, utilizando **TypeScript** para tipagem estática.  

- O **React** foi escolhido pelo seu ecossistema maduro, com grande número de bibliotecas que facilitam a implementação de recursos essenciais ao ReciclaAI, como **mapas com pontos de coleta atualizados em tempo real** e **componentes visuais reutilizáveis** (cards, rankings, gráficos, filtros).  
- A possibilidade de **reutilização de componentes** em diferentes páginas traz consistência e acelera o desenvolvimento de telas que compartilham elementos similares (listas, formulários, cards de resíduos e recompensas).  
- Além disso, o uso de **React** abre caminho para uma **futura expansão com React Native**, reaproveitando conhecimentos e parte da lógica do front-end caso se decida lançar um aplicativo mobile nativo.  
- O **TypeScript** adiciona tipagem estática ao JavaScript, reduzindo erros e tornando mais seguro o desenvolvimento de uma aplicação que atende diferentes perfis (produtores, coletores e receptores).

**Resumo**: React + TypeScript foram escolhidos pela **produtividade, reuso, maturidade do ecossistema e possibilidade de evolução futura**.

---

## Backend (API) — FastAPI + Python

O backend será implementado em **FastAPI**, framework moderno para construção de APIs em **Python**.  

- O **FastAPI** permite criar **APIs RESTful** de forma simples, com validação automática de dados (via Pydantic) e **documentação de rotas gerada automaticamente (Swagger UI)**, facilitando o contrato entre front-end e back-end.  
- Outro ponto relevante é o **suporte nativo a WebSockets**, essencial para duas funcionalidades centrais do ReciclaAI: o **chat em tempo real** entre usuários e a **atualização dinâmica de pontos de coleta no mapa**.  
- O **Python** foi escolhido por ser a linguagem de maior familiaridade da equipe, além de possuir uma comunidade ativa e diversas bibliotecas úteis para integrações necessárias (autenticação, envio de e-mails, geração de relatórios em PDF/XLSX, geolocalização, etc.).

**Resumo**: FastAPI + Python oferecem **simplicidade, robustez e produtividade**, atendendo tanto as necessidades de APIs RESTful quanto de comunicação em tempo real.

---

## Banco de Dados — MongoDB (NoSQL)

O **MongoDB** foi adotado como banco de dados pela sua flexibilidade e boa integração com a arquitetura definida.  

- Sua estrutura orientada a documentos (**JSON-like**) se integra naturalmente ao modelo de comunicação da API (REST/JSON), simplificando o desenvolvimento.  
- O MongoDB possui suporte nativo a **consultas geoespaciais**, recurso fundamental para o ReciclaAI exibir e filtrar **pontos de coleta por proximidade**.  
- A equipe já possui **experiência prévia com bancos NoSQL**, o que reduz a curva de aprendizado e acelera as entregas.  
- Sua **escalabilidade horizontal** e esquema flexível permitem evoluir o modelo de dados à medida que novas funcionalidades são incorporadas, sem grandes custos de migração.

**Resumo**: o MongoDB foi escolhido pela **integração natural com JSON, suporte a geolocalização, escalabilidade e pela experiência da equipe com NoSQL**.

---

## Conclusão

A combinação escolhida (React + TypeScript, FastAPI + Python e MongoDB) garante:  
- **Produtividade no desenvolvimento inicial**, aproveitando tecnologias que a equipe domina.  
- **Atendimento direto aos requisitos do sistema**, como chat em tempo real, mapa com pontos de coleta, gamificação e relatórios exportáveis.  
- **Base sólida para evolução futura**, tanto em termos de funcionalidades quanto de escalabilidade.  
