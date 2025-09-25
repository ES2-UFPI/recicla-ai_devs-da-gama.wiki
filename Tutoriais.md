# Tutoriais

Esta seção da wiki tem como objetivo reunir tutoriais práticos das tecnologias escolhidas para o desenvolvimento do **ReciclaAI**.

A ideia é oferecer um guia inicial, simples e funcional, para que todos os membros da equipe possam rapidamente se ambientar com as ferramentas e conceitos essenciais do projeto e possuirem um nível mínimo de conhecimento comum sobre as tecnologias utilizadas.

Todos os tutoriais podem ser visualizados na nossa [playlist](https://youtube.com/playlist?list=PLCP1Y6v0xuma9HQgeDaBipH6FIq3cKJHY&si=oAQYUUpoRXTOZjK2)

---

# Tutorial de React - ReciclaAI

## Preparação do Ambiente

### 1. Instalar Node.js
O **Node.js** é necessário para rodar o ambiente de desenvolvimento do React e o gerenciador de pacotes **npm** (ou yarn).  
Recomendamos instalar a versão **LTS (Long Term Support)**.  

[Download oficial do Node.js](https://nodejs.org/)  

Após a instalação, verifique se tudo está correto:  

```bash
node -v
npm -v
```

### 2. Criar o projeto React com TypeScript
Você pode criar o projeto React de duas formas principais:

#### Opção 1: Create React App (CRA)
Porta padrão: **3000**
```bash
npx create-react-app reciclaai-frontend --template typescript
cd reciclaai-frontend
npm start
```
Abra o navegador em [http://localhost:3000](http://localhost:3000) para ver o app rodando.

#### Opção 2: Vite (moderno e rápido)
Porta padrão: **5173**
```bash
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
npm run dev
```
Abra o navegador em [http://localhost:5173](http://localhost:5173) para ver o app rodando.

> **Observação:** O restante do tutorial usa exemplos com Vite, mas todos os passos funcionam também para projetos criados com Create React App. Só fique atento à porta do servidor de desenvolvimento (3000 para CRA, 5173 para Vite).

---


## Primeiro Passo no React — ReciclaAI

Agora que já temos o projeto React criado e rodando (`npm start` ou `npm run dev`), vamos começar a construir nossa aplicação.

Neste guia você vai aprender:
- Criar o primeiro Hello World no React.
- Criar um componente Navbar.
- Configurar o React Router para navegar entre páginas.

### Tutorial em Vídeo

Se preferir aprender assistindo, confira o tutorial completo em vídeo:  
[https://youtu.be/s2u0AsXAIVA](https://youtu.be/s2u0AsXAIVA)

### 1. Hello World no React

O arquivo `src/App.tsx` é o **componente principal** da nossa aplicação.  
Ele funciona como a página inicial do projeto — é a partir dele que outros componentes serão renderizados.

Por padrão, quando criamos o projeto, o `App.tsx` já vem com algum conteúdo inicial (um logo do React e estilos).  
Vamos simplificar isso para escrever nosso primeiro **Hello World**.

Edite o arquivo `src/App.tsx` e substitua o conteúdo por:


```tsx
// src/App.tsx
import './App.css';

const App = () => (
  <div>
    <h1>Bem-vindo ao ReciclaAI ♻️</h1>
    <p>Nosso primeiro Hello World com React + TypeScript!</p>
  </div>
);

export default App;
```

Para ajustar a estilização do nosso principal componente (App.tsx) podemos editar o 'src/App.css'. No nosso exemplo, seguiremos com:

```css

body {
  background: linear-gradient(120deg, #e8f5e9 0%, #e3f2fd 100%);
  min-height: 100vh;
  font-family: 'Inter', Arial, sans-serif;
  color: #222;
  margin: 0;
}

#root {
  max-width: 700px;
  margin: 0 auto;
  background: #fff;
  border-radius: 18px;
  box-shadow: 0 2px 16px 0 #b0bec5;
  padding: 2rem;
  text-align: center;
}

h1 {
  color: #388e3c;
  margin-bottom: 0.5em;
}

h2 {
  color: #1976d2;
  margin-bottom: 0.5em;
}

nav {
  background: #388e3c;
  padding: 0.7em 0;
  border-radius: 12px;
  margin-bottom: 2em;
}

nav a {
  color: #fff;
  text-decoration: none;
  margin: 0 1.2em;
  font-weight: 500;
  transition: color 0.2s;
}

nav a:hover {
  color: #c8e6c9;
}

p {
  color: #607d8b;
}
```

2. Salve os arquivos.
3. No navegador, acesse a porta do seu projeto:
  - CRA: [http://localhost:3000](http://localhost:3000)
  - Vite: [http://localhost:5173](http://localhost:5173)
  A tela deve atualizar automaticamente e mostrar a mensagem acima.


### 2. Configurando o React Router

O React Router é a biblioteca oficial para criar rotas em aplicações React.

#### 2.1. Instalar a biblioteca

No terminal do projeto, rode:

```bash
npm install react-router-dom
```

#### 2.2. Configurar as rotas

Edite o arquivo `src/App.tsx` para usar o Router:


```tsx
// src/App.tsx
import './App.css';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

const HomePage = () => (
  <div>
    <h1>Bem-vindo ao ReciclaAI ♻️</h1>
    <p>Nosso primeiro Hello World com React + TypeScript!</p>
  </div>
);

const AgendamentosPage = () => <h2>Página de Agendamentos</h2>;
const HistoricoPage = () => <h2>Histórico de Agendamentos</h2>;

const App = () => (
  <BrowserRouter>
    <div style={{ padding: '1rem' }}>
      <Routes>
        <Route path='/' element={<HomePage />} />
        <Route path='/agendamentos' element={<AgendamentosPage />} />
        <Route path='/historico' element={<HistoricoPage />} />
      </Routes>
    </div>
  </BrowserRouter>
);

export default App;
```

#### 2.3. Testar a navegação

Para testar as rotas, acesse manualmente os endereços no navegador:

- `http://localhost:3000` ou `http://localhost:5173` → mostra a Página Inicial.
- `http://localhost:3000/agendamentos` ou `http://localhost:5173/agendamentos` → mostra a Página de Agendamentos.
- `http://localhost:3000/historico` ou `http://localhost:5173/historico` → mostra o Histórico de Agendamentos.

Em breve, criaremos a Navbar para facilitar a navegação entre as páginas.

### 3. Criando a Navbar

Agora vamos criar nosso primeiro componente: uma barra de navegação.

Crie um arquivo chamado `src/components/Navbar.tsx` com o seguinte código:


```tsx
// src/components/Navbar.tsx
import { Link } from 'react-router-dom';

const Navbar = () => (
  <nav style={{ padding: '1rem' }}>
    <Link to='/' style={{ marginRight: '1rem' }}>🏠 Início</Link>
    <Link to='/agendamentos' style={{ marginRight: '1rem' }}>📅 Agendamentos</Link>
    <Link to='/historico'>📜 Histórico</Link>
  </nav>
);

export default Navbar;
```

Esse componente cria uma barra simples com três botões:

* Home
* Agendamentos
* Histórico

Para utilizar o componente Navbar em sua aplicação, siga estes passos:

1. Faça o import do Navbar no início do arquivo `App.tsx`:

```tsx
import Navbar from './components/Navbar';
```

2. Em seguida, inclua o componente `<Navbar />` dentro do `<BrowserRouter>`, antes da área principal de rotas. Assim, a barra de navegação estará presente em todas as páginas:

```tsx
const App = () => (
  <BrowserRouter>
    <Navbar />
    <div style={{ padding: '1rem' }}>
      <Routes>
        <Route path='/' element={<HomePage />} />
        <Route path='/agendamentos' element={<AgendamentosPage />} />
        <Route path='/historico' element={<HistoricoPage />} />
      </Routes>
    </div>
  </BrowserRouter>
);
```

Dessa forma, a Navbar ficará visível e funcional em todas as rotas da aplicação.

### Recapitulando

Até agora você aprendeu a:

* Criar o primeiro Hello World no React.
* Configurar o React Router para navegação entre páginas.
* Criar um componente reutilizável (Navbar).

---

## Conectando o Frontend à API (axios)

Vamos agora integrar o React à API FastAPI (mock) já disponível em http://localhost:8000.

### Tutorial em Vídeo

Se preferir aprender assistindo, confira o tutorial completo em vídeo:  
[https://youtu.be/Kn5jlE_ttos](https://youtu.be/Kn5jlE_ttos)

### 1) Instalar o axios
```bash
npm install axios
```

### 2) Criar serviço HTTP
O arquivo api.ts configura uma instância do Axios para facilitar requisições HTTP à API do backend, centralizando o endereço base e os headers usados nas chamadas. Isso simplifica e padroniza o acesso aos dados do servidor no projeto React.

`src/services/api.ts`:
```tsx
import axios from "axios";

export const api = axios.create({
  baseURL: "http://localhost:8000",
  headers: { "Content-Type": "application/json" },
});
```

### 3) Definir tipos
O arquivo agendamento.ts define os tipos TypeScript usados para representar e validar os dados de agendamentos no frontend, garantindo tipagem e segurança nas operações com a API.

`src/types/agendamento.ts`:
```tsx
export type StatusAgendamento = "pendente" | "concluido" | "cancelado";

export interface Agendamento {
  id: string;
  dataHora: string;
  status: StatusAgendamento;
  produtorId: string;
  residuos: string[];
}

export interface AgendamentoCreate {
  produtorId: string;
  residuos: string[];
  dataHora: string;
}
```

---

## Páginas: Histórico e Novo Agendamento

### 1) Histórico (GET /agendamentos)

`src/pages/Historico.tsx`:

```tsx
// src/pages/Historico.tsx
import { useEffect, useState } from 'react';
import { api } from '../services/api';
import type { Agendamento } from '../types/agendamento';
import '../styles/Historico.css';

const Historico = () => {
  const [dados, setDados] = useState<Agendamento[]>([]);
  const [loading, setLoading] = useState(true);
  const [erro, setErro] = useState<string | null>(null);

  useEffect(() => {
    api.get<Agendamento[]>('/agendamentos')
      .then((res) => setDados(res.data))
      .catch((e) => setErro(e?.message ?? 'Erro ao carregar'))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <div className="loading">Carregando…</div>;
  if (erro) return <div className="error">❌ {erro}</div>;
  if (!dados.length) return <div className="empty">📋 Sem agendamentos ainda.</div>;

  return (
    <div className="historico-container">
      <h2>Histórico de Agendamentos</h2>
      <ul className="agendamentos-lista">
        {dados.map((a) => (
          <li key={a.id} className="agendamento-item">
            <div className="agendamento-produtor">👤 {a.produtorId}</div>
            <div className="agendamento-data">📅 {new Date(a.dataHora).toLocaleString()}</div>
            <span className={`agendamento-status status-${a.status}`}>
              {a.status}
            </span>
            {a.residuos && a.residuos.length > 0 && (
              <ul className="residuos-lista">
                {a.residuos.map((tipoResiduo, idx) => (
                  <li key={idx} className="residuo-item">♻️ {tipoResiduo}</li>
                ))}
              </ul>
            )}
          </li>
        ))}
      </ul>
    </div>
  );
};

export default Historico;
```

```css
/*src/styles/Historico.css*/
.historico-container {
  max-width: 100%;
  margin: 0 auto;
}

.historico-container h2 {
  color: #1976d2;
  text-align: center;
  margin-bottom: 1.5rem;
  font-size: 1.8rem;
}

.agendamentos-lista {
  list-style: none;
  padding: 0;
  margin: 0;
}

.agendamento-item {
  background: #f8f9fa;
  border-left: 4px solid #388e3c;
  border-radius: 8px;
  padding: 1rem;
  margin-bottom: 1rem;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s;
}

.agendamento-item:hover {
  transform: translateX(4px);
}

.agendamento-produtor {
  color: #1976d2;
  font-weight: 600;
  margin-bottom: 0.3rem;
}

.agendamento-data {
  color: #607d8b;
  font-size: 0.9rem;
  margin-bottom: 0.3rem;
}

.agendamento-status {
  display: inline-block;
  padding: 0.2rem 0.6rem;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.status-pendente {
  background: #fff3cd;
  color: #856404;
}

.status-concluido {
  background: #d4edda;
  color: #155724;
}

.status-cancelado {
  background: #f8d7da;
  color: #721c24;
}

.residuos-lista {
  list-style: none;
  padding: 0;
  margin: 0.5rem 0 0 0;
}

.residuo-item {
  display: inline-block;
  background: #e3f2fd;
  color: #1976d2;
  padding: 0.2rem 0.5rem;
  margin: 0.2rem 0.2rem 0 0;
  border-radius: 6px;
  font-size: 0.8rem;
}

.loading, .error, .empty {
  text-align: center;
  padding: 2rem;
  font-size: 1.1rem;
}

.error {
  color: #d32f2f;
  background: #ffebee;
  border-radius: 8px;
  margin: 1rem 0;
}
```

### 2) Novo Agendamento (POST /agendamentos)

`src/pages/NovoAgendamento.tsx`:

```tsx
// src/pages/NovoAgendamento.tsx
import { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { api } from '../services/api';
import type { AgendamentoCreate } from '../types/agendamento';
import '../styles/NovoAgendamento.css';

const NovoAgendamento = () => {
  const [produtorId, setProdutorId] = useState('');
  const [residuosTexto, setResiduosTexto] = useState('');
  const [dataHora, setDataHora] = useState('');
  const [mensagem, setMensagem] = useState<string | null>(null);
  const [tipoMensagem, setTipoMensagem] = useState<'success' | 'error'>('success');
  const navigate = useNavigate();

  const onSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    setMensagem(null);
    try {
      const payload: AgendamentoCreate = {
        produtorId: produtorId.trim(),
        residuos: residuosTexto.split(',').map((s) => s.trim()).filter(Boolean),
        dataHora: new Date(dataHora).toISOString(),
      };
      await api.post('/agendamentos', payload);
      setMensagem('✅ Agendamento criado com sucesso!');
      setTipoMensagem('success');
      setTimeout(() => navigate('/agendamentos/historico'), 1500);
    } catch {
      setMensagem('❌ Erro ao salvar agendamento');
      setTipoMensagem('error');
    }
  };

  return (
    <div className="novo-agendamento-container">
      <h2>🗓️ Novo Agendamento</h2>
      <form onSubmit={onSubmit} className="agendamento-form">
        <div className="form-group">
          <input
            className="form-input"
            type='text'
            placeholder='👤 ID do Produtor (ex: user_123)'
            value={produtorId}
            onChange={(e) => setProdutorId(e.target.value)}
            required
          />
        </div>
        
        <div className="form-group">
          <input
            className="form-input"
            type='text'
            placeholder='♻️ Tipos de resíduos (ex: papel, plástico, vidro)'
            value={residuosTexto}
            onChange={(e) => setResiduosTexto(e.target.value)}
            required
          />
          <div className="form-hint">Separe os tipos de resíduo por vírgula</div>
        </div>
        
        <div className="form-group">
          <input
            className="form-input"
            type='datetime-local'
            value={dataHora}
            onChange={(e) => setDataHora(e.target.value)}
            required
          />
        </div>
        
        <button type='submit' className="submit-button">
          ➕ Criar Agendamento
        </button>
      </form>
      
      {mensagem && (
        <div className={`message ${tipoMensagem}`}>
          {mensagem}
        </div>
      )}
    </div>
  );
};

export default NovoAgendamento;
```

```css
/*src/styles/NovoAgendamento.css*/
.novo-agendamento-container {
  max-width: 100%;
  margin: 0 auto;
}

.novo-agendamento-container h2 {
  color: #1976d2;
  text-align: center;
  margin-bottom: 1.5rem;
  font-size: 1.8rem;
}

.agendamento-form {
  background: #f8f9fa;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 1px 8px rgba(0, 0, 0, 0.1);
  margin-bottom: 1rem;
}

.form-group {
  margin-bottom: 1.2rem;
}

.form-input {
  width: 100%;
  padding: 0.8rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s;
  box-sizing: border-box;
}

.form-input:focus {
  outline: none;
  border-color: #388e3c;
  box-shadow: 0 0 0 3px rgba(56, 142, 60, 0.1);
}

.form-input::placeholder {
  color: #9e9e9e;
}

.submit-button {
  width: 100%;
  background: linear-gradient(135deg, #388e3c 0%, #4caf50 100%);
  color: white;
  border: none;
  padding: 1rem;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.submit-button:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(56, 142, 60, 0.3);
}

.submit-button:active {
  transform: translateY(0);
}

.message {
  text-align: center;
  padding: 1rem;
  border-radius: 8px;
  margin-top: 1rem;
  font-weight: 500;
}

.message.success {
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.message.error {
  background: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

.form-hint {
  font-size: 0.85rem;
  color: #607d8b;
  margin-top: 0.3rem;
}
```

### 3) Atualizar Router e Navbar

```tsx
// src/App.tsx
import './App.css';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Navbar from './components/Navbar';
import Historico from './pages/Historico';
import NovoAgendamento from './pages/NovoAgendamento';

const HomePage = () => (
  <div>
    <h1>Bem-vindo ao ReciclaAI ♻️</h1>
    <p>Nosso primeiro Hello World com React + TypeScript!</p>
  </div>
);

const App = () => (
  <BrowserRouter>
      <Navbar />
      <div style={{ padding: "1rem" }}>
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/agendamentos/novo" element={<NovoAgendamento />} />
          <Route path="/agendamentos/historico" element={<Historico />} />
        </Routes>
      </div>
    </BrowserRouter>
);

export default App;
```

```tsx
// src/components/Navbar.tsx
import { Link } from 'react-router-dom';

const Navbar = () => (
  <nav style={{ padding: '1rem' }}>
    <Link to='/' style={{ marginRight: '1rem' }}>🏠 Início</Link>
    <Link to='/agendamentos/novo' style={{ marginRight: '1rem' }}>📅 Novo Agendamento</Link>
    <Link to='/agendamentos/historico'>📜 Histórico</Link>
  </nav>
);

export default Navbar;
```

---

## Página de Mapa (Leaflet)

### 1) Instalar dependências
```bash
npm install leaflet react-leaflet
```

### 2) Criar página

`src/pages/Mapa.tsx`:

```tsx
// src/pages/Mapa.tsx
import { useState } from 'react';
import { MapContainer, TileLayer, Marker, Popup } from 'react-leaflet';
import 'leaflet/dist/leaflet.css';
import L from 'leaflet';
import '../styles/Mapa.css';

// Solução para corrigir os ícones do Leaflet no Vite
import markerIcon from 'leaflet/dist/images/marker-icon.png';
import markerIcon2x from 'leaflet/dist/images/marker-icon-2x.png';
import markerShadow from 'leaflet/dist/images/marker-shadow.png';

delete (L.Icon.Default.prototype as any)._getIconUrl;
L.Icon.Default.mergeOptions({
  iconUrl: markerIcon,
  iconRetinaUrl: markerIcon2x,
  shadowUrl: markerShadow,
});

const mockPontos = [
    { id: 'p1', lat: -5.0561750518919, lng: -42.78985923139746, titulo: 'Depto. Computação UFPI' }, // Departamento de Computação
    { id: 'p2', lat: -5.056682307320944, lng: -42.79735257825805, titulo: 'CCHL UFPI' }, // CCHL
];

const Mapa = () => {
  const [pontos] = useState(mockPontos);
const center: [number, number] = [
    (pontos[0].lat + pontos[1].lat) / 2,
    (pontos[0].lng + pontos[1].lng) / 2,
];

  return (
    <div className="mapa-container">
      <h2>📍 Mapa de Pontos de Coleta</h2>
      <div className="mapa-wrapper">
        <MapContainer center={center} zoom={13} className="leaflet-container">
          <TileLayer
            attribution='&copy; OpenStreetMap contributors'
            url='https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png'
          />
          {pontos.map((p) => (
            <Marker key={p.id} position={[p.lat, p.lng]}>
              <Popup>
                <strong>♻️ {p.titulo}</strong>
                <br />
                Ponto de coleta disponível
              </Popup>
            </Marker>
          ))}
        </MapContainer>
      </div>
    </div>
  );
};

export default Mapa;
```

```css
/*src/styles/Mapa.css*/
.mapa-container {
  max-width: 100%;
  margin: 0 auto;
}

.mapa-container h2 {
  color: #1976d2;
  text-align: center;
  margin-bottom: 1.5rem;
  font-size: 1.8rem;
}

.mapa-wrapper {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 1rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  margin-bottom: 1rem;
}

.leaflet-container {
  height: 400px !important;
  width: 100% !important;
  border-radius: 8px;
  overflow: hidden;
  border: 2px solid #e0e0e0;
}

.leaflet-popup-content-wrapper {
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.leaflet-popup-content {
  color: #222;
  font-family: 'Inter', Arial, sans-serif;
  font-weight: 500;
}

.leaflet-popup-tip {
  background: #fff;
}

/* Customização dos controles de zoom */
.leaflet-control-zoom {
  border-radius: 8px !important;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1) !important;
  border: none !important;
}

.leaflet-control-zoom a {
  background: #388e3c !important;
  color: #fff !important;
  border: none !important;
  width: 30px !important;
  height: 30px !important;
  line-height: 30px !important;
  text-align: center !important;
  font-weight: bold !important;
  transition: background 0.2s !important;
}

.leaflet-control-zoom a:hover {
  background: #2e7d32 !important;
}

/* Estilização dos marcadores personalizados */
.custom-marker {
  background: #388e3c;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 3px solid #fff;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
}

/* Responsividade */
@media (max-width: 768px) {
  .mapa-wrapper {
    padding: 0.5rem;
  }
  
  .leaflet-container {
    height: 300px !important;
  }
  
  .mapa-container h2 {
    font-size: 1.5rem;
  }
}
```

### 3) Adicionar rota
```tsx
<Route path="/mapa" element={<Mapa />} />
```

---


## Build de Produção

Quando terminar o desenvolvimento, gere o build otimizado do app.

### Create React App (porta padrão 3000)
```bash
npm run build
npx serve -s build
```

### Vite (porta padrão 5173)
```bash
npm run build
npm run preview
```

Em produção, o app não roda em container de desenvolvimento. Ele será buildado e hospedado em um servidor ou serviço estático (como Vercel, Netlify ou hospedagem própria).

---

## Recapitulação

Você aprendeu a:
- Criar app React com TypeScript (via CRA ou Vite).
- Fazer um Hello World.
- Criar a Navbar.
- Usar React Router.
- Integrar com API mock (GET/POST).
- Criar Histórico e Novo Agendamento.
- Exibir pontos em um Mapa Leaflet.
- Gerar build de produção.

# Tutorial de FastAPI - ReciclaAi

## Preparação do Ambiente

### 1. Instalar o Python

É necessário ter o Python 3.10+ instalado.

Verifique no terminal:
```bash
python --version
```

Caso não tenha instalado, vá ao site oficial e instale o python de acordo com seu Sistema Operacional: https://www.python.org/downloads/

### 2. Crie e ative um ambiente virtual
Um ambiente virtual (`venv`) isola as dependências do seu projeto, evitando conflitos com outros projetos Python na sua máquina.

```bash
python -m venv raivenv
source .raivenv/bin/activate   # Linux/Mac
.\raivenv\Scripts\activate      # Windows
```

### 3. Instalar FastAPI e Uvicorn

Crie um arquivo chamado `requirements.txt` na raiz do seu projeto com o seguinte conteúdo. Fixar as versões é uma boa prática para garantir que o projeto funcione da mesma forma no futuro.

#### Crie um arquivo requirements.txt contendo:
```txt
fastapi==0.115.0
uvicorn==0.30.6
```

#### Instale com:
```bash
pip install -r requirements.txt
```

### 4. Instalar/Usar um Cliente de API

Escolha alguma aplicação capaz de chamar as rotas da API para que se possa desenvolver a aplicação sem a necessidade de um front-end.

#### Postman:

Utilize o Postman online:
https://www.postman.com/

Utilize o Postman Desktop:
https://www.postman.com/downloads/

#### Usar documentação interativa do FastAPI:

[Documentação Interativa](http://127.0.0.1:8000/docs)

### 5. Rodar o server

Para rodar o server do backend localmente, utilize o terminal para rodar usando o `uvicorn`:
```bash
python -m uvicorn {_nome do arquivo .py_}:{_nome da instancia do FastAPI_} --reload
```

## Primeiro Passo no FastAPI — ReciclaAI
Agora que já temos o ambiente pronto, vamos iniciar pelos exemplos.

### Exemplo 1: Hello World

#### Tutorial em Vídeo:
[Primeiros Passos com FastAPI: Hello World (ReciclaAI)](https://youtu.be/lrl9zQ0fsLY)

#### Código utilizado:
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello, ReciclaAI"}
```

#### Como funciona?

- Criamos uma instância do FastAPI.
- Definimos uma rota GET (/) que retorna um dicionário Python.
- O FastAPI converte automaticamente esse dicionário para JSON.
- Ao rodar com `uvicorn hello:app --reload`, temos um servidor HTTP pronto.

#### O que você aprende aqui
- Estrutura mínima de uma API.
- Como o FastAPI já cuida do retorno em JSON.

Nesse exemplo, roda-se com:
```bash
python -m uvicorn hello:app --reload
```

### Exemplo 2: Routes & CRUD

#### Tutorial em Vídeo:
[Primeiros Passos com FastAPI: Routes & CRUD (ReciclaAI)](https://youtu.be/pSk8mtR2YaM)

#### Código utilizado:
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import List

app = FastAPI()

# "Banco de dados" em memória
fake_db = []

class Residuo(BaseModel):
    id: int
    tipo: str
    quantidade: float
    produtor: str

@app.get("/residuos/", response_model=List[Residuo])
def listar_residuos():
    return fake_db

@app.get("/residuos/{residuo_id}", response_model=Residuo)
def obter_residuo(residuo_id: int):
    for item in fake_db:
        if item.id == residuo_id:
            return item
    raise HTTPException(status_code=404, detail="Resíduo não encontrado")

@app.post("/residuos/", response_model=Residuo, status_code=201)
def criar_residuo(residuo: Residuo):
    for item in fake_db:
        if item.id == residuo.id:
            raise HTTPException(status_code=400, detail="ID já existe")
    fake_db.append(residuo)
    return residuo

@app.put("/residuos/{residuo_id}", response_model=Residuo)
def atualizar_residuo(residuo_id: int, novo: Residuo):
    for i, item in enumerate(fake_db):
        if item.id == residuo_id:
            fake_db[i] = novo
            return novo
    raise HTTPException(status_code=404, detail="Resíduo não encontrado")

@app.delete("/residuos/{residuo_id}", status_code=204)
def deletar_residuo(residuo_id: int):
    for i, item in enumerate(fake_db):
        if item.id == residuo_id:
            fake_db.pop(i)
            return
    raise HTTPException(status_code=404, detail="Resíduo não encontrado")
```

#### Como funciona?
- Criamos um “banco de dados fake” usando uma lista Python (fake_db).
- Definimos rotas CRUD:
   - GET /residuos/ → lista todos.
   - GET /residuos/{id} → busca um item pelo ID.
   - POST /residuos/ → insere um novo.
   - PUT /residuos/{id} → atualiza um existente.
   - DELETE /residuos/{id} → remove um existente.
- Usamos Pydantic (Residuo) para validar os dados de entrada.
- Usamos HTTPException para responder corretamente com 404 (não encontrado) ou 400 (ID duplicado).

#### O que você aprende aqui
- Estrutura completa de CRUD REST.
- Como validar dados automaticamente com Pydantic.
- Como retornar status codes corretos.
- Que os dados em memória não persistem ao reiniciar → ideal para testes rápidos.

### Exemplo 3: Persistência real com MongoDB (Docker)

#### Tutorial em Vídeo:
[Primeiros Passos com FastAPI: Persistência com MongoDB (ReciclaAI)](https://youtu.be/pSk8mtR2YaM)

#### Tutorial MongoDB via Docker
##### 1. Subir o MongoDB via Docker
```bash
docker run -d \
  --name mongo_reciclaai \
  -p 27017:27017 \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=admin123 \
  mongo:6.0
```

Isso cria um MongoDB local na porta 27017, acessível com usuário admin e senha admin123.

##### 2. Dependências

Adicione ao requirements.txt:
```txt
motor==3.6.0
```

Instale novamente:
```bash
pip install -r requirements.txt
```

#### Código utilizado
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from motor.motor_asyncio import AsyncIOMotorClient
from typing import List
from bson import ObjectId

app = FastAPI()

# Conexão com Mongo local (Docker)
MONGO_URI = "mongodb://admin:admin123@localhost:27017"
client = AsyncIOMotorClient(MONGO_URI)

db = client["reciclaai_db"]
residuos_collection = db["residuos"]

def obj_to_dict(obj):
    obj["_id"] = str(obj["_id"])
    return obj

class Residuo(BaseModel):
    tipo: str
    quantidade: float
    produtor: str

@app.post("/residuos/", status_code=201)
async def criar_residuo(residuo: Residuo):
    result = await residuos_collection.insert_one(residuo.dict())
    return {"id": str(result.inserted_id), **residuo.dict()}

@app.get("/residuos/", response_model=List[dict])
async def listar_residuos():
    residuos = await residuos_collection.find().to_list(100)
    return [obj_to_dict(r) for r in residuos]

@app.get("/residuos/{residuo_id}")
async def obter_residuo(residuo_id: str):
    residuo = await residuos_collection.find_one({"_id": ObjectId(residuo_id)})
    if residuo:
        return obj_to_dict(residuo)
    raise HTTPException(status_code=404, detail="Resíduo não encontrado")

@app.delete("/residuos/{residuo_id}", status_code=204)
async def deletar_residuo(residuo_id: str):
    result = await residuos_collection.delete_one({"_id": ObjectId(residuo_id)})
    if result.deleted_count == 0:
        raise HTTPException(status_code=404, detail="Resíduo não encontrado")
```

#### Como funciona?
- Agora usamos o Motor, driver assíncrono do MongoDB para Python.
- Conectamos ao banco usando a string mongodb://admin:admin123@localhost:27017.
- Guardamos os resíduos em uma coleção Mongo (residuos).
- Convertendo o _id do Mongo para string → garantimos que o retorno seja compatível com JSON.
- As rotas CRUD são praticamente as mesmas do Exemplo 2, mas agora os dados persistem mesmo após reiniciar.

#### O que você aprende aqui
- Conectar um FastAPI real a um banco de dados.
- Usar async/await para consultas não bloqueantes.
- Persistência: os dados agora ficam gravados no banco.
- Como pequenas mudanças (connection string e funções) já evoluem o projeto para produção.

## Observação

Em um ambiente de produção, o servidor de desenvolvimento (uvicorn com --reload) não é utilizado. Em vez disso, a aplicação FastAPI é comumente "containerizada" (usando Docker, por exemplo) e hospedada em um serviço de nuvem apropriado para backends, como o Render, AWS, Google Cloud ou em um servidor próprio.

# Primeiros passos com MongoDB - ReciclaAI

## Preparação do Ambiente

### 1. Instalar o driver do MongoDB (Motor)  
O **Motor** é o driver assíncrono oficial para MongoDB em Python.  
Ele já inclui o `pymongo` e o `bson`, usados para trabalhar com `ObjectId`.  

#### Instale com:
```bash
pip install motor
```

### 2. Instalar o FastAPI  
Ele facilita a definição de rotas, validação automática de dados e retorno de respostas HTTP.  

#### Instale com:
```bash
pip install fastapi
```

### 3. Instalar o Uvicorn  
O **Uvicorn** é o servidor ASGI usado para executar a aplicação FastAPI.  
Ele é responsável por rodar o backend e expor os endpoints para acesso externo.  

#### Instale com:
```bash
pip install uvicorn
```
### 4. Instalar o Pydantic  
O **Pydantic** é usado para validação e tipagem dos dados de entrada na aplicação.  
Ele garante que os modelos (como `Residuo`) recebam os tipos corretos antes de salvar no banco.  

#### Instale com:
```bash
pip install pydantic
```

### Tutorial em vídeo:
[https://youtu.be/E7hRv13Z_0U?si=jvCdfd06q4jvgpiT](https://youtu.be/E7hRv13Z_0U?si=jvCdfd06q4jvgpiT)

### Código Utilizado:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from motor.motor_asyncio import AsyncIOMotorClient
from typing import List
from bson import ObjectId

app = FastAPI()

MONGO_URI = "mongodb+srv://tutorialMongoDB:sGWMrDgQMRvxYs0r@engenhariatutorial.ouz4k6x.mongodb.net/?retryWrites=true&w=majority&appName=EngenhariaTutorial"

client = AsyncIOMotorClient(MONGO_URI)

db = client["Tutorial"]         
residuos_collection = db["Residuos"]

def obj_to_dict(obj):
    obj["_id"] = str(obj["_id"])
    return obj

class Residuo(BaseModel):
    tipo: str
    quantidade: float
    produtor: str

@app.post("/criarResiduos/", status_code=201)
async def criar_residuo(residuo: Residuo):
    result = await residuos_collection.insert_one(residuo.dict())
    return {"id": str(result.inserted_id), **residuo.dict()}

@app.get("/listarResiduos/")
async def listar_residuos():
    residuos = await residuos_collection.find().to_list(100)
    return [obj_to_dict(r) for r in residuos]

@app.delete("/deletarResiduos/{residuo_id}", status_code=204)
async def deletar_residuo(residuo_id: str):
    result = await residuos_collection.delete_one({"_id": ObjectId(residuo_id)})
    if result.deleted_count == 0:
        raise HTTPException(status_code=404, detail="Resíduo não encontrado")
```
#### Como funciona?
- Conectamos nossa aplicação FastAPI ao **MongoDB Atlas** usando `motor` (driver assíncrono).
- Criamos um modelo `Residuo` com **Pydantic** para validar os dados de entrada.
- Implementamos rotas para:
  - **POST /criarResiduos/** → inserir um novo documento.
  - **GET /listarResiduos/** → listar até 100 documentos existentes.
  - **DELETE /deletarResiduos/{id}** → remover um documento pelo seu `_id`.
- Usamos `bson.ObjectId` para trabalhar com os IDs nativos do MongoDB.
- Criamos uma função auxiliar (`obj_to_dict`) para converter `_id` em string antes de devolver no JSON.

#### O que você aprende aqui
- Como criar um cluster no MongoDB Atlas.
- Como configurar e criar coleções dentro do cluster.
- Como acessar as coleções e visualizar os dados.
- Como inserir novos documentos.
- Como modificar documentos existentes.
- Como deletar documentos.
- Conceitos básicos de integração do Atlas com aplicações reais.

# Tutorial Docker - ReciclaAI

## O que é Docker?

Docker é uma plataforma que permite criar, implantar e executar aplicações em containers. Containers isolam a aplicação e suas dependências, garantindo que ela funcione consistentemente em qualquer ambiente.

### Instalação

A instalação é feita por meio do download do Docker Desktop pelo [site](https://docs.docker.com/desktop), onde se deve baixar o instalador (pelo Linux, pode-se fazer o uso do terminal, com o comando "sudo apt install docker-ce docker-ce-cli containerd.io") em seguida fazer a instalação e reiniciar o sistema.

Para verificar se tudo ocorreu bem, o comando "Docker info" pode retornar informações úteis. Após a instalação, deve ser feito o login no sistema Docker.

### Conceitos Básicos

- Imagem: Template read-only com instruções para criar um container
- Container: Instância executável de uma imagem
- Dockerfile: Arquivo de texto com instruções para construir uma imagem
- Registry: Local onde imagens são armazenadas (Docker Hub é o principal)

### Criando uma imagem

- O primeiro passo é acessar o diretório do projeto a ser transformado em uma imagem
- O arquivo "requirements.txt" é o que contém as dependências necessárias para o funcionamento do projeto. Não é algo obrigatório, as dependências podem ser adicionadas manualmente na criação da imagem, mas facilita muito no caso de uma quantidade muito grande das mesmas.
- Em seguida, se deve criar o dockerfile, com o mesmo nome e sem extensão. Ele é necessário para a criação da imagem e pode ser compartilhado para a criação de uma mesma imagem em outro ambiente ou dispositivo.

#### Exemplo de Dockerfile

```dockerfile
# Imagem base
FROM python:3.9-slim

# Definir diretório de trabalho
WORKDIR /app

# Copiar arquivos de requisitos
COPY requirements.txt .

# Instalar dependências
RUN pip install --no-cache-dir -r requirements.txt

# Copiar o código da aplicação
COPY . .

# Expor a porta
EXPOSE 5000

# Comando para executar a aplicação
CMD ["python", "app.py"]
```

#### Construir a imagem

```bash
# Sintaxe: docker build -t NOME_DA_IMAGEM:VERSAO CAMINHO
docker build -t minha-app:1.0 .
```

#### Listar imagens

```bash
docker images
```

#### Executar uma imagem

```bash
docker run -d -p PORTA_LOCAL:PORTA_CONTAINER NOME_DA_IMAGEM

# Exemplo
docker run -d -p 5000:5000 minha-app:latest
```

Parâmetros comuns do docker run:

- -d: Executar em segundo plano (detached mode)
- -p: Mapeamento de portas (host:container)
- --name: Nome personalizado para o container
- -v: Mapeamento de volumes
- -e: Definir variáveis de ambiente

#### Outras ações

- "docker stop NOME_DO_CONTAINER" ou "Docker stop CONTAINER_ID": interrompe a execução
- "docker restart NOME_DO_CONTAINER": reinicia o container
- "docker logs NOME_DO_CONTAINER": verifica os logs do container



