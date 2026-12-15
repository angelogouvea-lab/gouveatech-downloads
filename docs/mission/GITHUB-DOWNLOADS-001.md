# GITHUB-DOWNLOADS-001 — Catálogo oficial de aplicativos

Data: 15/12/2026

## Escopo

Profissionalizar o README de angelogouvea-lab/gouveatech-downloads com produtos reais, versões públicas, modalidades, requisitos, links diretos e páginas oficiais. Nenhuma release ou asset existente foi removido ou substituído. Nenhum instalador foi copiado para o repositório e nenhum SaaS foi implantado.

## Inventário

- **GouveaTech QR Studio Free:** Windows 1.0.2 e Android 1.0.1. A release pública v1.0.0 deste repositório contém os dois instaladores. O README inclui requisitos, instruções, SHA-256, notas da versão e páginas de produto/privacidade.
- **LIBERTA:** Android 1.0.0, release pública no repositório gouveatech/liberta. Aplicativo gratuito sob licença PolyForm Noncommercial 1.0.0. O catálogo aponta ao APK, checksum, notas, instrução de instalação, limitações, privacidade e licença.
- **GouveaTech QR Studio Pro:** aplicativo comercial Windows e Android, versão 2.0.0. Incluída a página oficial de aquisição e os termos. Nenhum instalador comercial foi copiado.
- **KAFLOW:** SaaS de gestão para laboratórios de prótese, comercializado por assinatura. Incluídos site oficial e página de planos; sem código ou instalador.
- **GT Agency:** SaaS de gestão para agências. Incluído o site oficial; sem código ou instalador.
- **Excluídos:** pilotos privados, builds de homologação e produtos sem release pública aprovada, incluindo APKs locais de teste do QR Studio.

O relatório QR-009 local registrava que a publicação Android 1.0.1 ainda não havia ocorrido naquele estágio. A verificação atual confirmou a release pública v1.0.0 deste repositório e o asset Android 1.0.1 nela listado. Nenhum APK local de homologação foi usado.

## Arquivos

- README.md — catálogo institucional em Markdown, sem tabelas largas, com links e hashes.
- docs/mission/GITHUB-DOWNLOADS-001.md — este registro.

Nenhum binário, código-fonte privado ou arquivo fora do escopo foi incluído.

## Validações

- 18 URLs de páginas consultadas sem autenticação: todas responderam HTTP 200, incluindo releases/notas, páginas de produto, privacidade, termos, SaaS e documentação do LIBERTA.
- 4 arquivos públicos consultados com requisição Range de 1 byte: os dois instaladores do QR Studio, APK e checksum do LIBERTA responderam HTTP 206.
- Os três instaladores/APKs foram baixados integralmente sem autenticação para uma pasta temporária e removidos após a verificação. Tamanhos e SHA-256 coincidiram com as releases:
  - QR Studio Windows: 94.527.136 bytes; FC999845CD4A265790A8E88EB7CB7EA315AFFDABE85B9C1F9B6C25633C535A8A.
  - QR Studio Android: 8.224.806 bytes; B28969F3E9557727CBBFAE83DF51C14E87B1B6B668CE293653CA2CFA81D55E71.
  - LIBERTA Android: 1.764.441 bytes; 6AC2750FBEE22804EF4FA39B8C25AFA4D132AE91B9D88BACC6B54860F1E48A6F.
- git diff --check: aprovado.
- GouveaTech Code Audit 1.1.0: scan --changed e scans individuais do README e deste relatório; 0 achados (0 critical, high, medium, low ou info).
- O arquivo README.md foi consultado na branch pública main; o blob recebido corresponde ao conteúdo publicado pelo commit cb0811da68e971d5cda98f26bc8b93188193592b.
- O endpoint oficial de renderização Markdown do GitHub, em modo GFM, gerou HTML. As verificações de título, QR Studio, LIBERTA, link Windows e termos do Pro passaram.
- Não foi possível inspecionar visualmente o Overview nem o README em viewport desktop/celular: esta sessão não oferece automação visual de navegador. A página HTML do repositório não pôde ser lida por essa interface. A validação GFM confirma a conversão Markdown, não substitui a inspeção visual.
- O repositório permanece público em angelogouvea-lab/gouveatech-downloads; não foi transferido. O README pessoal não foi alterado.
- A descrição e os tópicos do repositório ficaram inalterados: a integração GitHub disponível não oferece uma operação de metadata de repositório e o gh CLI não está instalado.

## Publicação

- README: commit cb0811da68e971d5cda98f26bc8b93188193592b, autor e committer Angelo Gouvea, publicado por push normal em main.
- A release v1.0.0 foi preservada. Não houve deploy de SaaS nem force push.
