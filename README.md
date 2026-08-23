# Agente de Postagem Automática no Instagram (TerraDeck)

## Objetivo
Automatizar a publicação diária de conteúdo no Instagram da TerraDeck (@terradeckoficial), empresa de decks de madeira e pisos, eliminando a necessidade de postagem manual e garantindo consistência de presença digital voltada à geração de leads.

## Contexto
A TerraDeck precisava manter uma cadência de postagens sem depender de intervenção manual diária, usando o material de fotos/vídeos que já estava sendo produzido e armazenado no Google Drive.

## Funcionalidades
- Varredura automática de uma pasta do Google Drive em busca de imagens/vídeos ainda não publicados
- Identificação de conteúdo já postado vs. pendente, evitando repetição
- Geração de legendas voltadas para captação de clientes (foco em geração de leads, não apenas estética)
- Fallback: quando não há conteúdo novo disponível em um dia, o agente gera automaticamente uma imagem de chamada (CTA) para manter a cadência de postagem

## Stack
- n8n (orquestração do fluxo)
- Google Drive (fonte de conteúdo)
- API do Instagram/Meta para publicação

## Status
Em desenvolvimento, integrado ao ecossistema de automação da conta @terradeckoficial.

## Projeto relacionado
Parte do pacote de serviços prestado à TerraDeck (ver também: site institucional, gestão de tráfego pago e social media da marca).

---
*Nomes de clientes anonimizados para publicação neste portfólio.*
