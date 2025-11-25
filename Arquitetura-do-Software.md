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

## Padrões de Projeto Aplicados

O ReciclaAI implementa diversos **padrões de projeto** consolidados para garantir qualidade, manutenibilidade e escalabilidade do código. Abaixo estão listados todos os padrões utilizados no sistema e suas respectivas aplicações:

### 1. Builder Pattern
- **Onde**: Criação de usuários no **Módulo de Usuários**
- **Classes**: `UserBuilder`, `ProducerBuilder`, `CollectorBuilder`, `ReceiverBuilder`
- **Justificativa**: Permite construir objetos User complexos de forma incremental e type-safe, com validações específicas para cada role (produtor, coletor, receptor), evitando construtores sobrecarregados

### 2. Factory Pattern
- **Onde**: Seleção de builders no **Módulo de Usuários** e criação de categorias no **Módulo de Resíduos**
- **Classes**: `UserBuilderFactory` (seleciona builder adequado por role), `CategoriaResiduo.criarResiduo()` (Factory Method)
- **Justificativa**: Centraliza a lógica de criação de objetos, eliminando condicionais espalhados e facilitando a adição de novos tipos

### 3. Repository Pattern
- **Onde**: Camada de persistência em **todos os módulos**
- **Classes**: `UserRepository`, `ResiduoRepository`, `ColetaRepository`, `RankingRepository`, `MessageRepository`, `NotificationRepository`, etc.
- **Justificativa**: Abstrai completamente o acesso ao MongoDB, permitindo fácil substituição do banco de dados sem impactar Services, Controllers ou Views

### 4. State Pattern
- **Onde**: Gerenciamento de estados de coleta no **Módulo de Logística**
- **Classes**: `EstadoColeta` (abstrata), `Pendente`, `EmAndamento`, `Concluida`, `Cancelada`
- **Justificativa**: Encapsula transições de estado complexas com regras específicas, tornando o código limpo e facilitando a adição de novos estados

### 5. Observer Pattern
- **Onde**: Rastreabilidade de resíduos no **Módulo de Resíduos**
- **Classes**: `HistoricoResiduo` registra automaticamente eventos (`CRIADO`, `AGENDADO`, `COLETADO`, `ENTREGUE`)
- **Justificativa**: Garante auditoria completa do ciclo de vida dos resíduos sem acoplamento direto entre componentes, permitindo rastreabilidade transparente

### 6. Adapter Pattern
- **Onde**: **Módulo de Gerenciamento de Dados** (Resíduos) e **Módulo de Mapas** (LocalizarReceptora)
- **Classes**: 
  - `ResiduosPort` (interface) — `HttpResiduosAdapter`, `MockResiduosAdapter`
  - `MapAdapter` (interface) para diferentes provedores de mapas — Leaflet (`map.adapter.ts`)
- **Justificativa**:  Permite trocar provedores externos (API → Mock, Leaflet → Google Maps/Mapbox) sem alterar a lógica de negócio, facilitando testes e manutenção.

### 7. DTO (Data Transfer Object) Pattern
- **Onde**: Camada de comunicação em **todos os módulos**
- **Classes**: `UserCreateDTO`, `UserResponseDTO`, `LoginDTO`, `TokenJWT_DTO`, `MessageCreateDTO`, `NotificationCreateDTO`, etc.
- **Justificativa**: Isola o modelo de domínio da API externa, facilitando validação automática (via Pydantic), versionamento e segurança por design

### Resumo
O projeto implementa **7 padrões de projeto** distintos, garantindo:
- ✅ **Separação de responsabilidades** clara entre camadas
- ✅ **Flexibilidade** para trocar tecnologias e provedores externos
- ✅ **Testabilidade** isolada de cada componente
- ✅ **Manutenibilidade** com código limpo e bem organizado
- ✅ **Escalabilidade** para adicionar novas funcionalidades sem impacto

---

## Bibliotecas e Integrações de Terceiros

### Tecnologias Implementadas

#### **Frontend (Cliente)**
- **Framework de Interface**: [React](https://react.dev/) 19.1.1 com TypeScript 5.9.3 para a camada **View**
- **UI Library**: Material-UI (MUI) 7.3.4 para componentes visuais consistentes e responsivos
- **Roteamento**: React Router DOM 7.9.4 para navegação entre páginas
- **HTTP Client**: Axios 1.12.2 para comunicação com a API backend
- **Mapas**: Leaflet 1.9.4 + React Leaflet 5.0.0 para visualização geoespacial e pontos de coleta
- **Gerenciamento de Datas**: date-fns 4.1.0 + MUI Date Pickers 8.14.1 para manipulação de datas e calendários
- **Build Tool**: Vite 7.1.7 para desenvolvimento rápido e bundling otimizado

#### **Backend (API)**
- **Framework**: FastAPI 0.115.0 para criação de APIs RESTful assíncronas
- **Servidor ASGI**: Uvicorn 0.30.6 com suporte a websockets
- **Validação**: Pydantic 2.11.4 + Pydantic Settings 2.6.1 para schemas e validação de dados
- **Banco de Dados**: Motor 3.6.0 (driver assíncrono para MongoDB) + PyMongo 4.x
- **Autenticação**: PyJWT 2.9.0 + python-jose 3.3.0 para tokens JWT
- **Segurança de Senhas**: Passlib 1.7.4 + Bcrypt 3.2.2 para hashing SHA256
- **Timezone**: pytz 2024.1 para gerenciamento de fusos horários (America/Sao_Paulo)
- **Configuração**: python-dotenv 1.0.0 para variáveis de ambiente

#### **Testes**
- **Framework**: Pytest 8.3.4 para testes unitários e de integração
- **Async**: pytest-asyncio 0.24.0 para suporte a testes assíncronos
- **Mocking**: pytest-mock 3.14.0 para simulação de dependências

#### **Infraestrutura**
- **Containerização**: Docker + Docker Compose para ambiente isolado
- **Banco de Dados**: MongoDB 7.0 (local via Docker) + MongoDB Atlas (cloud opcional via flag `USE_ATLAS`)
- **Versionamento**: Git + GitHub para controle de versão

### Integrações Planejadas (Não Implementadas)

As seguintes integrações foram consideradas no planejamento inicial mas ainda **não foram implementadas**:

#### **Notificações Multi-Canal**
- **E-mail**: SendGrid ou AWS SES para envio de e-mails transacionais
- **Push Notifications**: Firebase Cloud Messaging para notificações mobile/web
- **WhatsApp**: Twilio ou WhatsApp Business API para comunicação via WhatsApp
- **Status**: Adapter Pattern já foi projetado no Módulo de Comunicação, aguardando implementação

#### **ODM Avançado**
- **Beanie**: ODM baseado em Pydantic e Motor para abstração mais elegante do MongoDB
- **Status**: Atualmente usando Motor diretamente com Pydantic models, migração futura facilitada pelo Repository Pattern

#### **Chat em Tempo Real**
- **WebSockets**: Implementação de chat bidirecional via FastAPI WebSockets
- **Status**: Planejado no Módulo de Comunicação, aguardando implementação

# Detalhamento dos Módulos

O detalhamento dos módulos trás descrição e definição das funcionalidade providas por cada módulo.

---
## Módulo de Usuários

Esse módulo é responsável pelo cadastro, autenticação e gerenciamento de perfis (produtores, coletores, receptores).

### Funcionalidades
1. Cadastro de Usuário: criação de conta com perfil de papel (produtor, coletor, receptor)
2. Login/Autenticação: emissão e validação de token de acesso
3. Consulta de Usuário: obtenção de dados de perfil por ID
4. Validação de Unicidade: verificação de e-mail/telefone já existentes
5. Normalização de Dados: padronização de campos comuns (nome, contato)

### Diagrama de Classe 

```mermaid

classDiagram
    direction LR

    %% DTOs
    class UserCreateDTO {
        +name: string
        +email: string [0..1]
        +phone: string [0..1]
        +password: string
        +role: "producer|collector|receiver"
        +cidadeId: string
        +estadoId: string
    }

    class UserResponseDTO {
        +id: string
        +name: string
        +role: string
    }

    class LoginDTO {
        +email_or_phone: string
        +password: string
    }

    class TokenJWT_DTO {
        +access_token: string
        +refresh_token: string
        +expires_in: int
    }

    %% Entidade de domínio
    class User {
        +id: string
        +name: string
        +email: string
        +phone: string
        +password_hash: string
        +role: string
        +cidadeId: string
        +estadoId: string
    }

    %% Builders
    class UserBuilder {
        -dto: UserCreateDTO
        +normalize_common()
        +build() User
    }

    class ProducerBuilder {
        +address: string
        +is_business: Optional [bool]
        +cnpj: Optional [string]
        +points: int
        +ranking: int
        +build() User
    }

    class CollectorBuilder {
        +inventory: list [string]
        +build() User
    }

    class ReceiverBuilder {
        +address: string
        +accepted_material: list [string]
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
        +get_user(id: string) User
    }

    class AuthService {
        +login(dto: LoginDTO) TokenJWT_DTO
        +validate_token(token: string) User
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
    AuthService --> TokenJWT_DTO : retorna
    UserRepository --> User
    UserBuilder --> User
```

### Descrição do Diagrama e Padrões Utilizados

- User: Entidade de domínio com dados base, papel e localização mínima (cidade/estado/país) para integração futura com módulo de Gamificação
- DTOs (UserCreateDTO, UserResponseDTO, LoginDTO, TokenJWT_DTO): isolam o domínio da camada externa, facilitando validação e versionamento da API.
- Builders e Factory (Builder/Factory Pattern):
    - UserBuilder padroniza a criação de usuários; variações específicas (ProducerBuilder, CollectorBuilder, ReceiverBuilder) adicionam dados opcionais sem proliferar construtores.
    - UserFactory retorna o Builder correto conforme o papel, reduzindo condicionais na Service.
- UserRepository (Repository Pattern): abstrai persistência e regras de unicidade (e-mail/telefone).
- Services: UserService orquestra criação e consulta; AuthService autentica e emite tokens, mantendo a lógica de segurança desacoplada.
- Segurança: senha é armazenada como password_hash; emissão/validação de tokens ocorre via AuthService, permitindo troca futura do provedor de identidade.

---

### Funcionalidade: Cadastro
- Objetivo: permitir que uma pessoa crie conta como Produtor, Coletor ou Receptor, validando unicidade e armazenando senha com hash.
- Pré-condições: Informar ao menos nome, credencial de contato (e-mail ou telefone), senha e papel.
- Fluxo (texto, simples):
    1) Usuário preenche dados de cadastro e escolhe o papel
    2) Sistema valida formato e unicidade de e-mail/telefone
    3) Builder/Factory cria a entidade User e normaliza dados comuns
    4) Serviço gera o hash da senha e persiste via repositório
    5) Retorna UserResponseDTO com ID e papel

Diagrama de Atividade:
```mermaid
flowchart TD
A["Preencher dados de cadastro"] --> B["Validar formato e campos obrigatórios"]
B --> C{Dados válidos?}
C -- "Não" --> X["Exibir erros de validação"] --> A
C -- "Sim" --> D["Checar unicidade de e-mail/telefone"]
D --> E{Já existe?}
E -- "Sim" --> Y["Informar conta existente"] --> A
E -- "Não" --> F["Factory seleciona Builder por papel"]
F --> G["Gerar hash da senha e construir User"]
G --> H["Persistir no UserRepository"]
H --> I["Retornar UserResponseDTO"]
```

---

### Funcionalidade: Login/Autenticação
- Objetivo: autenticar por e-mail/telefone e senha, retornando tokens de acesso.
- Pré-condições: Conta previamente criada e ativa.
- Fluxo (texto, simples):
    1) Usuário informa e-mail ou telefone e a senha
    2) AuthService consulta o repositório, valida credenciais e compara hash
    3) Emite TokenJWT_DTO com access_token, refresh_token e expiração
    4) Retorna sucesso; erros: credenciais inválidas ou usuário inexistente

Diagrama de Atividade:
```mermaid
flowchart TD
A["Informar e-mail/telefone e senha"] --> B["Buscar usuário por credencial"]
B --> C{Usuário existe?}
C -- "Não" --> X["Erro: usuário não encontrado"]
C -- "Sim" --> D["Validar senha por hash"]
D --> E{Senha confere?}
E -- "Não" --> Y["Erro: credenciais inválidas"]
E -- "Sim" --> F["Gerar tokens de acesso e refresh"]
F --> G["Retornar TokenJWT_DTO"]
```


---
## Módulo de Resíduo

O **Módulo de Resíduos** gerencia o cadastro, categorização e rastreabilidade dos resíduos recicláveis na plataforma. Ele é o ponto inicial do ciclo, pois cria as entidades que depois serão consumidas pelo Módulo de Logística e pelos módulos de Recompensas e Relatórios.

### Funcionalidades Principais

1. **Criação de Resíduos:** Realizada por usuários com papel de Produtor.
2. **Categorização:** Definir o tipo do resíduo (plástico, vidro, papel, metal etc.), incluindo atributos como preço/kg e descrição.
3. **Persistência e rastreabilidade:** Cada resíduo tem seu histórico de eventos, que registra todas as etapas até a entrega.
4. **Cálculo de valor estimado:** Realizado com base na categoria e quantidade.

### Interações Externas
- **Módulo de Usuários:** identifica o Produtor que cadastrou o resíduo.
- **Módulo de Logística:** consome os resíduos criados para criar agendamentos e coletas.
- **Módulo de Recompensas:** usa resíduos coletados para gerar pontos.
- **Módulo de Relatórios:** consolida os resíduos cadastrados em indicadores socioambientais.

### Diagrama de Classes

```mermaid
---
config:
  layout: elk
---
classDiagram
    direction LR

    class Residuo {
        +id: string
        +quantidade: float
        +dataCadastro: datetime
        +foto: string
        +categoriaId: string
        +produtorId: string
        +calcularValorEstimado(): float
    }

    class CategoriaResiduo {
        +id: string
        +nome: string
        +descricao: string
        +precoPorKg: float
        +criarResiduo(qtd: float, foto: string, produtorId: string): Residuo
    }

    class HistoricoResiduo {
        +id: string
        +residuoId: string
        +acao: AcaoResiduo
        +dataHora: datetime
        +usuarioId: string
        +detalhes: json
    }

    class AcaoResiduo {
        <<enumeration>>
        CRIADO
        AGENDADO
        COLETADO
        ENTREGUE
    }

    class Usuario {
        <<external>>
        +id: string
        +nome: string
        +role: string
    }

    %% Tipos concretos de categorias
    class Plastico {
        +precoPorKg: float
    }

    class Vidro {
        +precoPorKg: float
    }

    class Papel {
        +precoPorKg: float
    }

    class Metal {
        +precoPorKg: float
    }

    class Eletronico {
        +precoPorKg: float
    }

    CategoriaResiduo <|-- Plastico
    CategoriaResiduo <|-- Vidro
    CategoriaResiduo <|-- Papel
    CategoriaResiduo <|-- Metal
    CategoriaResiduo <|-- Eletronico

    Residuo --> CategoriaResiduo : classificadoComo
    Residuo --> HistoricoResiduo : geraEventos
    Residuo --> Usuario : criadoPor
    HistoricoResiduo --> Usuario : realizadoPor
    HistoricoResiduo --> AcaoResiduo : tipo
```

### Classes Principais

**Resíduo**
- Contém dados como quantidade, foto, categoria e o produtorId.
- Método `calcularValorEstimado()` usa o preço da categoria × quantidade.

**CategoriaResiduo**
- Define o tipo de resíduo e seu preço/kg.
- Implementa o padrão Factory Method: o método `criarResiduo()` centraliza a criação de resíduos vinculados a uma categoria específica.
- É especializada em subclasses concretas como Plástico, Vidro, Papel, Metal, Eletrônico.

**HistoricoResiduo**
- Garante rastreabilidade.
- Registra todos os eventos do ciclo de vida de um resíduo, funcionando como uma linha do tempo completa.
- Cada ação relevante gera um registro (`CRIADO`, `AGENDADO`, `COLETADO`, `ENTREGUE`).
- O campo usuarioId referencia quem realizou a ação (Produtor, Coletor ou Receptor).
- O campo detalhes (em formato JSON) armazena dados adicionais, como ID da receptora, endereço ou observações.
- Aqui aplicamos o padrão Observer: sempre que ocorre uma alteração no resíduo, uma entrada é criada no histórico.

### Funcionalidade: Criar Resíduo (Produtor)
- **Objetivo:** permitir que o Produtor cadastre um resíduo no sistema, vinculando-o a uma categoria e deixando-o disponível para futuros agendamentos.

- **Fluxo**:
  1) Produtor acessa a opção “Cadastrar Resíduo” no app.
  2) Preenche informações básicas: quantidade, foto (opcional) e categoria.
  3) O sistema valida os dados.
  4) O sistema utiliza o Factory Method da categoria para criar o objeto Residuo.
  5) O sistema salva o Residuo no banco de dados.
  6) O sistema registra no HistoricoResiduo a ação CRIADO, vinculando ao Produtor.
  7) Resíduo fica disponível no perfil do Produtor e poderá ser associado a agendamentos.

#### Diagrama de Atividade
```mermaid
flowchart TD
A["Início - Produtor seleciona 'Cadastrar Resíduo'"] --> B["Preencher informações: quantidade, foto, categoria"]
B --> C["Validar dados"]
C -->|Dados inválidos| D["Exibir mensagem de erro e solicitar correção"]
C -->|Dados válidos| E["Categoria cria Resíduo (Factory Method)"]
E --> F["Salvar Residuo no banco"]
F --> G["Registrar evento 'CRIADO' em HistoricoResiduo"]
G --> H["Resíduo disponível no perfil do Produtor"]
H --> I["Fim"]
```

### Funcionalidade: Registrar Entrega (Coletor → Receptor)
- **Objetivo**: registrar a etapa final do ciclo do resíduo, quando o Coletor entrega os resíduos coletados a uma Receptora.

- **Fluxo**: 
  1) Coletor acessa sua lista de resíduos em andamento.
  2) Seleciona um resíduo que deseja entregar.
  3) O app mostra uma lista de Receptoras disponíveis, filtradas por tipo de resíduo aceito.
  4) Coletor seleciona a receptora desejada (endereço ou link para rota externa).
  5) Ao chegar, Coletor confirma a entrega no app.
  6) O sistema valida a ação (resíduo realmente em andamento).
  7) O sistema registra no `HistoricoResiduo` a ação `ENTREGUE`, com dados da receptora (em detalhes).
  8) O sistema atualiza status interno do resíduo para entregue (para fins de relatório e recompensas).

#### Diagrama de Atividade
```mermaid
flowchart TD
A["Início - Coletor acessa resíduos em andamento"] --> B["Selecionar resíduo para entrega"]
B --> C["Listar receptoras compatíveis"]
C --> D["Selecionar receptora"]
D --> E["Deslocamento até a receptora (fora do app)"]
E --> F["Confirmar entrega no app"]
F --> G["Validar resíduo e receptora"]
G -->|Inválido| H["Exibir erro - ação não permitida"]
G -->|Válido| I["Registrar evento 'ENTREGUE' em HistoricoResiduo (detalhes: receptora, local, data/hora)"]
I --> J["Atualizar status interno do resíduo para entregue"]
J --> K["Fim"]
```

---
## Módulo de Logística

O **Módulo de Logística** é responsável por gerenciar todo o processo de coleta de resíduos, desde o agendamento inicial pelo Produtor até a execução pelo Coletor. Atua como intermediário entre os diferentes atores do sistema, coordenando a comunicação e o fluxo de trabalho.

### Funcionalidades Principais

1. **Agendamento de Coleta**: Produtores definem disponibilidades flexíveis para coleta
2. **Aceitação de Coleta**: Coletores escolhem e reservam coletas disponíveis
3. **Execução da Coleta**: Controle do ciclo de vida com estados bem definidos *(State Pattern)*
4. **Sistema de Notificações**: Comunicação em tempo real entre os atores *(Adapter Pattern)*
5. **Visualização no Mapa**: Exibição de pontos de coleta disponíveis *(Adapter Pattern)*
6. **Histórico de Coletas**: Rastreamento das operações logísticas realizadas

### Diagrama de Classes

```mermaid
---
config:
  layout: elk
---
classDiagram
    direction LR
    
    class Agendamento {
        +id: string
        +produtor_id: string
        +residuos_ids: string[]
        +disponibilidade: DisponibilidadeColeta[]
        +local: string
        +status: StatusAgendamento
        +observacoes: string
        +criar()
        +cancelar()
        +marcarComoAceito()
        +reativar()
        +verificarDisponibilidade(dataHora: datetime): boolean
    }
    
    class DisponibilidadeColeta {
        +diasSemana: string[]
        +horarioInicio: time
        +horarioFim: time
        +dataLimite: date
        +ativo: boolean
    }
    
    class Coleta {
        +id: string
        +agendamento_id: string
        +produtor_id: string
        +coletor_id: string
        +residuos_ids: string[]
        +dataHoraInicio: datetime
        +dataHoraFim: datetime
        +local: string
        +observacoes: string
        +estado: EstadoColeta
        +iniciar()
        +finalizar()
        +cancelar()
        +notificarMudancaEstado()
    }
    
    class EstadoColeta {
        <<abstract>>
        +iniciar(coleta: Coleta): boolean
        +finalizar(coleta: Coleta): boolean
        +cancelar(coleta: Coleta): boolean
        +getStatusName(): string
    }
    
    class Pendente {
        +iniciar(coleta: Coleta): boolean
        +getStatusName(): string
    }
    
    class EmAndamento {
        +finalizar(coleta: Coleta): boolean
        +cancelar(coleta: Coleta): boolean
        +getStatusName(): string
    }
    
    class Concluida {
        +getStatusName(): string
    }
    
    class Cancelada {
        +getStatusName(): string
    }
    
    class NotificationAdapter {
        <<interface>>
        +enviarNotificacao(destinatarioId: string, mensagem: string, tipo: string): boolean
    }
    
    class NotificationService {
        -adapter: NotificationAdapter
        +enviarNotificacao(destinatarioId: string, mensagem: string, tipo: string): boolean
        +setAdapter(adapter: NotificationAdapter): void
    }
    
    class MapAdapter {
        <<interface>>
        +obterPontosColeta(bounds: GeoArea): ColetaPoint[]
        +exibirPonto(ponto: ColetaPoint): boolean
        +removerPonto(pontoId: string): boolean
    }
    
    class MapService {
        -adapter: MapAdapter
        +carregarPontosColeta(bounds: GeoArea): ColetaPoint[]
        +adicionarPonto(ponto: ColetaPoint): boolean
        +removerPonto(pontoId: string): boolean
        +setAdapter(adapter: MapAdapter): void
    }
    
    %% Classes externas (outros módulos)
    class User {
        <<external>>
        +id: string
        +role: string
    }
    
    class Residuo {
        <<external>>
        +id: string
        +tipo: string
    }
    
    %% Relacionamentos
    Agendamento "1" --> "0..1" Coleta : gera
    Agendamento "1" --> "1..*" DisponibilidadeColeta : possui
    Agendamento "1" --> "1" User : criadoPor(producer)
    Agendamento "1" --> "1..*" Residuo : inclui
    
    Coleta "1" --> "1" User : executadaPor(collector)
    Coleta "1" --> "1..*" Residuo : transporta
    Coleta "1" --> "1" EstadoColeta : estado
    
    EstadoColeta <|-- Pendente
    EstadoColeta <|-- EmAndamento
    EstadoColeta <|-- Concluida
    EstadoColeta <|-- Cancelada
    
    NotificationService --> NotificationAdapter

    MapService --> MapAdapter
    
    Coleta ..> NotificationService : usa
    Agendamento ..> NotificationService : usa
    Coleta ..> MapService : usa
```

### **Classes Principais**

**Agendamento**
- Representa a **solicitação de coleta** criada pelo Produtor (analogia: solicitação de corrida no Uber)
- Utiliza estrutura NoSQL flexível com array de `DisponibilidadeColeta` para horários complexos
- **StatusAgendamento**: enum simples ("pendente", "aceito", "cancelado") pois tem transições lineares
- Método `verificarDisponibilidade()` valida se uma data/hora está dentro das janelas definidas
- **Apenas o Produtor pode cancelar** um agendamento pendente
- Método `reativar()` permite que agendamentos voltem ao estado "pendente" quando uma coleta aceita é cancelada

**DisponibilidadeColeta**
- Objeto embarcado (NoSQL) que define janelas temporais flexíveis
- Permite cenários como "segunda, quarta e sexta das 08:00 às 12:00"
- Atributo `ativo` permite desativação temporária sem perda de dados

**Coleta**
- Representa a **execução efetiva da coleta** após aceite pelo Coletor (analogia: corrida em andamento no Uber)
- **Aplica o padrão State** através do atributo `estado: EstadoColeta` que mantém **referência ao objeto estado atual**
- Métodos públicos (`iniciar()`, `finalizar()`, `cancelar()`) delegam para o estado atual
- **Ambos Produtor e Coletor podem cancelar** uma coleta em andamento
- Quando cancelada, **reativa automaticamente o agendamento original** para novo aceite

### **Padrões de Projeto Implementados**

**EstadoColeta (Classe Abstrata)**
- **Implementação do State Pattern**: O estado é persistido como **referência ao objeto estado concreto**
- **Estados específicos**:
  - **Pendente**: Permite apenas `iniciar()` → transiciona para `EmAndamento`
  - **EmAndamento**: Permite `finalizar()` → `Concluida` ou `cancelar()` → `Cancelada`
  - **Concluida/Cancelada**: Estados finais, apenas `getStatusName()`
- **Quando cancelada**: Além de mudar o estado, chama `agendamento.reativar()` para permitir novo aceite

**NotificationService com Adapter Pattern**
- **NotificationAdapter**: Interface que define contrato para envio de notificações
- **Benefícios**: Permite trocar provedores (SendGrid → AWS SES) sem alterar código de negócio
- **NotificationService**: Classe principal que usa o adapter, permitindo troca em runtime

**MapService com Adapter Pattern**
- **MapAdapter**: Interface para operações de mapa (exibir/remover pontos, obter área)
- **Benefícios**: Permite experimentar diferentes provedores de mapa sem reescrever lógica
- **MapService**: Centraliza operações de mapa, delegando para adapter configurado

### **Classes Externas**

**User e Residuo**
- Marcadas com estereótipo `<<external>>` indicando pertencerem a outros módulos
- Atributos mínimos para contexto (`id`, `role`, `tipo`)
- Relacionamentos explícitos mostram cardinalidades e responsabilidades
- Comunicação via IDs para baixo acoplamento

### **Dinâmica do Sistema (Analogia Uber)**

1. **Agendamento = Solicitação de Corrida**
   - Produtor cria agendamento (status: "pendente")
   - Fica visível no mapa para coletores durante disponibilidades
   - **Apenas produtor pode cancelar** neste estágio

2. **Coleta = Corrida Aceita**
   - Coletor aceita → cria `Coleta` (estado: Pendente)
   - Agendamento muda para "aceito"
   - **Ambos podem cancelar** a partir deste ponto
   - **Se cancelada**: coleta vai para "Cancelada" + agendamento volta para "pendente"

3. **Execução = Corrida em Andamento**
   - Coletor inicia → estado muda para "EmAndamento"
   - Coletor finaliza → estado muda para "Concluida"

---

### Funcionalidade: Agendar Coleta (Produtor)
- **Objetivo**: permitir que o Produtor agende a coleta de seus resíduos informando local e janelas de disponibilidade.
- **Fluxo**:
  1) Produtor seleciona os resíduos que deseja descartar
  2) Define o local de coleta e as disponibilidades de data/horário
  3) Confirma os dados
  4) Sistema cria o Agendamento (status = "pendente")
  5) MapService adiciona ponto no mapa para coletores visualizarem nas janelas informadas

#### Diagrama de Atividade:
```mermaid
flowchart TD
A["Selecionar resíduos"] --> B["Definir local e disponibilidades"]
B --> C["Revisar e confirmar"]
C --> D["Criar Agendamento - status pendente"]
D --> E["MapService adiciona ponto no mapa durante disponibilidade"]
E --> F["Fim"]
```

### Funcionalidade: Fluxo de Execução da Coleta (Coletor)

- **Pré-condições**: Coletor autenticado; coletas disponíveis no mapa.
- **Fluxo**:
  1) Coletor visualiza pontos através do MapService
  2) Seleciona um ponto e consulta detalhes
  3) Aceita a coleta no app → cria objeto Coleta (estado: Pendente)
  4) Sistema atualiza agendamento para "aceito" e notifica produtor via NotificationService
  5) MapService remove ponto do mapa (não disponível para outros coletores)
  6) Coletor se desloca até o local (fora do app)
  7) No local, inicia coleta → estado muda para "EmAndamento"
  8) Confere os resíduos e decide: concluir (→ "Concluida") ou cancelar (→ "Cancelada" + agendamento reativado)

#### Diagrama de Atividade

```mermaid
flowchart TD
A["MapService: visualizar coletas disponíveis"] --> B["Ver detalhes do ponto"]
B --> C["Aceitar coleta - criar Coleta estado Pendente"]
C --> D["Agendamento vira 'aceito' + NotificationService notifica produtor"]
D --> E["MapService remove ponto do mapa"]
E --> F["Deslocar-se até o local - fora do app"]
F --> G["Iniciar coleta - estado EmAndamento"]
G --> H{"Resíduos conferem?"}
H -- "Sim" --> I["Concluir coleta - estado Concluida"]
H -- "Não" --> J["Cancelar coleta - estado Cancelada + reativar agendamento"]
I --> K["Fim"]
J --> K["Fim"]
```

---

**Resumo**: O módulo organiza a logística com separação clara de responsabilidades, aplicando padrões State e Adapter para flexibilidade e manutenibilidade. A dinâmica Produtor-Coletor segue o modelo Uber, garantindo fluxo intuitivo e controle adequado de cancelamentos.

---
## Módulo de Recompensas e Gamificação

O Módulo de Recompensas e Gamificação é responsável por gerenciar o sistema de pontuação, converter coletas em recompensas tangíveis e classificar os usuários (produtores) em sistemas de ranking para incentivar a reciclagem.

### Funcionalidades Principais

- **Sistema de Pontuação**: Conversão de volume de material reciclável em pontos.
- **Catálogo de Recompensas**: Menu de prêmios e benefícios para resgate com pontos.
- **Ranking e Leaderboards**: Classificações competitivas em diferentes níveis.
- **Conquistas e Medalhas**: Emblemas virtuais por atingir marcos específicos.
- **Sistema de Níveis**: Progressão com benefícios conforme a acumulação de pontos.

### Interações Externas

- **Coleta e Descarte**: Consome os dados de coleta para calcular e atribuir pontos (Com o modelo de State para facilitar a visualização e acompanhamento dos eventos).
- **Perfil do Produtor**: Atualiza e exibe progresso, conquistas e ranking do usuário.
- **Catálogo**: Disponibiliza itens para resgate, gerenciando a troca por pontos.
- **Notificações**: Solicita o envio de alertas sobre conquistas, níveis e recompensas (Fazendo o uso do modelo Adapter para facilitar a mudança das ferramentas de notificação, caso necessário).

---

### Diagrama de Classes

```mermaid
classDiagram
    class User {
        <<external>>
        +String id
        +String nome
        +String cidadeId
        +String estadoId
        +String paisId
        +int points
        +adicionarPontos(int quantidade)
    }

    class Coleta {
        <<external>>
        +String id
        +String usuarioId
        +String[] residuos_ids
        +double quantidade
        +datetime dataHoraInicio
        +datetime dataHoraFim
        +calcular()
    }

    class Residuo {
        
        <<external>>
        +String id
        +String tipo
    }

    class Ranking {
        +String localId
        +String tipo
        +Map~String, int~ pontuacoes
        +atualizarRanking(String usuarioId, int pontos)
        +obterPosicao(String usuarioId)
    }

    class Recompensa {
        +String id
        +String titulo
        +String descricao
        +int custoPontos
        +boolean disponivel
        +resgatar(User usuario)
    }

    class Local {
        +String id
        +String nome
        +String tipo
    }

    User "1" -- "*" Coleta : realiza
    User "1" -- "*" Recompensa : resgata
    Coleta "1" -- "1" Residuo : contém
    Ranking "1" -- "1" Local : referencia
    User "1" -- "3" Local : pertence (cidade, estado, país)
    
    Ranking --> User : atualiza
    Recompensa --> User : debita pontos
    Coleta --> Residuo : usa taxa para cálculo
```

- **Usuario → Coleta**: Um usuário pode realizar múltiplas coletas
- **Usuario → Recompensa**: Um usuário pode resgatar múltiplas recompensas
- **Coleta → Residuo**: Cada coleta está associada a um tipo de resíduo específico
- **Ranking → Local**: Cada ranking está associado a um local (cidade, estado ou país)
- **Usuario → Local**: O usuário pertence a uma cidade, estado e país específicos
- **Coleta**: Calcula pontos automaticamente com base no resíduo e quantidade
- **Ranking**: Mantém pontuações agregadas por localidade
- **Recompensa**: Gerencia o resgate e dedução de pontos do usuário

---

### Classes Principais:

#### Usuário:
- Armazena os dados do produtor, incluindo sua localização (cidadeId, estadoId, paisId) e pontuação total.
- Método adicionarPontos(int quantidade) credita pontos ao total do usuário e aciona a atualização dos rankings.

#### Coleta
- Registra cada transação de entrega de recicláveis, associando um usuário, um resíduo e uma quantidade.
- Método calcularPontos() calcula os pontos da coleta com base na quantidade × taxaConversaoPontos do resíduo.

#### Recompensa
- Representa um item ou benefício disponível para resgate no catálogo.
- Método resgatar(Usuario usuario) verifica se a recompensa está disponível e se o usuário tem pontos suficientes, então debita os pontos e finaliza o resgate.

---

### Funcionalidade: Registrar Coleta e Atribuir Pontos (Sistema)

**Objetivo**: Calcular e creditar pontos ao usuário automaticamente quando uma coleta for confirmada, atualizando seus rankings.

**Fluxo**:

1. O sistema detecta que uma coleta foi confirmada (status alterado para "RECOLHIDO").
2. O sistema recupera os dados da coleta: residuoId e quantidade.
3. O sistema consulta a taxaConversaoPontos do resíduo na tabela Residuo.
4. O sistema calcula os pontos: pontos = quantidade * taxaConversaoPontos.
5. O sistema chama usuario.adicionarPontos(pontos)
6. O sistema atualiza todos os rankings (cidadeId, estadoId, paisId) do usuário com os novos pontos.
7. O sistema verifica e desbloqueia conquistas associadas a marcos de pontos ou volume.

#### Diagrama de Atividade

```mermaid
flowchart TD
    A[Início: Coleta Confirmada] --> B[Recuperar dados da coleta:<br>residuoId, quantidade]
    B --> C[Consultar taxaConversaoPontos<br>do Resíduo]
    C --> D[Calcular pontos:<br>pontos = quantidade * taxa]
    D --> E[Chamar usuario.adicionarPontos<br>pontos]
    E --> F[Atualizar rankings:<br>cidade, estado, país]
    F --> G[Verificar conquistas<br>e marcos atingidos]
    G --> H{Foi atingido<br>algum marco?}
    H -- Não --> I[Fim do processo]
    H -- Sim --> J[Atribuir medalha<br>ao usuário]
    J --> K[Enviar notificação<br>de conquista]
    K --> I
```

---

### Funcionalidade: Resgatar Recompensa (Produtor)

**Objetivo**: Permitir que o produtor troque seus pontos por uma recompensa disponível no catálogo.

**Fluxo**:

1. O produtor navega até o "Catálogo de Recompensas" no app.
2. Seleciona uma recompensa disponível e clica em "Resgatar".
3. O sistema verifica se recompensa.disponivel == true e se usuario.pontos >= recompensa.custoPontos.
4. O sistema chama recompensa.resgatar(usuario), que debita os pontos do usuário.
5. O sistema marca a recompensa como "RESGATADA" e gera um código único ou voucher.
6. O sistema envia uma notificação de confirmação com os detalhes do resgate.
7. A recompensa é adicionada ao histórico de resgates do usuário.

#### Diagrama de Atividade

```mermaid
flowchart TD
    A[Início: Usuário solicita<br>resgate de recompensa] --> B[Verificar se recompensa<br>está disponível]
    B --> C{Recompensa<br>disponível?}
    C -- Não --> D[Exibir mensagem:<br>Recompensa indisponível]
    C -- Sim --> E[Verificar se usuário tem<br>pontos suficientes]
    E --> F{Pontos<br>suficientes?}
    F -- Não --> G[Exibir mensagem:<br>Pontos insuficientes]
    F -- Sim --> H[Debitar pontos<br>do usuário]
    H --> I[Marcar recompensa<br>como resgatada]
    I --> J[Gerar código<br>único voucher]
    J --> K[Registrar no histórico<br>de resgates]
    K --> L[Enviar notificação<br>de confirmação]
    L --> M[Exibir mensagem<br>de sucesso]
    M --> N[Fim do processo]
    
    D --> N
    G --> N
```

---
## Módulo de Comunicação e Notificações

O Módulo de Comunicação e Notificações é responsável por centralizar a troca de mensagens e o envio de alertas no ReciclaAI. Ele garante a comunicação em tempo real entre usuários e a entrega de notificações automáticas geradas por outros módulos.  


### Funcionalidades Principais  
- **Chat em Tempo Real:** Troca de mensagens instantâneas entre produtores, coletores e receptores, com histórico armazenado.  
- **Notificações do Sistema:** Envio de mensagens via push, e-mail e WhatsApp (Adapter Pattern para troca de provedores).  
- **Preferências de Notificação:** Usuários configuram quais canais e tipos de alertas desejam receber.  
- **Histórico de Notificações:** Registro e rastreamento do status (pendente, enviada, lida).  

### Diagrama de Classes

```mermaid
classDiagram
    %% ==========================
    %% ENTIDADES
    %% ==========================
    class Message {
        +String id
        +String remetenteId
        +String destinatarioId
        +String conteudo
        +Date timestamp
        +String status
        +marcarComoLida()
    }

    class Notification {
        +String id
        +String tipo
        +String canal
        +String conteudo
        +Date timestamp
        +String status
        +atualizarStatus()
        +reenviar()
    }

    %% ==========================
    %% DTOs
    %% ==========================
    class MessageCreateDTO
    class MessageResponseDTO
    class NotificationCreateDTO
    class NotificationResponseDTO

    %% ==========================
    %% REPOSITORIES
    %% ==========================
    class MessageRepository {
        +salvar(Message)
        +listarPorSala(salaId)
        +atualizarStatus(messageId, status)
    }

    class NotificationRepository {
        +salvar(Notification)
        +listarPorUsuario(usuarioId)
        +atualizarStatus(notificationId, status)
    }

    %% ==========================
    %% SERVICES
    %% ==========================
    class ChatService {
        +criarSala()
        +enviarMensagem(MessageCreateDTO)
        +listarMensagens(salaId)
    }

    class NotificationService {
        +enviar(NotificationCreateDTO)
        +reenviar(notificationId)
        +listarPorUsuario(usuarioId)
    }

    %% ==========================
    %% ADAPTERS (Adapter Pattern)
    %% ==========================
    class NotificationAdapter {
        <<interface>>
        +enviar(Notification)
    }

    class EmailNotificationAdapter {
        +enviar(Notification)
    }

    class PushNotificationAdapter {
        +enviar(Notification)
    }

    class WhatsAppNotificationAdapter {
        +enviar(Notification)
    }

    %% ==========================
    %% FACTORY
    %% ==========================
    class NotificationFactory {
        +criarAdapter(canal): NotificationAdapter
    }

    %% ==========================
    %% CONTROLLERS
    %% ==========================
    class ChatController {
        +POST enviarMensagem()
        +GET listarMensagens()
    }

    class NotificationController {
        +POST enviarNotificacao()
        +GET listarNotificacoes()
        +PATCH marcarComoLida()
    }

    %% ==========================
    %% RELACIONAMENTOS
    %% ==========================
    ChatService --> MessageRepository
    NotificationService --> NotificationRepository
    NotificationService --> NotificationFactory
    NotificationFactory --> NotificationAdapter
    NotificationAdapter <|.. EmailNotificationAdapter
    NotificationAdapter <|.. PushNotificationAdapter

    ChatController --> ChatService
    NotificationController --> NotificationService

    ChatService --> Message
    NotificationService --> Notification

    Message --> MessageCreateDTO
    Message --> MessageResponseDTO
    Notification --> NotificationCreateDTO
    Notification --> NotificationResponseDTO
```
---

#### Descrição do Diagrama e Padrões Utilizados  

##### Entidades  
**Message:** Entidade de domínio que representa uma mensagem de chat entre usuários.  
Armazena remetente, destinatário, conteúdo, data/hora e status de leitura, permitindo histórico de conversas.  

**Notification:** Entidade de domínio que representa uma notificação do sistema.  
Inclui tipo (alerta, informativa, crítica), canal de envio (push, e-mail, WhatsApp), conteúdo e status de entrega.  


##### DTOs  
**MessageCreateDTO, MessageResponseDTO, NotificationCreateDTO, NotificationResponseDTO**  
Isolam o domínio da camada externa, garantindo validação de entrada/saída e facilitando o versionamento da API.  


##### Adapters (Adapter Pattern)  
- **NotificationAdapter:** Interface que padroniza o envio de notificações.  
- **EmailNotificationAdapter, PushNotificationAdapter, WhatsAppNotificationAdapter:**  
  Implementações específicas que permitem trocar provedores externos sem alterar a lógica de negócio.  


##### Factory (Factory/Builder Pattern)  
- **NotificationFactory:** Identifica o canal configurado pelo usuário e retorna o adapter apropriado, evitando condicionais espalhadas na lógica de serviço.  
- **NotificationBuilder:** Padroniza a criação de notificações com dados consistentes.  


##### Repositories (Repository Pattern)  
- **MessageRepository:** Abstrai a persistência das mensagens de chat.  
- **NotificationRepository:** Abstrai a persistência e rastreamento das notificações enviadas.  


##### Services  
- **ChatService:** Orquestra criação de salas de chat, envio de mensagens e consulta de histórico.  
- **NotificationService:** Orquestra envio de notificações, consulta preferências do usuário, seleciona o adapter correto e registra o envio.  


##### Controllers  
- **ChatController:** Expõe endpoints REST/WebSocket para envio e listagem de mensagens.  
- **NotificationController:** Expõe endpoints para envio, listagem e marcação de notificações como lidas.  
---

### Funcionalidade: Enviar Notificação (Sistema)
**Objetivo**: Permitir que o sistema envie notificações automáticas aos usuários com base em eventos disparados por outros módulos.

#### Diagrama de Atividade

```mermaid
flowchart TD
A["Início - Evento ocorre em outro módulo (ex: coleta aceita)"] --> B["Acionar serviço de notificações"]
B --> C["Selecionar canal de envio (e-mail ou push)"]
C -->|E-mail| D["Enviar notificação por e-mail"]
C -->|Push| E["Enviar notificação por push"]
D --> F["Registrar notificação no histórico"]
E --> F
F --> G["Usuário recebe a notificação"]
G --> H["Fim"]
```
---

### Funcionalidade: Chat em Tempo Real (Usuário)
**Objetivo**: Permitir que os usuários troquem mensagens instantâneas relacionadas a eventos da plataforma.

#### Diagrama de Atividade

```mermaid
flowchart TD
A["Início - Usuário acessa chat"] --> B["Criar ou abrir sala de conversa"]
B --> C["Enviar mensagem no chat"]
C --> D["Salvar mensagem no histórico"]
D --> E["Entregar mensagem em tempo real ao destinatário"]
E -->|Destinatário online| F["Exibir mensagem imediatamente"]
E -->|Destinatário offline| G["Enviar notificação push de nova mensagem"]
F --> H["Fim"]
G --> H
```
---
## Módulo de Relatórios e Métricas

O **Módulo de Relatórios e Métricas** é responsável por gerar relatórios ESG para empresas produtoras, consolidando dados de sustentabilidade da plataforma em diferentes formatos (PDF, XLSX, CSV).

### Funcionalidades

1. **Geração de Relatórios ESG**: Consolidação de dados ambientais
2. **Cálculo de Indicadores**: Processamento de métricas de sustentabilidade
3. **Filtros de Período**: Data início e fim customizáveis pelo usuário
4. **Múltiplos Formatos**: Exportação em PDF, XLSX e CSV
5. **Histórico**: Acesso a relatórios anteriores

### Diagrama de Classes

```mermaid
classDiagram

    class RelatorioESG {
        +id: string
        +empresaId: string
        +dataInicio: date
        +dataFim: date
        +dataGeracao: datetime
        +totalResiduosGerados: float
        +totalResiduosColetados: float
        +co2Evitado: float
        +impactoAmbiental: float
        +calcularIndicadores(historicos: HistoricoResiduo[]): void
    }

    class RelatorioService {
        -repository: RelatorioRepository
        -exportador: IExportador
        +gerarRelatorio(empresaId: string, inicio: date, fim: date): RelatorioESG
        +obterHistorico(empresaId: string): RelatorioESG[]
        +exportarRelatorio(relatorioId: string, formato: string): string
        +setExportador(exportador: IExportador): void
    }

    class RelatorioRepository {
        +salvar(relatorio: RelatorioESG): RelatorioESG
        +buscarPorId(id: string): RelatorioESG
        +buscarPorEmpresa(empresaId: string): RelatorioESG[]
    }

    class IExportador {
        <<interface>>
        +exportar(relatorio: RelatorioESG): string
    }

    class ExportadorPDF {
        +exportar(relatorio: RelatorioESG): string
    }

    class ExportadorXLSX {
        +exportar(relatorio: RelatorioESG): string
    }

    class ExportadorCSV {
        +exportar(relatorio: RelatorioESG): string
    }

    class HistoricoResiduo {
        <<external>>
        +id: string
        +residuoId: string
        +acao: AcaoResiduo
        +dataHora: datetime
        +usuarioId: string
        +detalhes: json
    }

    %% Relacionamentos
    RelatorioService --> RelatorioRepository : usa
    RelatorioService --> IExportador : usa
    RelatorioService --> RelatorioESG : cria
    RelatorioService --> HistoricoResiduo : consulta

    IExportador <|-- ExportadorPDF
    IExportador <|-- ExportadorXLSX
    IExportador <|-- ExportadorCSV

    RelatorioESG --> HistoricoResiduo : processa
```

### Classes Principais

#### RelatorioESG
**Responsabilidade**: Entidade que representa um relatório com seus indicadores calculados. Centraliza os dados do relatório e os cálculos dos indicadores em uma única classe, evitando complexidade desnecessária. O método `calcularIndicadores()` processa o histórico de resíduos para determinar as métricas de sustentabilidade baseadas nos dados já processados pelos outros módulos.

#### RelatorioService
**Responsabilidade**: Coordena a geração de relatórios e utiliza o padrão Strategy para exportação. Busca dados do `HistoricoResiduo`, cria o relatório, delega os cálculos dos indicadores para a entidade e gerencia a persistência. Para exportação, utiliza o Strategy Pattern alternando entre diferentes exportadores baseado no formato solicitado.

#### Padrão Strategy - IExportador e Implementações

**Aplicação do Strategy Pattern**: A interface `IExportador` define o contrato para exportação, com implementações concretas para cada formato (PDF, XLSX, CSV).

**Por que usar Strategy aqui?**
- **Flexibilidade**: Facilita adicionar novos formatos sem alterar código existente
- **Testabilidade**: Cada exportador pode ser testado independentemente
- **Manutenção**: Mudanças em um formato não afetam outros
- **Bibliotecas específicas**: Cada formato pode usar sua biblioteca otimizada

#### HistoricoResiduo - Classe Externa
**Responsabilidade**: Classe do módulo de resíduos que registra todas as ações realizadas com resíduos. O módulo de relatórios consulta esta classe para obter dados consolidados sobre os resíduos no período especificado, sem se preocupar com os detalhes de estados ou transições, delegando essa complexidade para o módulo de resíduos.

### Funcionalidade: Gerar Relatório ESG

#### Diagrama de Atividade

```mermaid
flowchart TD
A["Usuário define período (início/fim)"] --> B["RelatorioService.gerarRelatorio()"]
B --> C["Buscar HistoricoResiduo do período"]
C --> D["Criar RelatorioESG"]
D --> E["Calcular indicadores baseado no histórico"]
E --> F["Salvar no RelatorioRepository"]
F --> G["Retornar relatório gerado"]
G --> H{Usuário quer exportar?}
H -- Não --> I["Fim"]
H -- Sim --> J["Escolher formato (PDF/XLSX/CSV)"]
J --> K["RelatorioService.exportarRelatorio()"]
K --> L["Strategy: selecionar exportador"]
L --> M["Executar exportação"]
M --> N["Retornar arquivo gerado"]
N --> I
```

**Resumo**: Esta abordagem evita overengineering mantendo apenas a flexibilidade essencial através do Strategy Pattern para exportação, resultando em código mais simples, testável e manutenível.

---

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
