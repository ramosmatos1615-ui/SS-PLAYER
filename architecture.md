# Unified TV — arquitetura e direção visual

## Direção visual

Design OLED Glass, alta legibilidade a distância. Fundo quase preto, superfícies translúcidas, filetes ciano e violeta discretos. Layout de centro de mídia com navegação lateral e trilhos horizontais largos, controles focáveis pelo D-pad, alvo de toque confortável e adaptação retrato/paisagem. Tipografia nativa sem condensação excessiva. Microanimações curtas de foco e transição, sem brilho contínuo que prejudique leitura.

Alternativas consideradas: Streaming editorial (0,04), OLED Glass (0,04), painel esportivo neon (0,03). Escolhida OLED Glass por atender TVs e reforçar o pedido do usuário.

Marca: “Unified TV — suas fontes, uma só navegação”; personalidade organizada, cinematográfica e confiável. Ícone: duas telas de vidro convergindo para um quadro/play único.

## Arquitetura incremental

- App: Expo Router, React Native, TypeScript e NativeWind do starter fixo.
- Domínio: parser M3U em TypeScript puro; modelos de fonte, canal, grupo e preferência; deduplicação conservadora que mantém a fonte/variante de cada canal.
- Persistência MVP: AsyncStorage local para playlists e preferências. Credenciais nunca vão para logs nem servidor neste estágio.
- Reprodução: expo-video para streams HTTP compatíveis com player nativo; formato/DRM dependem do dispositivo e da licença da fonte.
- Backend: starter Express/tRPC e MySQL estão disponíveis, mas não serão usados para transmitir ou guardar credenciais no MVP. Futuras funções sincronizadas precisam de desenho de segurança, criptografia e consentimento.
- Futuro: módulos isolados para XMLTV, Xtream, conectores pessoais, atualização em background, metadados, DVR e esportes; cada um requer implementação/teste próprio.

## Plataforma

Starter gerenciado Expo (Android/iOS/Web). O APK/AAB de release é solicitado pelo usuário no painel Manus depois de salvar uma versão; este ambiente não compila nem assina binários nativos. Android TV/Fire TV precisam de teste em hardware real; o suporte não será alegado só porque o app roda no Preview.
