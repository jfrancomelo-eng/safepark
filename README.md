# Safepark · site e aplicativo v0.1

**Site no ar:** https://jfrancomelo-eng.github.io/safepark/

## Conceito

Quem estaciona no Centro do Recife roda quarteirões procurando vaga na Zona Azul, sem saber onde há espaço livre. O Safepark mostra a **ocupação das vagas por micro-região** antes de o motorista chegar, indica as regiões mais livres perto do destino e premia quem libera a vaga avisando a saída (pontos e dias grátis). Também permite **denunciar** uso irregular, com penalidade.

Na v0.1 os dados de vagas são **simulados**; a Etapa 2 prevê câmeras com visão computacional para medir a ocupação real.

## Como o site é feito (base)

HTML, CSS e JavaScript puros (módulos ES), Three.js para a maquete 3D e para a câmera da Etapa 2, sem build. As regras ficam em funções puras (`js/logic.js`), separadas da interface, e os critérios de aceitação rodam no próprio navegador.

Site da entrega 1 da AV2 (ADM Tech, CESAR School, Lente 8 · Mobilidade Inteligente) com o aplicativo v0.1 funcionando dentro da página.

## O que tem
- **Hero 3D**: maquete esquemática do Centro do Recife com as 4 micro-regiões e 1 carro por vaga ocupada (337 carros).
- **App v0.1** (RF01–RF08): mapa 3D clicável, escolha de destino, % do destino e da Zona Azul, classificação em texto, lista das mais livres, aviso de saída com pontos e dias grátis, denúncia com penalidade.
- **Critérios de aceitação ao vivo**: botão que roda CA01–CA10 contra o mesmo código do app.
- **Roadmap**: Etapa 2 com modelo 3D de câmera de visão computacional.

## Arquivos
| Arquivo | Papel |
|---|---|
| `js/data.js` | Camada de dados simulados, com campo `origem` (RF08). Trocar a fonte aqui na Etapa 2. |
| `js/logic.js` | Regras RN01–RN09 em funções puras. |
| `js/criterios.js` | CA01–CA10 executáveis. |
| `js/app.js` | Interface. |
| `js/scene.js` | Cenas 3D (Three.js). |

## Rodar localmente
Módulos ES não abrem via `file://`. Use um servidor simples na pasta:

```bash
python -m http.server 8000
```

## Publicar no GitHub Pages
Coloque estes arquivos no repositório (raiz ou `/docs`) e ative em *Settings → Pages*.

Todos os dados de vagas, ocupação e pontos são simulados.
