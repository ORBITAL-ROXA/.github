# ORBITAL ROXA

**Plataforma completa de campeonatos CS2** — do servidor de jogo ao Instagram, construída do zero por um dev solo.

> *"Estudei o código-fonte de projetos open source (G5API, OpenHud, MatchZy), entendi cada camada da stack de esports profissional, e construí minha própria plataforma em cima."*

---

## O Problema

Organizar campeonatos presenciais de CS2 no Brasil exige coordenar dezenas de ferramentas desconectadas: servidor de jogo, painel de admin, stats, brackets, transmissão, highlights, redes sociais. Nenhuma solução unificada existia para o cenário regional.

## A Solução

Um ecossistema de **5 sistemas integrados** que cobre o ciclo completo de um campeonato — da inscrição ao highlight no Instagram.

---

## Arquitetura

```
Jogador → orbitalroxa.com.br (Next.js 16)
              ├── 34 páginas (18 públicas + 16 admin)
              ├── 26 API routes próprias
              ├── Proxy transparente → G5API
              └── MySQL direto (torneios, loja, inscrições, brand)

G5API (Express/TypeScript) ← RCON → Servidor CS2 (MatchZy)
    ↑ Eventos em tempo real (kills, rounds, bombas)
    ↓ SSE streams → Frontend atualiza ao vivo

HUD Broadcast (Electron) ← Game State Integration → CS2
    ↓ Socket.io → Overlays OBS (scoreboard, killfeed, sponsors)

Pipeline de Highlights (Python)
    Demo → Parser → Gravação → FFmpeg overlay → Cloudflare R2
```

---

## Desafios Técnicos Resolvidos

### Engenharia reversa do G5API e MatchZy

Estudei o código-fonte do [G5API](https://github.com/PhlexPle);/G5API) (backend Node.js/Express para gerenciamento de partidas CS2) e do [MatchZy](https://github.com/shobhit-pathak/MatchZy) (plugin C# para CounterStrikeSharp). Entendi:

- O protocolo de comunicação entre servidor e API (`POST /v2` com 12 tipos de eventos)
- O formato de configuração que o MatchZy consome (`GET /matches/:id/config`)
- O sistema de autenticação via API keys por partida
- O fluxo de veto (ban/pick de mapas) com propagação de eventos via SSE

Com esse conhecimento, construí um **frontend completamente novo** (substituindo o G5V original em Vue.js) que se comunica com o G5API via proxy, resolvendo o problema de cookies cross-domain que impedia o deploy em produção.

**Insight chave:** O G5API espera **todos** os payloads POST/PUT/DELETE como array `[{dados}]`, não objeto — um detalhe não documentado que causava crashes silenciosos.

### Sistema de torneios com Double Elimination e Swiss

Implementei do zero dois formatos de bracket:

- **Double Elimination** (8 times, 15 partidas): Winner bracket + Loser bracket + Grand Final, com propagação automática de resultados via `advanceBracket()`
- **Swiss System** (8-16 times): Rounds dinâmicos com pareamento por W/L record, desempate por Buchholz tiebreaker, BO3 automático em rounds decisivos

O estado completo do torneio é serializado como JSON numa única coluna MySQL, permitindo atualizações atômicas sem joins complexos. Um polling automático (`autoAdvanceTournament()`) detecta partidas finalizadas e avança o bracket sem intervenção manual.

### Pipeline de highlights automáticos

Criei um pipeline Python que transforma demos brutas de CS2 em clips editados com HUD customizado:

1. **Parser** (`demoparser2`) — extrai eventos de kill com posição, arma, tipo (headshot, wallbang, through-smoke)
2. **Scoring** — ranqueia plays por impacto: `kills × multiplicadores` (HS=1.5, smoke=1.3, wallbang=1.5, multi=1.2)
3. **Gravação** (CSDM/HLAE) — abre o CS2 e grava cada clip automaticamente
4. **Pós-processamento** (FFmpeg + Pillow) — overlay animado com avatar, time, kills/assists no estilo broadcast
5. **Upload** — envia para Cloudflare R2 via S3-compatible API

Um worker daemon faz polling automático e processa demos pendentes sem intervenção.

### HUD de transmissão customizado

Fork do [OpenHud](https://github.com/JohnTimmermann/OpenHud) (Electron + React + Express), customizado com:

- Overlay completo para OBS: scoreboard, killfeed, player boxes, indicador de bomba
- Sistema de sponsors dinâmico (upload de logo via admin panel)
- Telas de BRB/intervalo com vídeo de fundo e áudio
- Painel de controle em tempo real via Socket.io
- Integração OBS WebSocket para replay automático

### Integração Faceit bidirecional

4 módulos que conectam a plataforma Faceit ao ecossistema:

- **Client** (`faceit.ts`) — wrapper tipado para a Faceit Data API v4
- **Mapper** (`faceit-mapper.ts`) — transforma dados Faceit para o formato interno (com mapeamento de jogadores via Steam ID, threshold de 3+ overlap)
- **Sync** (`faceit-sync.ts`) — orquestra a criação de partidas e stats no G5API
- **Webhook** — recebe 6 tipos de eventos em tempo real e avança o bracket automaticamente

### Brand Command Center com IA

Painel admin completo para gestão de marca com:

- Publicação real no Instagram via Meta Graph API
- IA (Claude Haiku) gera captions no tom da marca, analisa fotos do Google Drive visualmente
- Calendário editorial, pipeline de patrocínio, mídia kit exportável
- Analytics de engagement do Instagram

---

## Stack Técnica

| Camada | Tecnologia |
|--------|-----------|
| **Frontend** | Next.js 16, React 19, Tailwind CSS v4, Framer Motion |
| **Backend** | Express 4, TypeScript, MySQL, Redis, Passport-Steam |
| **HUD** | Electron, React 18, Socket.io, SQLite3, csgogsi |
| **Highlights** | Python, demoparser2, CSDM, FFmpeg, Pillow |
| **IA** | Claude Haiku (Anthropic SDK) |
| **Storage** | MySQL (Railway), Cloudflare R2, Vercel Blob, Redis |
| **Deploy** | Vercel (frontend), Railway (backend + DB), Electron (HUD local) |
| **Integrações** | Steam OpenID, Faceit API v4, Meta Graph API, Google Drive API, Twitch |

## Números

| Métrica | Valor |
|---------|-------|
| Linhas de código (TypeScript) | 51.000+ |
| Linhas de código (Python) | 1.800+ |
| Commits | 400+ |
| Páginas/rotas | 34 |
| API endpoints | 106+ (26 frontend + 80 backend) |
| Integrações externas | 12 serviços |
| Formatos de torneio | 2 (Double Elimination + Swiss) |

---

## Repositórios

| Repo | Descrição | Stack |
|------|-----------|-------|
| [`frontend`](https://github.com/ORBITAL-ROXA/frontend) | Plataforma web + API routes + highlights pipeline | Next.js 16, React 19, Python |
| [`api`](https://github.com/ORBITAL-ROXA/api) | Backend REST + SSE + eventos MatchZy | Express, TypeScript, MySQL |
| [`hud`](https://github.com/ORBITAL-ROXA/hud) | HUD de transmissão + admin panel | Electron, React, Socket.io |

---

**www.orbitalroxa.com.br** | **@orbitalroxa.gg**
