# Unified TV

Aplicativo reprodutor para Android TV e dispositivos móveis. Ele não fornece listas, canais nem transmissões: o usuário adiciona conteúdo de fontes próprias/licenciadas.

## Funcional nesta versão

- Interface em tema escuro OLED, com navegação lateral e categorias.
- Importação de múltiplas playlists M3U/M3U8 por URL ou arquivo local.
- Catálogo Xtream Codes de TV e VOD; credenciais guardadas em armazenamento seguro do dispositivo, não no catálogo comum.
- Importação de XMLTV por URL, guia por dia até sete dias para frente/atrás e associação por `tvg-id`.
- Multi-view de até quatro streams diretos compatíveis, simultaneamente.
- Catálogo unificado, busca por nome/grupo/fonte e filtro por categoria.
- Favoritos e fontes salvos localmente no dispositivo.
- Intervalo configurável para atualizar listas remotas ao abrir o app (manual, 6, 12 ou 24 horas).
- Reprodução de streams compatíveis com o player nativo via `expo-video`.
- Integração de launcher Android TV e touchscreen opcional em manifesto de build.
- Tela para inserir manualmente tokens e URLs de TMDB, serviços esportivos, Stalker/MAG, servidores de mídia, DVR e sincronização; as entradas ficam em `expo-secure-store` no aparelho.
- Busca manual de metadados no TMDB, com atribuição visível, e leitor de eventos para endpoints JSON compatíveis, incluindo o formato de fixtures da API-Football (chaves/endpoints fornecidos pelo usuário).
- Testes: `pnpm check`, `pnpm test` e exportação Expo Web validados nesta revisão.

## Ainda não implementado

Os campos de configuração de APIs não equivalem a conectores prontos. Ainda faltam a integração Stalker/MAG e add-ons, conectores Jellyfin/Emby/Plex/NAS/Trakt/SIMKL, associação automática dos resultados TMDB ao catálogo, painel esportivo com ligas/estatísticas/preferência anti-spoiler (há apenas consulta sob demanda a endpoint JSON, inclusive API-Football), EPG/catch-up do provedor, gravação DVR/USB/SMB/servidor, atualização em segundo plano com o app fechado, pausa ao vivo, perfis e controle parental, backup/restauração, sincronização entre aparelhos com criptografia ponta a ponta, downloads offline, legendas IA e validação de codecs/dispositivos reais. A chave esportiva depende do contrato/quota do endpoint informado; não há feed esportivo próprio. Esses recursos exigem APIs, protocolos, permissões, backend ou validação nativa adicionais e não são simulados como se estivessem concluídos.

## Desenvolvimento

```sh
pnpm check
pnpm test
```

Preview usa Expo Web; teste em Android TV e Fire TV requer build e aparelho físico. O projeto-fonte é Expo/React Native, não o projeto Apktool decompilado anexado pelo usuário. Para APK Android (uso pessoal) ou AAB de Play Store, inicie o build no painel Manus após salvar a versão. Este workspace não gera nem assina binário nativo; portanto, este pacote não contém APK.

### Controle parental configurável
Na tela Configurações, a criação de perfil infantil permite informar nome, PIN, limite diário em minutos (campo vazio significa sem limite) e categorias bloqueadas separadas por vírgulas. O PIN é validado e processado pelo módulo local de perfis, que persiste apenas o hash.


### Segurança de perfis infantis
Novos PINs usam PBKDF2-HMAC-SHA-256 com salt aleatório e 210.000 iterações. Hashes legados são aceitos para compatibilidade e podem ser substituídos ao redefinir o PIN.

## Preferências de reprodução SS PLAYER
A tela Configurações oferece enquadramento padrão, reprodução automática e memória do último conteúdo. As preferências são armazenadas localmente no AsyncStorage. O player externo VLC ainda não está integrado e não é apresentado como funcional.

### Reprodutor externo VLC
Em Configurações > Reprodução, é possível selecionar Player interno ou VLC externo. Com VLC selecionado, o app encaminha o endereço original do conteúdo para o pacote Android `org.videolan.vlc`. O VLC deve estar instalado. Essa integração abre o aplicativo externo e não fornece controle remoto bidirecional do VLC dentro do SS PLAYER.


### Atualização da navegação Ao vivo
A tela de TV ao vivo exibe canais mesmo quando não há identificador XMLTV, e permite filtrar o catálogo unificado por categoria, nome e fonte. Canais sem EPG continuam reproduzíveis. Consulte `STATUS-FUNCOES.md` para limitações de validação e recursos dependentes de serviços externos.
