# Requisitos do Unified TV

## Objetivo

Criar um reprodutor independente para Android TV, Google TV, Fire TV e dispositivos móveis que organize fontes externas licenciadas pelo próprio usuário. O aplicativo não fornece listas, canais nem transmissões.

## Experiência principal

- Interface em tema escuro OLED, translúcida e moderna, com navegação por controle remoto e por toque.
- Importar e manter várias listas M3U/M3U8 e apresentar seus canais em um catálogo unificado, sem exigir seleção de uma lista na navegação diária.
- Atribuir fonte/categoria a cada conteúdo, deduplicar itens semelhantes sem apagar variações e possibilitar filtro, busca, favoritos e categorias.
- Reproduzir mídia própria/importada por player compatível com formatos suportados pelo dispositivo.
- Armazenar fontes e preferências localmente; nenhuma credencial deve ser compartilhada com serviço externo sem consentimento.

## Recursos solicitados para o produto completo

- Importação de M3U/M3U8, Xtream Codes, Stalker/MAG, arquivos locais, hubs/add-ons e bibliotecas Jellyfin, Emby, Plex e NAS.
- EPG/XMLTV, atualização periódica configurável de fontes e recuperação de programas/catch-up quando o provedor suportar.
- Bibliotecas VOD de filmes/séries com metadados e organização inteligente por gênero/idioma.
- Multiview, pausa ao vivo, DVR local/USB/SMB ou servidor headless, conforme permissões e capacidade do aparelho.
- Esportes ao vivo, placares, programação de ligas e preferências de spoilers.
- Perfis, modo infantil, PIN, limites e horários parentais.
- Sincronização entre aparelhos, backups/restauração e criptografia ponta a ponta de dados e credenciais.
- Integrações opcionais com Trakt/SIMKL, Jellyfin, Emby, Plex e serviços de metadados.
- Interface adaptada para TV, celular e tablet, com busca rápida e foco/teclas direcionais.

## Limites e critérios honestos de entrega

A primeira entrega é um MVP e não pode anunciar como concluídos recursos que dependem de protocolos proprietários, APIs de terceiros, backend, consentimento de credenciais, DVR/catch-up do provedor ou validação em dispositivos reais. Implementar por fases; cada integração deve ser explicitamente testada antes de ser marcada como concluída. Fontes e conteúdo devem ser fornecidos pelo usuário.
