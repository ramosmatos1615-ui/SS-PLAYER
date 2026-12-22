# Status das funções desta versão

## Integradas no aplicativo

- Múltiplas listas M3U/M3U8 e Xtream em catálogo unificado.
- Atualização e remoção correta de fontes Xtream.
- Séries Xtream e episódios.
- XMLTV/EPG por URL global e detecção de URL XMLTV no cabeçalho M3U (`url-tvg`, `x-tvg-url` e `tvg-url`).
- Download inicial do EPG anunciado pela playlist ao importar a lista, além da atualização do EPG global e dos feeds XMLTV por fonte quando a atualização é executada.
- Mesclagem dos programas XMLTV sem apagar o último guia válido quando uma fonte falha.
- Backup JSON versionado com validação e remoção de credenciais Xtream.
- Exportação e restauração de backup pelo menu.
- Perfis infantis locais com PIN, categorias bloqueadas e limite diário.
- Teste/listagem de bibliotecas Jellyfin, Emby e Plex usando token e URL inseridos pelo usuário.
- Camada DVR com agendamento, conflitos, timeshift e tarefas HTTP para um servidor DVR configurado pelo usuário.
- Camada de sincronização com PBKDF2 + AES-256-GCM e cliente HTTP push/pull para endpoint fornecido pelo usuário.
- Projeto configurado para Android TV e celular; APK instalável ainda não foi gerado/validado nesta entrega.

## Ainda dependem de provedor ou hardware externo

- DVR efetivo depende de um servidor HTTP DVR compatível; o app não acessa USB/SMB diretamente nesta versão.
- Sincronização efetiva depende de um endpoint compatível com o protocolo do módulo.
- Conteúdo completo de Jellyfin/Emby/Plex depende do servidor e de endpoints adicionais do provedor.
- Stalker/MAG, Trakt/SIMKL, Plex Pass, catch-up proprietário, downloads offline DRM, legendas IA e feed esportivo proprietário exigem APIs/contratos específicos e não podem ser validados sem esses serviços.

## Continuação SS PLAYER — navegação da TV ao vivo

- A tela **Ao vivo** agora mantém visíveis também os canais sem `tvg-id`/XMLTV; antes, esses canais podiam desaparecer da grade mesmo tendo endereço de reprodução válido.
- Adicionada filtragem por categoria diretamente na tela de TV ao vivo, com categorias derivadas do catálogo unificado de todas as listas.
- A busca global agora filtra os canais da tela Ao vivo por nome, categoria e fonte, sem alterar o endereço original nem a origem do item.
- Incluído contador de canais visíveis e ação para limpar os filtros ativos.
- Para canais sem XMLTV, a tela informa ausência de programação, mas mantém o botão de reprodução disponível.

## Continuação SS PLAYER — alterações desta entrega

- Identidade do aplicativo atualizada para **SS PLAYER** no Expo.
- Atualização automática configurável: manual, 15 minutos, 30 minutos, 1, 3, 6, 12, 24 ou 48 horas.
- Corrigido o botão **Atualizar fontes agora**: a atualização manual agora força a verificação mesmo quando o intervalo está em Manual.
- Durante a atualização agendada ou manual, o XMLTV configurado em Configurações também é baixado e analisado automaticamente; em caso de falha, o último guia válido é preservado.

## Limitações que permanecem

- A atualização periódica ocorre enquanto o aplicativo está ativo. O Android pode suspender a execução em segundo plano quando o app é fechado; esta versão ainda não configura uma tarefa nativa persistente de WorkManager.
- A descoberta automática por playlist depende de o provedor publicar `url-tvg`, `x-tvg-url` ou `tvg-url` no cabeçalho M3U. Listas Xtream sem metadado XMLTV ainda precisam da URL global ou configuração específica futura.
- A atualização periódica ainda não usa WorkManager nativo; depende do app permanecer ativo.
- A execução completa da suíte Vitest e a verificação TypeScript integral não puderam ser realizadas porque as dependências Node não estão instaladas e o gerenciador pnpm não pôde ser obtido neste ambiente.
- O APK não foi compilado nem testado nesta entrega: o ambiente disponível não possui dependências Node instaladas nem Android SDK/Gradle.

## Continuação visual SS PLAYER — 19/12/2026

- Identidade da marca na navegação principal atualizada de `UNIFIED TV` para `SS PLAYER`.
- Textos de exportação de backup e aviso de conteúdo atualizados para a marca SS PLAYER.
- Removido o corte fixo de 100 itens na grade principal. A lista agora entrega todo o catálogo filtrado ao `FlatList`, que mantém renderização virtualizada para catálogos extensos.
- Preservados os recursos e módulos anteriores; nenhuma função existente foi removida nesta alteração.

### Validação desta continuação
- Conferida a alteração de marca e a remoção do limite fixo de 100 itens no código-fonte.
- Não foi possível executar `tsc`, testes Vitest ou gerar APK nesta sessão porque as dependências Node (`node_modules`) e o Android SDK/ambiente Gradle de build não estão disponíveis.
- A imagem de Filmes apresentada é uma referência visual de desenvolvimento, não uma captura de uma build executável.

## Continuação do catálogo — 2026-12-19
- Criado classificador conservador para separar canais ao vivo, filmes, séries e categorias esportivas a partir de marcadores Xtream e nomes de grupos M3U.
- Adicionadas entradas próprias no menu lateral para Filmes, Séries e Esportes, mantendo as telas e módulos existentes.
- As páginas usam o catálogo unificado e preservam a origem/URL de cada item; não criam uma cópia separada dos conteúdos.
- O guia EPG da página Ao Vivo agora limita a listagem aos itens classificados como canais ao vivo.
- Incluídos testes unitários para classificação M3U/Xtream e filtragem do catálogo.
- Classificação de listas M3U é heurística baseada em nomes de grupos; grupos não padronizados podem exigir ajuste manual ou regras adicionais.


## Continuação do player OLED Glass — 19/12/2026
- Player interno recebeu uma camada de controles própria, com identidade OLED Glass e foco visual adequado para navegação por controle remoto.
- Adicionados comandos de voltar 10 segundos, avançar 10 segundos, pausar/continuar e alternar enquadramento entre conter e preencher a tela.
- A reprodução continua usando `expo-video`; o player nativo mantém Picture-in-Picture quando suportado.
- Mantida a identificação da fonte de cada conteúdo.
- Limitação: seleção de faixas de áudio/legendas, integração VLC e recuperação avançada de falhas ainda não foram implementadas nesta etapa. Os comandos de busca dependem de o fluxo permitir seek.
- Validação: revisão estática do trecho alterado; testes TypeScript, testes automatizados e APK ainda não executados por ausência das dependências/SDK no ambiente.


## Central de Esportes — continuação 19/12/2026
- A página Esportes consulta o endpoint esportivo configurado em Integrações usando a chave salva no armazenamento seguro.
- A tela apresenta confrontos retornados pela API, com liga, equipes, placar quando fornecido e horário quando ainda não há placar.
- A lista limita a exibição a partidas com início entre hoje e os próximos sete dias e exclui estados reconhecidos como encerrados/cancelados.
- Foi incluída atualização manual dos jogos e atalho para configurar o Sports Hub.
- Associação de canal é conservadora: só oferece abertura direta quando encontra exatamente um canal ao vivo cujo nome/grupo contém o nome de uma das equipes. Quando há zero ou múltiplas correspondências, informa que o canal não foi identificado ou exige escolha manual.
- Não são gerados jogos, placares ou canais de demonstração.
- Limitações: exige endpoint/API esportiva e chave válidos configurados pelo usuário; não há feed esportivo próprio. A associação por nome é heurística e pode não reconhecer apelidos, abreviações ou canais nomeados por liga/competição. Escudos, relógio de jogo e estatísticas detalhadas ainda não foram adicionados.
- Validação: revisão estática do código. `tsc` não pôde concluir porque `node_modules` não está instalado (faltam `expo/tsconfig.base`, `expo/types`, `nativewind/types` e tipos Node); testes automatizados e APK não foram executados.

## Player — seleção de faixas — 19/12/2026
- Adicionados controles OLED Glass para abrir os menus de áudio e legendas no player interno.
- As opções são carregadas a partir do evento `sourceLoad` e das faixas realmente anunciadas pelo fluxo; não são apresentados idiomas fictícios.
- Permite selecionar faixas de áudio disponíveis, selecionar legendas disponíveis e desativar legendas.
- Quando o fluxo não disponibiliza faixas alternativas, a interface informa essa limitação sem simular opções.
- Implementação baseada nas propriedades `availableAudioTracks`, `availableSubtitleTracks`, `audioTrack` e `subtitleTrack` do `expo-video` 58.
- Limitação: suporte efetivo depende do formato/manifesto e do suporte do decoder; legendas externas ainda não são carregadas por URL/arquivo. VLC externo não foi integrado nesta etapa.
- Validação: revisão estática do código e conferência da API documentada do expo-video 58; testes de execução, TypeScript integral e APK ainda pendentes por falta de dependências instaladas/Android SDK neste ambiente.


## Recuperação de reprodução e foco D-pad — 19/12/2026
- O player interno agora observa mudanças de estado da reprodução e apresenta um painel de erro quando `expo-video` informa falha no fluxo.
- Incluído comando para tentar novamente, substituindo a fonte atual e reiniciando a reprodução sob ação do usuário.
- Os controles principais do player, áudio, legendas e tentativa de recuperação agora têm estado de foco visível ao navegar com controle remoto.
- Preservados os comandos de 10 segundos, pausa/continuação, preenchimento de tela, seleção de faixas e Picture-in-Picture.
- Limitação: a detecção depende dos estados/erros reportados pelo decoder; não detecta de forma confiável todo caso de vídeo congelado ou tela preta sem erro. VLC externo ainda não foi integrado.
- Validação: inspeção estática do código e conferência da estrutura do ZIP. `node_modules` não está presente, então TypeScript e Vitest não puderam ser executados; Android SDK/build não foram validados e APK não foi gerado.

## Configurações — controle parental configurável — 19/12/2026
- O formulário de criação de perfil infantil agora permite definir o limite diário em minutos (ou deixar vazio para não impor limite) e editar a lista de categorias bloqueadas separadas por vírgulas.
- Valida nome obrigatório, PIN de 4 a 8 dígitos e limite diário inteiro entre 1 e 1440 minutos.
- Mantém o armazenamento local dos perfis e o hash do PIN pelo módulo existente; não salva o PIN em texto puro.
- Validação realizada por inspeção estática do fluxo e das interfaces do módulo `profiles.ts`. Suíte automatizada/TypeScript e APK continuam pendentes por falta de dependências e SDK Android neste ambiente.


## Segurança dos perfis — fortalecimento do PIN — 19/12/2026
- Novos PINs são armazenados como verificador PBKDF2-HMAC-SHA-256 com salt aleatório de 128 bits e 210.000 iterações.
- A verificação aceita os hashes SHA-256 legados já gravados, evitando bloquear perfis existentes após a atualização.
- A validação PBKDF2 limita os parâmetros aceitos para impedir valores de iteração abusivos vindos de armazenamento adulterado.
- Incluídos testes para criação/verificação PBKDF2, salts diferentes e compatibilidade com hashes legados.
- Validação estática do diff; execução de Vitest/TypeScript ainda depende das dependências do projeto, ausentes neste ambiente. APK não gerado.

## Preferências de reprodução — 19/12/2026
- Adicionada seção de preferências em Configurações: enquadramento padrão (ajustar/preencher), início automático da reprodução e memória do último conteúdo.
- Preferências persistidas localmente em AsyncStorage, sem substituir configurações de integração ou credenciais guardadas no SecureStore.
- O player interno lê as preferências ao abrir: aplica o enquadramento padrão, respeita a opção de não iniciar automaticamente e grava os dados do último conteúdo quando a memória está ativada.
- A seleção do player externo VLC continua indisponível; a interface informa que somente o player interno está integrado nesta versão, evitando apresentar uma opção falsa.
- Validação: revisão estática dos trechos alterados e conferência dos nomes de propriedades de MediaItem. TypeScript, Vitest e APK não foram executados por ausência de node_modules e SDK Android.

## Seleção de reprodutor — VLC externo — 19/12/2026
- Configurações agora permitem escolher entre Player interno e VLC externo, persistindo a preferência junto das demais preferências de reprodução.
- Ao abrir um conteúdo com VLC selecionado, o player interno não inicia automaticamente; a tela apresenta uma ação explícita para abrir o endereço original no pacote Android `org.videolan.vlc` por intent.
- Se o VLC não estiver instalado ou o Android não aceitar a intent, a tela informa que não foi possível encaminhar o conteúdo.
- Os controles de seek, pausa, enquadramento, áudio e legendas do player interno ficam desativados quando VLC externo está selecionado, evitando controles que não comandariam o aplicativo externo.
- Limitação: esta integração é por encaminhamento externo Android; o SS PLAYER não controla o VLC remotamente, não recebe estado/posição de reprodução e não garante suporte a todo protocolo/codec. Exige VLC instalado e intent compatível no dispositivo.
- Validação: revisão estática do código e checagem de integridade do ZIP. TypeScript/Vitest não puderam ser executados porque `node_modules` não existe; APK não compilado porque o SDK Android/ambiente de build não está disponível.


## EPG em segundo plano — WorkManager — 19/12/2026
- Adicionada dependência AndroidX WorkManager e um `PeriodicWorkRequest` com requisito de rede conectada.
- O módulo nativo `SSEpgRefresh` recebe as URLs XMLTV global e por fonte, agenda/cancela a tarefa conforme o intervalo selecionado e expõe o cache ao JavaScript.
- O Worker baixa feeds XMLTV, aceita resposta gzip, limita cada download a 40 MB e mantém o último arquivo válido quando uma atualização falha.
- Ao iniciar o app, o catálogo importa os XMLTV em cache e mescla os programas sem apagar os dados existentes.
- A periodicidade mínima do WorkManager é 15 minutos e o Android executa tarefas periódicas de forma aproximada, respeitando economia de bateria e conectividade; não é uma garantia de horário exato.
- Limitação importante: esta integração foi adicionada ao projeto Android nativo e ainda precisa de build/execução em dispositivo para validar autolinking, dependência AndroidX, cache e ponte React Native. O cache só pode ser lido pelo app na próxima abertura; a UI não é atualizada em tempo real enquanto o processo está encerrado.
- Validação nesta sessão: inspeção estática dos arquivos e integridade do ZIP. Sem `node_modules`/Android SDK disponíveis, não foi possível executar TypeScript, Vitest ou compilar APK.

## Favoritos e continuar assistindo — continuação 19/12/2026
- Cada item passa a registrar `lastWatchedAt` (data ISO) quando o usuário inicia sua reprodução.
- A Home ganhou a faixa "Continuar assistindo", ordenada do conteúdo aberto mais recentemente para o mais antigo e limitada aos 12 registros recentes para manter navegação leve.
- O registro de histórico é persistido no AsyncStorage junto da biblioteca e incluído nos schemas de backup e sincronização criptografada, mantendo compatibilidade com bibliotecas antigas (campo opcional).
- A atualização do histórico preserva o endereço original armazenado no catálogo. Em itens Xtream, a URL resolvida com credenciais é usada somente para reprodução e não substitui o localizador interno da biblioteca.
- Validação desta etapa: inspeção estática, conferência de referências de estilo e teste de round-trip do campo no teste de backup. Não foi possível executar TypeScript/Vitest porque `node_modules` não está instalado; APK ainda depende do ambiente Android de build.

## Sincronização sem perda de dados — continuação
- Adicionada função `mergeLibraryStates` para combinar bibliotecas local e remota sem substituir integralmente os dados do aparelho.
- Mantém itens e fontes exclusivos de cada dispositivo; para itens com o mesmo ID, preserva favorito marcado em qualquer dispositivo e o registro de reprodução mais recente.
- Mescla a programação EPG sem duplicar eventos com mesma identificação/canal/horário/título; ordena os programas por início.
- Preferências locais têm precedência, enquanto valores remotos ausentes podem completar as configurações.
- Adicionado teste Vitest cobrindo união de fontes, itens, favoritos, histórico, configurações e EPG.
- Limitação: a função de merge está disponível no módulo de sincronização; o fluxo push/pull ainda requer endpoint compatível e a chamada de merge pelo fluxo de interface deve ser validada na integração final.

## Segurança da sincronização — validação de envelope — 19/12/2026
- O envelope recebido agora rejeita parâmetros PBKDF2 abaixo de 100.000 ou acima de 1.000.000 iterações, evitando aceitar configurações fracas ou cargas computacionais abusivas vindas de um endpoint remoto.
- A descriptografia exige salt com 16 bytes, IV AES-GCM com 12 bytes e ciphertext com pelo menos 16 bytes (tag de autenticação GCM).
- Mantida compatibilidade com envelopes gerados pelo próprio app (310.000 iterações, salt 16 bytes e IV 12 bytes).
- Validação estática do patch; testes automatizados, TypeScript e APK continuam pendentes por falta de dependências e SDK Android.

## Sincronização integrada — rodada segura de merge — 19/12/2026
- Adicionada `synchronizeLibrary(client, localState)`: baixa e descriptografa o estado remoto via cliente, mescla com o estado local e publica o estado consolidado.
- A ordem é pull → merge → push; se a leitura remota falhar, a função não publica estado parcial nem substitui a biblioteca local.
- Incluído teste Vitest cobrindo preservação de fontes e itens exclusivos locais e publicação do estado mesclado.
- Limitação: o componente de configurações ainda precisa chamar essa função mediante ação explícita do usuário e endpoint compatível; sincronização automática/contínua entre aparelhos não está ativa nesta etapa.
- Testes automatizados e TypeScript ainda não executados por ausência de dependências instaladas; APK não compilado.


## Sincronização — botão conectado nas Configurações — 19/12/2026
- O botão “Sincronizar biblioteca agora” chama a rodada completa `pull → merge → push` do módulo `lib/sync.ts`.
- A biblioteca local é carregada por uma leitura estrita (falha de armazenamento/JSON inválido cancela a operação em vez de assumir biblioteca vazia) e só é gravada após o servidor aceitar o estado mesclado; falhas de rede, autenticação, validação ou descriptografia não acionam `saveLibrary`.
- Endpoint, frase secreta e token Bearer opcional são mantidos no SecureStore. A frase secreta nunca é copiada para AsyncStorage nem enviada em texto puro: somente o envelope AES-256-GCM é transmitido.
- A interface valida URL e exige HTTPS, liberando HTTP apenas para localhost, e apresenta o total de fontes, conteúdos e programas EPG após sucesso.
- Limitação: o teste com servidor real depende de um endpoint compatível e credenciais fornecidos pelo usuário; não foi possível afirmar compatibilidade com um serviço externo sem essa configuração.
- Validação desta alteração: revisão estática do fluxo e da tipagem aparente; TypeScript/Vitest e APK ainda dependem da instalação de dependências e SDK Android.

## Sincronização — primeira utilização do endpoint — 19/12/2026
- A leitura remota agora reconhece HTTP 404 (biblioteca ainda não criada) e HTTP 204 (armazenamento vazio) como estado remoto inicial vazio.
- Na primeira sincronização, o app mescla esse estado vazio com a biblioteca local e publica o envelope criptografado via POST.
- Falhas diferentes de 404/204 continuam interrompendo o fluxo; erro de autenticação, servidor indisponível ou envelope inválido não são tratados como biblioteca vazia.
- Incluído teste automatizado para o fluxo GET 404 → POST inicial. A execução do Vitest continua pendente porque as dependências não estão instaladas neste ambiente.
- Contrato HTTP do servidor documentado em `docs/SYNC-PROTOCOL.md`, incluindo respostas de primeira utilização, autenticação, HTTPS e isolamento por conta.


### Sincronização — reforço dos testes de primeira utilização — 19/12/2026
- Adicionados testes para bootstrap remoto com HTTP 204, incluindo verificação da descriptografia do envelope publicado quando Web Crypto está disponível.
- Adicionada cobertura para garantir que HTTP 401/403 não sejam confundidos com biblioteca remota vazia.
- Adicionada cobertura para envelope remoto inválido: o fluxo deve parar antes de publicar.
- Testes adicionados ao código, mas não executados neste ambiente porque as dependências do projeto não estão instaladas e o acesso ao registry está indisponível.

## EPG/XMLTV — compatibilidade e validação do parser — 19/12/2026
- O parser agora aceita atributos XML com aspas simples ou duplas, além de entidades numéricas hexadecimais (por exemplo, `&#x1F3AC;`).
- Conteúdo CDATA é preservado como texto, inclusive quando contém sinais de menor/maior, sem ser confundido com tags XML.
- Datas impossíveis (como 30 de fevereiro), horários inválidos e offsets de fuso fora do intervalo são rejeitados em vez de normalizados silenciosamente.
- Mantida a leitura dos feeds XMLTV que usam atributos com aspas duplas, entidades comuns e offsets padrão.
- Foram adicionados casos de teste Vitest para CDATA, atributos com aspas simples, entidades hexadecimais e datas/offsets inválidos.
- Validação executada nesta etapa: compilação isolada de `lib/xmltv.ts` com o TypeScript global e verificações Node para os casos novos e regressões básicas. A suíte Vitest integral e o APK continuam pendentes por ausência de `node_modules` e Android SDK.


### Catálogo multi-lista e parser M3U — revisão adicional
- O parser M3U agora aceita atributos EXTINF com aspas simples ou duplas e reconhece a diretiva EXTINF sem diferenciar maiúsculas/minúsculas.
- A atualização de uma fonte agora também aplica um catálogo vazio quando o servidor respondeu com sucesso. Isso remove itens antigos daquela fonte que já não existem; falhas de rede continuam preservando os últimos dados válidos.
- Variantes de streams com URLs diferentes continuam preservadas na unificação do catálogo.
- Teste novo adicionado para atributos com aspas simples e diretiva EXTINF em minúsculas. A suíte completa ainda depende da instalação das dependências do projeto.

## Xtream — resolução de endereço de reprodução — 19/12/2026
- A URL de reprodução agora é montada por uma função central, validando protocolo HTTP/HTTPS, ID numérico e extensão segura.
- O endereço base é normalizado, evitando barras duplicadas e preservando prefixos de caminho do servidor.
- Usuário e senha são codificados como segmentos de caminho, evitando que caracteres como espaço, `@` e `/` quebrem a URL.
- A extensão informada pelo provedor para canais ao vivo agora é preservada; quando ausente ou inválida, usa `m3u8`. Filmes e episódios usam `mp4` como fallback.
- A URL com credenciais continua sendo criada somente no momento da reprodução; o catálogo mantém o localizador interno `unifiedtv-xtream://` e o histórico não grava a URL resolvida.
- Adicionados testes para extensão `.ts` ao vivo, prefixo de caminho, credenciais com caracteres especiais, ID inválido e extensão insegura.
- Validação executada: compilação isolada de `lib/xtream.ts` e `lib/m3u.ts` com TypeScript global. Vitest integral e APK ainda pendentes por ausência de dependências/SDK Android.

### Player interno — proteção de comandos — 19/12/2026
- Comandos de play/pause agora tratam falhas sem deixar o estado visual alternado incorretamente.
- Avançar/voltar 10 segundos verificam se o fluxo expõe duração navegável; em canais ao vivo sem timeline, o app informa que a operação não está disponível em vez de enviar um seek inválido.
- Tentativa de recuperação evita acionamentos duplicados enquanto já existe uma tentativa em andamento e mantém a URL original do item.
- Validação em aparelho Android TV ainda pendente; o player depende do comportamento do decoder e das capacidades do fluxo.

### Player Android TV — foco e navegação pelo controle remoto — 19/12/2026
- Controles do player, botão de voltar, tentativa de recuperação e abertura do VLC foram marcados como focáveis para navegação por D-pad/controle remoto.
- O botão principal de play/pause recebe preferência inicial de foco no player interno, e o estado visual de foco usa o destaque ciano OLED Glass já existente.
- Opções de áudio/legendas e botão de fechar do seletor de faixas agora também exibem foco visível ao navegar pelo controle remoto.
- Mantidos os comandos e o desenho geral do player; esta etapa não altera a lógica de reprodução nem adiciona controles não suportados pelo decoder.
- Validação: revisão estática do JSX e das propriedades de foco. Teste de navegação real depende de Android TV/emulador com controle remoto; TypeScript/Vitest e APK seguem pendentes por ausência das dependências e SDK.

## Home OLED Glass — trilhos e foco Android TV — 19/12/2026

- Adicionada uma faixa horizontal de Favoritos na Home, acima de Continuar assistindo, reunindo canais, filmes e séries marcados pelo usuário.
- O atalho “Ver todos” leva à página completa de Favoritos.
- Os cartões da faixa de Favoritos e Continuar assistindo agora são explicitamente focalizáveis por D-pad e exibem contorno ciano OLED quando recebem foco.
- A navegação lateral recebeu foco explícito e estado visual distinto do item apenas selecionado; Início recebe foco preferencial inicial para controle remoto.
- Cartões do catálogo também recebem foco visível ao navegar com controle remoto.
- Não foram alterados o formato de dados, URLs, importação, reprodução ou funções existentes.
- Validação desta etapa: verificação sintática JSX/TypeScript isolada via transpileModule; testes de interação e compilação completa continuam pendentes por ausência de node_modules/SDK Android.


## Filmes e séries — página de detalhes OLED Glass — 19/12/2026
- A seleção de um cartão nas páginas Filmes e Séries agora abre uma página/modal de detalhes antes da reprodução, em vez de iniciar o fluxo imediatamente.
- A tela apresenta título, categoria e fonte originais do item, com ações para reproduzir/abrir temporadas e episódios, adicionar/remover dos Favoritos e voltar ao catálogo.
- Quando a lista não fornece sinopse, classificação ou metadados editoriais, a interface informa isso explicitamente em vez de inventar informações. A arte provisória usa a inicial do título, pois o modelo atual de `MediaItem` não contém poster/capa.
- A lista de episódios Xtream e o botão de retorno agora também têm foco visível para navegação D-pad.
- O visual segue a paleta OLED Glass existente; nenhum campo, URL, fonte ou mecanismo de reprodução foi removido.
- Validação executada: transpilação isolada do TSX com TypeScript global, sem diagnósticos sintáticos. Testes completos, integração em aparelho e APK permanecem pendentes por falta de dependências/SDK Android.

## Central de Esportes — revisão de partidas e canais — 19/12/2026
- A lista de partidas agora prioriza jogos ao vivo e futuros, limitados ao dia atual e aos seis dias seguintes; partidas encerradas e partidas passadas não são exibidas.
- Partidas ao vivo são mantidas mesmo quando o horário de início já passou, desde que o início seja no dia atual.
- A normalização da API ignora registros sem nomes reais de ambas as equipes ou sem data válida, em vez de inventar "Casa", "Visitante" ou horários.
- A associação de transmissão exige que os nomes completos das duas equipes apareçam nos metadados do canal. Nome de liga/grupo genérico não basta.
- Quando há uma única correspondência, o botão abre o canal. Quando há várias, a interface oferece as opções para escolha manual; não escolhe uma transmissão arbitrariamente.
- A API esportiva continua sendo uma integração externa configurada pelo usuário. Sem endpoint/chave válidos, não há placares, partidas, escudos ou canais fictícios.
- Foram adicionados testes para janela de partidas, jogos encerrados/passados, associação conservadora, ambiguidades e registros malformados. Execução da suíte completa ainda depende das dependências do projeto.


## Central de Esportes — escudos e relógio — 19/12/2026
- O modelo de partida agora preserva os escudos de cada equipe quando a API fornece URLs, o tempo decorrido quando disponível e a rodada da competição.
- A normalização de fixtures API-Football lê `teams.home.logo`, `teams.away.logo`, `fixture.status.elapsed` e `league.round`; os campos são opcionais para manter compatibilidade com endpoints JSON genéricos.
- Os cartões da Central exibem escudos reais recebidos pela API, rodada e minuto de jogo quando fornecidos. Não são criados escudos ou relógios fictícios.
- A interface mantém nomes e placares como texto acessível quando não há escudo/placar fornecido.
- Teste de mapeamento de escudos, rodada e minuto adicionado a `tests/externalApis.test.ts`. A suíte Vitest completa, teste com API real e APK continuam pendentes.

## Central de Esportes — filtros e atualização automática — 19/12/2026
- Adicionado filtro horizontal por campeonato, com opção “Todas”; a lista de campeonatos é derivada exclusivamente das partidas válidas recebidas da API.
- A comparação de nomes de campeonatos ignora diferenças de acentuação e caixa, sem modificar o texto original exibido.
- Enquanto a página Esportes estiver aberta, o app solicita atualização dos dados a cada 90 segundos; ao sair da página, o temporizador é cancelado.
- Os botões de atualização, configuração e seleção de transmissões foram explicitamente marcados como focáveis para navegação por controle remoto.
- A atualização automática reutiliza o endpoint e a chave configurados pelo usuário. Não cria partidas, resultados ou canais quando a API falha.
- Adicionado teste unitário para filtro por campeonato e comparação sem acentos. A suíte Vitest completa e a validação em Android TV permanecem pendentes por ausência de node_modules/SDK Android.


## Central de Esportes — organização das partidas
- Separação visual entre partidas ao vivo e próximos jogos, preservando a ordenação recebida pelo filtro temporal.
- Partidas que continuam ao vivo permanecem visíveis mesmo quando o horário de início foi no dia anterior (ex.: jogos que atravessam a meia-noite).
- Testes adicionados para agrupamento e partidas ao vivo iniciadas no dia anterior; suíte completa ainda depende da instalação das dependências.


## Central de Esportes — transmissão preferida por partida — 19/12/2026

- A escolha manual entre canais candidatos pode ser salva por identificador de partida em armazenamento local do dispositivo.
- Ao voltar à Central, a escolha é restaurada e usada automaticamente apenas se o canal ainda constar entre as correspondências seguras daquela partida.
- Se a correspondência salva ficar obsoleta, não é usada; múltiplos candidatos voltam a exigir seleção manual. Uma única correspondência segura continua podendo ser aberta automaticamente.
- As preferências ficam separadas da biblioteca e não alteram URLs, credenciais, listas ou dados da API.
- Testes unitários adicionados para restauração e preferência obsoleta; execução da suíte depende das dependências do projeto.


## Central de Esportes — associação com EPG/XMLTV

- Adicionada correspondência conservadora entre jogos e programas XMLTV: exige os dois nomes das equipes no título/descrição, janela temporal próxima ao início da partida e correspondência exata entre `programme@channel` e `tvg-id` da playlist.
- A Central combina candidatos encontrados pelos metadados diretos com candidatos encontrados pelo EPG, sem duplicar o mesmo item. A interface identifica quando o canal foi confirmado pelo EPG.
- Testes adicionados para correspondência válida, `tvg-id` divergente, programa genérico e programa fora da janela da partida.
- Limitação: o EPG só confirma transmissões quando o provedor XMLTV realmente inclui os nomes das equipes no título ou descrição; não é feita inferência por canal esportivo genérico.


## Guia EPG na lista de canais — programação atual e seguinte

- A página Ao Vivo agora apresenta, em destaque, o programa em exibição (“AGORA”) e o próximo programa (“A SEGUIR”) para cada canal com `tvg-id` e programação XMLTV correspondente.
- Os horários são formatados conforme o horário local do dispositivo; a listagem diária completa permanece disponível abaixo do resumo.
- Canais sem correspondência EPG continuam identificados sem programação inventada.
- A seleção de canal continua usando o item original do catálogo, preservando fonte e endereço de reprodução.
- Alteração de interface ainda precisa de validação visual e navegação D-pad em Android TV real.

## EPG na tela de canais — progresso do programa — 19/12/2026
- A tela Ao Vivo mostra o logo do canal quando a lista fornece uma URL de logo.
- O programa em exibição recebe uma barra de progresso calculada a partir dos horários XMLTV, com minutos decorridos e restantes.
- O relógio da interface é atualizado a cada 30 segundos enquanto a tela está montada, mantendo o progresso atualizado sem depender de uma nova importação EPG.
- Os rótulos AGORA/A SEGUIR só aparecem na visualização de Hoje; ao consultar outros dias, a tela não apresenta indevidamente a programação atual como se pertencesse à data selecionada.
- A função `programProgress` trata intervalos inválidos e limita o percentual ao intervalo de 0 a 100. Foram adicionados testes unitários para esses casos.
- Validação nesta etapa: compilação isolada de `lib/xmltv.ts` com TypeScript global aprovada. Suíte Vitest completa e build Android continuam pendentes por ausência das dependências locais/SDK.

## Guia EPG — grade horizontal por canal — 19/12/2026
- A programação diária de cada canal passou a ser apresentada como uma faixa horizontal de cartões de horário, permitindo percorrer os programas lateralmente sem perder a identificação do canal.
- Cada cartão exibe início/fim e título; o programa atualmente em exibição recebe destaque OLED violeta/ciano e a indicação AGORA.
- A largura dos cartões acompanha a duração do programa dentro de limites para manter leitura e navegação confortáveis em TV.
- Os cartões são focáveis por controle remoto; selecionar um programa mostra os detalhes disponíveis, sem iniciar reprodução ou inventar metadados.
- O canal e sua ação de reprodução permanecem vinculados ao item original da biblioteca.
- Validação desta etapa: transpilação sintática isolada do TSX aprovada; suíte completa e validação visual/D-pad em Android TV ainda pendentes.

## Guia EPG — eixo temporal alinhado por canal — 19/12/2026
- Adicionado eixo de horários local de 00:00 a 24:00, com marcações horárias em escala horizontal fixa.
- As faixas dos canais usam a mesma escala temporal (2 px por minuto), posicionando cada programa de acordo com o início real dentro do dia; programas que atravessam a meia-noite são recortados visualmente aos limites do dia selecionado.
- A programação de cada canal é ordenada pelo horário de início antes da montagem da faixa, evitando cartões fora de sequência.
- A navegação vertical continua pela lista de canais e a horizontal percorre a linha do tempo de cada canal; os cartões mantêm foco OLED e seleção para detalhes, sem iniciar reprodução.
- Validação executada: transpilação isolada do TSX alterado com TypeScript global, sem diagnósticos. Não foi possível executar a suíte completa ou validar sincronização de rolagem entre o eixo e todas as linhas em Android TV neste ambiente.

## Guia EPG — detalhes do programa e atalho para o canal — 19/12/2026
- Selecionar um cartão da grade horizontal abre uma janela OLED Glass com título, canal associado, horários locais e descrição XMLTV quando fornecida.
- A ação “Assistir canal” abre o item de mídia associado, preservando o endereço e a fonte originais por meio do fluxo de reprodução já existente.
- A janela oferece foco nos botões para navegação por controle remoto.
- A interface informa que a presença de um programa no EPG não garante catch-up ou gravação; esses recursos dependem de suporte real do provedor.
- Limitação: a ação reproduz o canal ao vivo; não inicia reprodução retroativa do programa selecionado.

## EPG — rolagem sincronizada e foco persistente — 19/12/2026
- Cabeçalho da linha do tempo e grades horizontais dos canais compartilham a mesma posição de rolagem; mover qualquer faixa atualiza as demais sem animação concorrente.
- O foco do último programa selecionado é guardado por canal/início do programa e pode ser restaurado pela preferência de foco de TV quando a grade for remontada.
- Mantidos os dados XMLTV existentes, o vínculo por `tvg-id` e a abertura do canal associado.
- Validação de compilação completa e teste em Android TV ainda dependem das dependências do projeto e de dispositivo/emulador.

## EPG — retorno rápido ao horário atual — 19/12/2026
- Adicionado atalho focalizável “IR PARA AGORA” na linha do tempo do guia Ao Vivo, disponível quando o dia selecionado é hoje.
- O atalho calcula a posição horizontal pelo horário local do dispositivo (2 px por minuto, conforme a escala atual da grade), retorna a seleção de data para hoje e sincroniza a rolagem do eixo temporal e das linhas de canais.
- A ação respeita os limites da linha do tempo de 24 horas; não altera programação, canais ou endereços de reprodução.
- Validação de execução em Android TV ainda necessária para confirmar comportamento do foco D-pad e animação de rolagem em dispositivos reais.

## EPG — modo compacto para Android TV — 19/12/2026
- Adicionado alternador focalizável entre “GUIA COMPACTO” e “GUIA DETALHADO” na página Ao Vivo.
- O modo compacto reduz a altura dos cartões de canal, logos e cartões de programa, e recolhe a barra de progresso e a linha “A SEGUIR” para permitir visualizar mais canais simultaneamente em telas de TV.
- O modo detalhado mantém todas as informações anteriores, incluindo progresso, AGORA/A SEGUIR, horários e seleção de programas.
- O alternador mantém o mesmo catálogo, programação XMLTV, `tvg-id`, fonte e endereço original; é apenas uma apresentação alternativa e não remove dados.
- A opção é mantida no estado da tela enquanto ela permanece montada; ainda não é persistida após fechar/reabrir o aplicativo.
- Validação desta etapa: transpilação sintática isolada TSX; testes D-pad, densidade visual e rolagem em Android TV real ainda pendentes.

## Otimização de desempenho do EPG — 19/12/2026
- Criado índice em memória por `channelId`, ordenado uma vez quando a biblioteca XMLTV muda.
- A grade diária agora consulta apenas os programas do canal correspondente, em vez de filtrar e ordenar o XMLTV completo para cada canal.
- A consulta AGORA/A SEGUIR também usa o índice por canal.
- Lista de canais ao vivo com `tvg-id` memorizada com `useMemo` para evitar reconstrução em cada atualização do relógio.
- Adicionados testes para agrupamento, ordenação, intervalos inválidos, programas que atravessam a meia-noite e seleção AGORA/A SEGUIR.
- A otimização reduz o custo repetido de O(canais × programas) para a construção única O(programas log programas_por_canal), seguida de consultas por canal.
- A suíte completa e o teste de desempenho em dispositivo Android TV ainda precisam ser executados.

## Atualização de Home, filmes e séries (19/12/2026)
- Home agora prepara em seletores memoizados os trilhos de Favoritos, Continuar assistindo, Filmes e Séries, evitando repetir filtros e ordenações em cada renderização.
- Foram adicionados trilhos horizontais de Filmes e Séries na Home, com acesso a todos os itens das respectivas seções e foco visual para navegação por controle remoto.
- Quando existe arte/logo no item, os trilhos usam imagem com cache em memória/disco e chave de reciclagem; sem arte, mantêm o fallback por inicial.
- Busca do catálogo normaliza o texto pesquisado uma vez por atualização, mantendo os filtros e o catálogo unificado.
- Os itens continuam mantendo seus IDs, URLs originais e fonte; os trilhos são apenas atalhos e não removem itens do catálogo.
- Validação: transpilation/sintaxe TSX e compilação TypeScript isolada dos módulos de catálogo concluídas. Testes completos e APK continuam pendentes por ausência das dependências instaladas e Android SDK/Gradle acessível no ambiente.

## Detalhes de conteúdo e trilho de séries sem duplicatas na Home (19/12/2026)
- O trilho compacto de Séries na Home agora apresenta apenas uma ocorrência por título normalizado (ignorando diferenças de maiúsculas/minúsculas e acentos), evitando cartões repetidos quando várias listas fornecem a mesma série.
- A deduplicação é restrita ao trilho da Home: a biblioteca completa e a página Séries continuam preservando as entradas de cada fonte, seus IDs, URLs e opções de reprodução.
- Cartões de filmes e séries passam a exibir a arte/logo sem sobrepor a inicial do título; o fallback por inicial aparece apenas quando não há imagem.
- A janela de detalhes utiliza a imagem do conteúdo como arte de destaque, com cache de imagem e identificação FILME/SÉRIE em cápsula OLED.
- Adicionado teste unitário para a deduplicação visual da Home e preservação do catálogo original.
- Validação executada nesta etapa: transpilação sintática dos três arquivos alterados; compilação TypeScript isolada de `lib/catalog.ts`; verificação de execução do seletor de séries. Suíte Vitest completa e teste visual/D-pad em Android TV ainda pendentes.


## Retomada inteligente — 19/12/2026
- Adicionado checkpoint individual por ID de conteúdo em AsyncStorage, preservando o histórico separado de cada filme e episódio.
- O player interno consulta o ponto salvo ao abrir conteúdo classificado como filme/série/episódio e oferece continuar ou iniciar do começo quando há progresso válido.
- O salvamento periódico ocorre a cada cinco segundos e também ao desmontar/fechar o player.
- Conteúdos próximos do fim (últimos 3% ou até 60 segundos) são marcados como concluídos e deixam de aparecer em Continuar assistindo; a posição é zerada para evitar retomada no final.
- Os cartões Continuar assistindo exibem uma barra e percentual de progresso quando disponíveis.
- O catálogo continua preservando URLs e IDs originais; o checkpoint é indexado pelo ID de cada episódio, evitando misturar históricos de episódios diferentes.
- Limitação desta etapa: a abertura automática do próximo episódio ainda depende de uma relação de temporada/ordem disponibilizada e mantida na navegação do catálogo; o carregador atual retorna episódios sem garantir essa relação no objeto selecionado. Não foi criada uma sequência artificial.
- Validação: revisão estática das alterações e estrutura do ZIP. Testes TypeScript/Vitest e APK não executados por ausência de `node_modules` e Android SDK neste ambiente.


## Retomada inteligente — checkpoint ao sair do app (20/12/2026)

- A gravação do progresso de filmes e episódios continua ocorrendo durante a reprodução, em intervalos de cinco segundos.
- Adicionado salvamento forçado do checkpoint quando o Android sinaliza `inactive` ou `background`, reduzindo a perda de progresso ao alternar de aplicativo ou enviar o SS PLAYER para segundo plano.
- O checkpoint continua individual por item/episódio, usando o identificador do conteúdo; canais ao vivo e reprodução pelo player externo não entram no histórico de retomada.
- Ao desmontar o player, o último ponto também é persistido e atualizado na biblioteca.
- Limitação: encerramento abrupto pelo sistema, falta de energia ou falha do processo pode impedir o evento de segundo plano; por isso o salvamento periódico permanece ativo.
- Validação: revisão estática do fluxo. TypeScript/Vitest e APK ainda não foram executados neste ambiente.

## Atualização automática ao retornar ao aplicativo (20/12/2026)

- Ao voltar para o primeiro plano, o aplicativo verifica se o intervalo configurado de atualização expirou e solicita a atualização das fontes vencidas.
- A biblioteca mais recente é consultada por referência, evitando usar um snapshot antigo no evento de retorno do Android.
- Foi adicionado bloqueio contra atualizações simultâneas disparadas pelo timer e pelo retorno ao primeiro plano.
- O intervalo continua configurável na área de fontes: manual, 15/30 minutos, 1/3/6/12/24/48 horas.
- Limitação: a atualização de playlists depende do aplicativo estar ativo; o agendador nativo em segundo plano disponível nesta base atende aos feeds EPG/XMLTV configurados. O Android pode restringir tarefas quando o app está encerrado.
- Validação: transpilaçao TypeScript/JSX do arquivo principal sem diagnósticos. Testes completos e APK não executados por ausência das dependências instaladas e do Android SDK.

## Multi-view — seleção manual de canais — 20/12/2026
- O botão Multi-view agora aparece somente quando existem ao menos dois itens classificados como TV ao vivo com URL de reprodução direta.
- A tela não inicia mais automaticamente os quatro primeiros itens do catálogo (o que poderia incluir filmes/séries ou streams não reproduzíveis). O usuário escolhe explicitamente até quatro canais.
- A seleção permite adicionar/remover canais, mostra o contador de vagas e impede exceder quatro transmissões.
- O mosaico reproduz somente os canais selecionados; posições vazias permanecem sem iniciar streams.
- Limitação: itens Xtream que ainda usam localizador interno `unifiedtv-xtream://` não entram no Multi-view, pois precisam de resolução de URL específica antes da reprodução. A reprodução simultânea real depende de compatibilidade dos streams e capacidade do aparelho; não foi validada em hardware nesta sessão.
- Validação executada: transpilation TypeScript/TSX isolada do arquivo de tela sem diagnósticos de sintaxe. TypeScript completo, testes e APK continuam pendentes porque `node_modules` e Android SDK não estão instalados neste ambiente.

## Multi-view — resolução de streams Xtream (20/12/2026)
- O seletor Multi-view passou a incluir canais ao vivo de fontes Xtream, além de M3U/M3U8.
- Cada mosaico resolve o localizador interno `unifiedtv-xtream://` no momento da reprodução, recuperando as credenciais da fonte no SecureStore e montando a URL final por `buildXtreamPlaybackUrl`.
- Credenciais não são copiadas para o catálogo nem exibidas na interface.
- Erros de resolução por canal são apresentados no respectivo mosaico sem impedir a seleção dos demais canais.
- Validação executada: transpilação sintática isolada do arquivo principal sem diagnósticos.
- Limitações: reprodução simultânea real ainda depende da compatibilidade dos streams, dos limites do provedor e da capacidade de decodificação do aparelho; não foi testada em Android TV físico. Tipagem integral, testes automatizados e APK permanecem pendentes até instalação das dependências e configuração do Android SDK.


## Central de Esportes — abertura protegida e retorno ao guia (20/12/2026)

- O botão **ABRIR CANAL** e a escolha/salvamento de transmissão preferida convergem para `openItem`, sem criar um fluxo paralelo de reprodução.
- `openingItemIdRef` serializa a abertura: enquanto uma fonte está sendo resolvida ou o player está sendo preparado, toques repetidos não iniciam outra resolução.
- Tocar novamente no mesmo item já aberto não substitui o player atual.
- O player é um modal sobre a página atual; ao fechá-lo, `selected` volta a `null` e a página de origem (incluindo Central de Esportes/guia) permanece selecionada.
- O bloqueio é liberado em `finally`, inclusive quando há erro ou quando uma série não tem episódios.
- Validação realizada nesta etapa: transpilação TSX isolada e integridade do ZIP. Não houve teste de reprodução real em Android TV; o canal associado depende de correspondência nas listas/EPG do usuário.

## Central de Esportes — serialização do início de reprodução (20/12/2026)
- Reforçado o bloqueio de abertura em `openItem` com `openingItemRef`: enquanto a resolução de um item está em andamento, novos toques não disparam outra resolução ou sessão.
- O bloqueio cobre tanto URLs diretas M3U/M3U8 quanto a resolução Xtream, e é liberado em `finally` após sucesso, falha ou retorno antecipado.
- O fechamento do modal do player altera somente `selected`; a página atual e seus filtros permanecem ativos, permitindo retornar à Central de Esportes/guia sem reinicializar a navegação.
- Validação: transpilação TSX isolada de `app/(tabs)/index.tsx` concluída sem diagnósticos. Não houve teste de playback em dispositivo físico nem compilação do APK nesta etapa.

## Central de Esportes — correspondência mais tolerante e segura de equipes (21/12/2026)
- A identificação direta de canais agora normaliza acentos e pontuação e tolera sufixos comuns de clubes (FC, CF, SC, AC, AFC), além de partículas como "de/da/do".
- A associação exige cobertura forte dos tokens distintivos dos dois times; encontrar apenas um time, o campeonato ou um grupo genérico de esportes não basta.
- Candidatos diretos são ordenados por cobertura dos nomes das equipes, com campeonato e grupo esportivo usados apenas como desempate/contexto.
- O XMLTV aplica a mesma normalização aos títulos e descrições, mas continua exigindo tvg-id correspondente e janela temporal próxima ao início da partida.
- A seleção automática continua conservadora: se houver mais de um candidato, o usuário precisa escolher ou usar a preferência salva para aquela partida.
- Testes adicionados para abreviações/sufixos, acentos e rejeição de associação parcial. A execução da suíte depende da instalação das dependências do projeto.


## Central de Esportes — prioridade de evidências na escolha do canal (21/12/2026)
- A resolução dos canais candidatos agora preserva todas as alternativas válidas, mas diferencia a força da evidência: preferência manual ainda válida, correspondência XMLTV explícita e correspondência por nome na lista.
- Uma preferência manual continua prevalecendo enquanto o canal permanecer entre os candidatos da partida.
- Sem preferência manual, um único canal confirmado pelo XMLTV (programa com os dois times, `tvg-id` correspondente e janela temporal compatível) é selecionado mesmo que existam candidatos mais fracos por nome.
- Se houver mais de um canal confirmado pelo XMLTV, a aplicação não escolhe arbitrariamente: mantém a seleção manual.
- Se a preferência salva deixar de ser candidata, ela é ignorada; um único candidato restante pode ser selecionado normalmente.
- A abertura continua passando por `openItem`, que serializa o início da reprodução e mantém o comportamento de retorno ao guia.
- Foram acrescentados testes unitários para precedência XMLTV, preferência manual, ambiguidade e preferência obsoleta. A execução da suíte depende da instalação das dependências do projeto.

## Central de Esportes — navegação por controle remoto (21/12/2026)
- Os controles de atualizar jogos, abrir configurações esportivas, filtrar campeonatos, escolher canal candidato e abrir a transmissão agora registram foco explícito (`onFocus`/`onBlur`).
- O elemento em foco recebe contorno branco, leve ampliação e destaque visual, facilitando a navegação por D-pad em TVs.
- Foram adicionados rótulos de acessibilidade específicos para filtros, escolha de canal e abertura da partida, incluindo os nomes dos times e do canal.
- A navegação continua usando os `Pressable` nativos/focusable; não foi introduzida dependência adicional nem alteração no fluxo de reprodução.
- Validação: transpilação sintática isolada de `app/(tabs)/index.tsx` sem diagnósticos. Navegação real com controle remoto e testes em TV ainda precisam ser executados em hardware.


## Player futurista — foco e controles para Android TV (21/12/2026)

- O foco inicial do D-pad passa a ser contextual: controle principal no player interno e botão de abertura no VLC externo.
- O menu de faixas prioriza a primeira opção disponível; se não houver faixa de áudio, o botão Fechar recebe foco inicial.
- Avançar/voltar ficam desabilitados para TV ao vivo e para o motor externo, evitando ações de seek sem suporte.
- A função de seek informa claramente que os saltos de 10 segundos são destinados a filmes e episódios compatíveis.
- Validação realizada nesta etapa: transpilação sintática isolada do TSX; não equivale a typecheck completo nem teste em TV física.


## Continuação SS PLAYER — troca de canais pelo player (21/12/2026)

- O player interno agora oferece ações **Canal anterior** e **Próximo canal** para conteúdos classificados como TV ao vivo.
- A sequência usa a ordem atual do catálogo unificado (`lib.items`), mantendo a origem/lista e o endereço de cada item.
- A navegação é circular: ao avançar no último canal, retorna ao primeiro; ao voltar no primeiro, vai ao último.
- Ao trocar, o player substitui a URL sem desmontar o modal, limpa erros/faixas do canal anterior e reinicia a reprodução.
- Filmes e episódios não recebem esses controles; seus checkpoints e a retomada individual permanecem separados.
- A troca de canal não altera favoritos nem remove itens da biblioteca. A ordem segue a ordem existente no catálogo, não uma ordenação alfabética.
- A validação física de D-pad e troca de fluxo depende de execução em Android TV; APK ainda não foi compilado/testado nesta entrega.


## Player — reconexão automática progressiva (21/12/2026)

- Ao receber erro de reprodução no player interno, agenda até três tentativas de recuperação com espera progressiva de 1,5s, 3,5s e 7s.
- Cada tentativa reutiliza a URL original do item, sem alterar a fonte ou reconstruir credenciais/localizadores.
- O estado visual informa a tentativa em andamento; ao voltar para `readyToPlay`, cancela temporizadores pendentes, zera o contador e remove o aviso.
- Se as três tentativas falharem, apresenta erro final e mantém a ação manual `TENTAR NOVAMENTE`.
- Temporizadores e listeners são limpos na desmontagem/troca de item para evitar tentativas atrasadas sobre outro canal.
- Limitação: a recuperação depende dos eventos e da capacidade de reabrir a URL no `expo-video`; não controla o buffer interno do decoder nem garante recuperação se o servidor/provedor estiver indisponível.
- Validação desta etapa: transpilação sintática do TSX e integridade do ZIP; testes em rede instável e hardware Android TV ainda pendentes.

## Player — inicialização visual e aviso de demora (21/12/2026)
- Adicionado indicador OLED de carregamento sobre o vídeo enquanto o player interno ainda não informa `readyToPlay`.
- Após 20 segundos sem confirmação de prontidão, a mensagem muda para avisar que a transmissão está demorando e sugere verificar a conexão ou tentar novamente.
- O aviso é removido quando o player chega a `readyToPlay`; também é reiniciado em troca de conteúdo, carregamento e tentativas de reconexão.
- A camada de carregamento não captura comandos do controle remoto (`pointerEvents="none"`).
- Limite técnico: `readyToPlay` confirma prontidão do player, não prova que os pixels do vídeo já foram exibidos nem detecta quadro preto. A detecção real do primeiro frame/tela preta depende de suporte nativo específico e validação no aparelho.
- Validação desta entrega: transpilação sintática do TSX e integridade do ZIP. Não substitui build Android, testes automatizados completos ou teste físico.

## Player — primeiro quadro e detecção de travamento (21/12/2026)
- A camada de carregamento permanece visível depois de `readyToPlay` e só é removida no callback `onFirstFrameRender` do `VideoView`, distinguindo buffer pronto de primeiro quadro efetivamente renderizado.
- Se o player sinalizar `readyToPlay`, mas o primeiro quadro não aparecer em 25 segundos, o app apresenta demora e agenda recuperação progressiva pela URL original.
- O player solicita eventos `timeUpdate` em intervalo de 1 segundo e acompanha avanço do tempo de mídia. Se estiver em reprodução ativa, já tiver renderizado o primeiro quadro e não avançar por 15 segundos, agenda recuperação progressiva. Pausa intencional não dispara essa recuperação.
- O monitoramento usa `playingChange` para distinguir reprodução ativa de pausa e libera o bloqueio de recuperação quando o tempo volta a avançar.
- Limitação: avanço de tempo não comprova mudança visual dos pixels. Uma imagem preta com relógio de mídia avançando não pode ser detectada por essa estratégia; exige análise de frames nativa. O comportamento dos eventos precisa de teste em hardware Android TV e em streams HLS reais.

## Player — proteção contra falso positivo de travamento (21/12/2026)
- O monitor de travamento agora distingue o estado de buffering/carregamento do estado pronto para reprodução. Isso evita reiniciar um fluxo HLS apenas porque um segmento demorou a chegar.
- O tempo sem avanço tolerado após o primeiro quadro foi ampliado para 25 segundos, e a checagem só ocorre quando a reprodução está ativa, o player não está em buffering e o primeiro quadro já foi renderizado.
- A recuperação agendada é cancelada funcionalmente se o usuário pausar antes da tentativa; o player não deve forçar reprodução após uma pausa intencional.
- A troca de canal e a tentativa manual marcam explicitamente o estado de carregamento e reprodução.
- O evento `onFirstFrameRender` continua sendo a confirmação visual do primeiro quadro no player interno.
- VLC externo: o SS-PLAYER apenas solicita a abertura via Android Intent; não recebe telemetria confiável de primeiro quadro nem consegue comandar recuperação interna do VLC. A validação de reprodução externa depende do próprio VLC/aparelho.
- Validação desta revisão: transpilação sintática TSX e integridade do ZIP. Sem instalação de dependências/SDK nesta sessão, não foi executado build Android nem teste físico de HLS.

## Player — troca de conteúdo sem reprodução duplicada (21/12/2026)
- Ao trocar de item, o SS-PLAYER cancela timers de recuperação, aviso de inicialização e espera pelo primeiro quadro associados à URL anterior.
- O contador de tentativas e o bloqueio de travamento são reiniciados para que o novo canal tenha uma sessão de monitoramento independente.
- Quando o motor interno está selecionado, o player substitui a URL e inicia o novo conteúdo normalmente.
- Quando o VLC externo está selecionado, a navegação não inicia o player interno em paralelo; ele permanece pausado para evitar áudio/reprodução duplicada. O usuário pode abrir o conteúdo selecionado no VLC pelo controle correspondente.
- Ao solicitar abertura no VLC, o player interno é pausado e a recuperação automática é cancelada antes de enviar o Android Intent.
- A alteração não garante que o VLC aceite todos os protocolos, cabeçalhos ou credenciais; isso depende do VLC e da fonte IPTV.
- Validação: transpilação sintática TSX e integridade do ZIP. Build Android, typecheck completo e teste físico ainda pendentes.

## Player — ciclo de vida, segundo plano e limpeza de recursos (21/12/2026)
- Ao enviar o SS-PLAYER para segundo plano, o player interno pausa somente se estava efetivamente em reprodução; ao voltar ao app, retoma apenas essa sessão interna que foi pausada pelo ciclo de vida.
- A seleção de VLC externo não provoca retomada automática do player interno ao retornar do VLC.
- Ao desmontar/fechar o player, a tela remove timers de recuperação, inicialização, primeiro quadro e monitoramento de travamento, além de solicitar pausa do decoder.
- Os tiles do Multiview também pausam ao entrar em segundo plano e retomam apenas quando o respectivo stream já havia iniciado; ao desmontar o tile, removem o listener de AppState e pausam o player.
- O callback de progresso foi movido para uma referência atualizada, evitando recriar o timer de checkpoint a cada renderização do componente pai.
- Limitação: a retomada depende do stream ainda estar válido e do decoder aceitar `play()` após voltar ao primeiro plano. Não foi possível medir memória nativa nem validar comportamento em TV física nesta sessão.
- Validação desta etapa: transpilação sintática isolada do TSX sem diagnósticos; build Android, typecheck completo, testes automatizados e teste de longa duração ainda pendentes.

## Multiview — ciclo de vida e uso de recursos (21/12/2026)
- Corrigida uma condição de corrida em que um canal do Multiview podia terminar o carregamento assíncrono e iniciar a reprodução depois de o aplicativo já ter ido para segundo plano.
- Cada tile agora verifica o estado atual do aplicativo após resolver a URL e concluir `replaceAsync`; só inicia o decoder/reprodução quando o app está ativo.
- Se o carregamento terminar em segundo plano, o tile fica pausado e marca a retomada para quando o app voltar ao primeiro plano.
- Na desmontagem do tile, a inscrição do `AppState` é removida, a retomada pendente é cancelada e o player é pausado com proteção contra teardown nativo.
- Mantido o limite existente de até quatro canais simultâneos; não foi introduzido limite menor nem removido recurso.
- Limitação: a liberação final do decoder é administrada pelo `useVideoPlayer`/Expo Video; não há garantia de memória exata sem medição em dispositivo Android TV. Quatro streams simultâneos continuam dependendo da capacidade do aparelho e da rede.
- Validação desta alteração: transpilação TSX e integridade do ZIP; sem build APK ou teste físico nesta sessão.

## Multiview — inicialização escalonada (21/12/2026)
- Os tiles do Multiview iniciam em sequência, com intervalo de 650 ms por posição, reduzindo picos simultâneos de abertura de manifestos e decoders.
- O temporizador de início é cancelado ao sair do primeiro plano ou desmontar o tile.
- Tiles ainda não iniciados permanecem pendentes durante segundo plano e são iniciados ao retornar ao aplicativo.
- Cada tile mantém seu próprio player e ciclo de vida; a alteração não implementa limitação adaptativa de bitrate nem garante quatro fluxos em hardware limitado.
- Validado por transpilação TSX e integridade do ZIP; build Android e teste físico ainda pendentes.


## Multiview — recuperação individual de canais (21/12/2026)

- Cada tile do Multiview agora observa seu próprio evento `statusChange`; falha de um player inicia recuperação apenas naquele tile.
- Tentativas progressivas por canal: 2 s, 5 s e 10 s, limitadas a três tentativas por ciclo de falha. Um estado `readyToPlay` limpa o contador daquele canal.
- A recuperação pendente é cancelada/adiada quando o app vai para segundo plano e retomada ao voltar, sem iniciar trabalho de rede em background.
- Temporizadores e listener de status são removidos ao desmontar o tile; a instância do player é pausada.
- O vídeo permanece montado durante a exibição do aviso de erro, permitindo que o mesmo player apresente a imagem após uma reconexão.
- Limitação: a recuperação depende dos eventos de erro/estado emitidos pelo `expo-video`; não detecta congelamento visual com relógio avançando nem garante recuperação para todo servidor HLS. Testes em Android TV e fluxos reais ainda são necessários.

## Central de Esportes — abertura direta e envio ao Multiview (21/12/2026)

- Os cartões de partidas com canal identificado agora oferecem duas ações distintas: `ABRIR CANAL`, que mantém a abertura no player principal, e `ADICIONAR AO MULTIVIEW`, que abre a tela múltipla já com o canal correspondente pré-selecionado.
- A seleção inicial é validada contra a lista de canais ao vivo disponível; se o canal não estiver presente, o Multiview inicia vazio em vez de inserir um item inválido.
- A agenda esportiva permanece montada por baixo do modal do Multiview. Ao fechar a tela múltipla, o usuário retorna à mesma página e ao estado de rolagem/filtro que estavam ativos.
- O Multiview continua aceitando até quatro canais; o canal da partida ocupa a primeira posição e o usuário pode acrescentar outros canais.
- A abertura do player principal continua protegida pelo bloqueio `openingItemRef`, evitando duas resoluções simultâneas por toques repetidos.
- Limitação: a associação do canal depende dos dados da API esportiva, dos nomes das listas e/ou do XMLTV configurado. Não há garantia de canal quando não existe correspondência confiável; o app não fornece streams. Não foi alterada a origem de dados da agenda.
- Validação desta etapa: transpilação sintática TSX e integridade do ZIP. Build Android e teste de navegação com controle remoto em TV física ainda pendentes.

## Central de Esportes — associação EPG/XMLTV mais tolerante — 21/12/2026
- A associação entre `tvg-id` da lista e `channel` do XMLTV agora ignora diferenças de maiúsculas/minúsculas e espaços nas extremidades, preservando os IDs originais armazenados.
- A normalização usa compatibilidade Unicode (NFKC), sem remover pontuação ou alterar identificadores internos; isso evita associações excessivamente permissivas.
- IDs vazios continuam sem correspondência e não geram canal candidato.
- Adicionados testes para diferença de caixa/espaços e ID vazio.
- A seleção continua conservadora: se mais de um canal válido corresponder à partida, o app solicita escolha em vez de abrir um canal arbitrário.
- Validação desta rodada: transpilação isolada dos módulos alterados e inspeção do diff; a suíte Vitest completa e a compilação Android dependem das dependências/SDK do projeto.
