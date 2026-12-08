# Pipoca Party

Party game 3D cooperativo no navegador (PC e celular). Os **Pipos** atravessam mapas cheios de obstáculos em equipe e resgatam quem congelar.

## Jogar
Abra `index.html` num servidor estático (por exemplo GitHub Pages). Não precisa de instalação nem de build.

## Personagens
| Pipo | Classe | Papel |
| --- | --- | --- |
| Broto | Planta | Tanque: 2 vidas, Folhas, invulnerável em área |
| Garra | Fera | Empurrão forte e Pisão |
| Gota | Água | Dash longo, Jato e Cuspe de água |

Os modelos são feitos em código (Three.js) em `buildAxieModel` no `script.js`. As imagens `pipo_*.png` são capturas desses modelos.

## Configuração rápida (`script.js`)
- `GAME_TITLE`: nome do jogo (aba e tela inicial).
- `PASSWORD_ENABLED`: tela de senha (desligada).
- `MUSIC_ENABLED`: trilha sonora. Desligada até termos uma música com direitos confirmados; a faixa antiga foi retirada deste repositório.

## Créditos
- [three.js](https://threejs.org) r128, licença MIT (`vendor/three-LICENSE.txt`).
- Fontes Fredoka e Titan One via Google Fonts (SIL Open Font License).
