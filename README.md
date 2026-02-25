# WebXR — Cubagem e Picking em Realidade Aumentada

Aplicação de Realidade Aumentada desenvolvida com **Three.js** e a **WebXR Device API** para simulação de alocação volumétrica de caixas sobre bases logísticas (palete ou caçamba de caminhão), com regras de empilhamento por categoria de peso e manipulação espacial em tempo real.

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-r134-black?logo=threedotjs" alt="Three.js" />
  <img src="https://img.shields.io/badge/WebXR-AR-blueviolet" alt="WebXR AR" />
  <img src="https://img.shields.io/badge/HTML5-Single%20File-E34F26?logo=html5&logoColor=white" alt="HTML5" />
</p>

---

## Sumário

- [Visão Geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Regras de Negócio](#regras-de-negócio)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e Execução](#instalação-e-execução)
- [Como Usar](#como-usar)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Arquitetura do Código](#arquitetura-do-código)

---

## Visão Geral

O sistema permite ao usuário, através da câmera de um dispositivo compatível com WebXR (smartphone Android com Chrome), mapear uma superfície real e ancorar uma base virtual (palete ou caçamba) sobre ela. A partir da ancoragem, caixas com dimensões aleatórias são geradas proceduralmente e posicionadas em tempo real por meio de raycasting, respeitando restrições físicas de área, altura e regras hierárquicas de empilhamento baseadas na categoria de peso/volume.

### Modos de Operação

| Modo           | Base                         | Restrição de Altura         |
| -------------- | ---------------------------- | --------------------------- |
| 🧱 **Cubagem** | Palete (0.7 × 0.7 m)         | Sem limite (∞)              |
| 🗂️ **Picking** | Caçamba (0.8 × 0.8 × 0.45 m) | 0.45 m (bounding volume 3D) |

---

## Funcionalidades

- **Detecção de superfície** via WebXR Hit Test com feedback visual (retícula amarela para planos horizontais)
- **Ancoragem AR** com `XRAnchor` para estabilização anti-drift da base
- **Geração procedural** de caixas com dimensões aleatórias e classificação automática por cor/peso
- **Pré-visualização ghost** — caixa translúcida atrelada ao centro da câmera com wireframe verde (válido) ou vermelho (inválido)
- **Empilhamento inteligente** com detecção de colisão AABB e regras hierárquicas de suporte
- **Edição (reposicionamento)** — selecionar uma caixa pela mira e realocar em nova posição válida
- **Exclusão** — remover caixas individuais com recálculo de gravidade nas caixas superiores
- **Limpar cena** — destruir todas as instâncias e retornar ao estado pós-ancoragem
- **Sistema de gravidade** — ao editar ou excluir, caixas superiores descem até encontrar suporte
- **HUD com DOM Overlay** — interface não-intrusiva sobre o feed AR com instruções, botões, notificações e métricas
- **Métricas em tempo real** — contagem de instâncias e volume total ocupado (m³)

---

## Regras de Negócio

### Classificação por Volume

| Cor         | Categoria | Faixa de Volume       |
| ----------- | --------- | --------------------- |
| 🔴 Vermelha | Pesada    | V > 0.003 m³          |
| 🟢 Verde    | Média     | 0.0015 < V ≤ 0.003 m³ |
| 🔵 Azul     | Leve      | V ≤ 0.0015 m³         |

### Regras de Empilhamento

| Regra        | Descrição                                      |
| ------------ | ---------------------------------------------- |
| 📦 Mesma cor | Empilhamento irrestrito                        |
| 🔵 Azul      | Pode ser suportada por 🟢 Verde ou 🔴 Vermelha |
| 🟢 Verde     | Pode ser suportada por 🔴 Vermelha             |
| 🔴 Vermelha  | Suporta qualquer categoria                     |

> Caixas mais pesadas **nunca** podem ser colocadas sobre caixas mais leves.

---

## Tecnologias

| Tecnologia                                    | Versão | Uso                                                   |
| --------------------------------------------- | ------ | ----------------------------------------------------- |
| [Three.js](https://threejs.org/)              | r134   | Motor 3D (cena, câmera, luzes, geometrias, materiais) |
| [WebXR Device API](https://immersiveweb.dev/) | —      | Realidade Aumentada (hit-test, anchors, dom-overlay)  |
| HTML5 / CSS3 / ES Modules                     | —      | Interface, estilização e lógica da aplicação          |
| Node.js / npm                                 | —      | Gerenciamento de dependências                         |

---

## Pré-requisitos

- **Dispositivo**: Smartphone Android com suporte a ARCore
- **Navegador**: Google Chrome 90+ com WebXR habilitado
- **Servidor HTTPS**: WebXR exige conexão segura (HTTPS ou `localhost`)
- **Node.js**: v14+ (para instalar dependências)

---

## Instalação e Execução

```bash
# 1. Clonar o repositório
git clone https://github.com/ElianAntunes/webxr-cubagem-picking.git
cd webxr-cubagem-picking

# 2. Instalar dependências
npm install

# 3. Iniciar servidor local
npm start
```

O comando `npm start` executa `npx serve .`, disponibilizando a aplicação em `http://localhost:3000`.

> **Dica:** Para testar no celular na mesma rede, acesse pelo IP local (ex: `https://192.168.x.x:3000`). O WebXR requer HTTPS — use [ngrok](https://ngrok.com/) ou Chrome DevTools Remote Debugging via USB para contornar essa limitação em desenvolvimento.

---

## Como Usar

### 1. Iniciar Sessão AR

Abra a aplicação no navegador e toque em **START AR**. Conceda permissão de acesso à câmera.

### 2. Mapear Superfície

Movimente o dispositivo apontando para uma superfície plana (mesa, chão). Uma **retícula branca** aparecerá sobre o plano detectado. Quando ficar **amarela**, indica superfície horizontal válida.

### 3. Ancorar a Base

Toque na tela com a retícula amarela visível para ancorar o **palete** (Cubagem) ou a **caçamba** (Picking).

### 4. Alocar Caixas

Uma caixa-fantasma translúcida acompanhará o centro da câmera:

- **Wireframe verde** → posição válida — toque para confirmar
- **Wireframe vermelho** → posição inválida (colisão, fora da área ou violação de empilhamento)

Após cada alocação, uma nova caixa é gerada automaticamente.

### 5. Editar / Excluir / Limpar

Use os botões do HUD para alternar entre os modos:

- **✏️ Edição**: Mire em uma caixa → toque para selecionar → reposicione → toque para confirmar
- **❌ Exclusão**: Mire em uma caixa → toque para removê-la
- **🗑️ Limpar**: Remove todas as caixas de uma vez

### 6. Trocar Modo

Alterne entre **Cubagem** e **Picking** a qualquer momento — a cena é resetada e uma nova base pode ser ancorada.

---

## Estrutura do Projeto

```
webxr-cubagem-picking/
├── webxr_cubagem_picking.html   # Aplicação completa (single-file)
├── package.json                 # Metadata e dependências (three@0.134.0)
├── package-lock.json            # Lock de dependências
├── .gitignore                   # Ignora node_modules/
└── node_modules/                # Dependências instaladas (não versionado)
    └── three/
        ├── build/three.module.js
        └── examples/jsm/webxr/ARButton.js
```

---

## Arquitetura do Código

A aplicação segue uma arquitetura **single-file** organizada em seções bem delimitadas:

```
┌─────────────────────────────────────────┐
│  HTML / CSS                             │
│  ├── Estilos (HUD, botões, crosshair)  │
│  ├── Crosshair central                 │
│  └── DOM Overlay (HUD completo)        │
├─────────────────────────────────────────┤
│  JavaScript (ES Module)                 │
│  ├── IMPORTS                            │
│  ├── CONSTANTES                         │
│  ├── ESTADO GLOBAL                      │
│  ├── INICIALIZAÇÃO                      │
│  │   └── Scene, Camera, Lights,         │
│  │       Renderer, ARButton, Controller │
│  ├── SETUP HUD                          │
│  ├── NOTIFICAÇÕES                       │
│  ├── MODOS E BOTÕES                     │
│  ├── RESETAR CENA                       │
│  ├── CRIAÇÃO DA BASE                    │
│  │   ├── createPallet()                 │
│  │   └── createTruckBed()              │
│  ├── GERAÇÃO DE CAIXAS                  │
│  ├── GHOST BOX                          │
│  ├── VALIDAÇÃO DE POSICIONAMENTO        │
│  │   ├── getBaseBounds()                │
│  │   ├── findHighestSupport()           │
│  │   ├── canStack()                     │
│  │   └── validatePlacement()            │
│  ├── POSICIONAMENTO DO GHOST            │
│  ├── INSTANCIAÇÃO DE CAIXAS             │
│  ├── MÉTRICAS EM TEMPO REAL             │
│  ├── GRAVIDADE                          │
│  ├── EDIÇÃO E EXCLUSÃO                  │
│  ├── TRATAMENTO DO TOQUE                │
│  │   └── onSelect() — máquina de        │
│  │       estados (scanning → placing    │
│  │       → editing / deleting)          │
│  └── LOOP DE RENDERIZAÇÃO               │
│       ├── Hit Testing                   │
│       ├── AR Anchor (anti-drift)        │
│       ├── Ghost update                  │
│       ├── Focus highlight               │
│       └── renderer.render()             │
└─────────────────────────────────────────┘
```

### Fluxo de Estados

```
scanning ──(toque + retícula)──→ placing ──(botão Edição)──→ editing
                                    │                           │
                                    │    (botão Exclusão)       │
                                    └──────────────────→ deleting
```

### Recursos WebXR Utilizados

| Feature       | Tipo     | Finalidade                                          |
| ------------- | -------- | --------------------------------------------------- |
| `hit-test`    | required | Detecção de planos reais para posicionar a retícula |
| `anchors`     | required | Estabilização da base contra drift do tracking      |
| `dom-overlay` | optional | Sobreposição do HUD HTML sobre o feed AR            |
