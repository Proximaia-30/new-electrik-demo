# New Electrik — demo de prospecção (Próxima IA)

- URL publicada: https://proximaia-30.github.io/new-electrik-demo/
- Teste de cartão OG no WhatsApp: https://proximaia-30.github.io/new-electrik-demo/?v=8 (aprovado em 03/dez, cartão renderiza imagem+título+descrição)
- Loja: New Electrik (@newelectrikmarica), Maricá - RJ. Scooters e bikes elétricas.
- Identidade: preto + verde-lima #cfe53a, N bolt do Instagram, nome "New Electrik" no H1.
- Crédito obrigatório: "Demo criada pela Próxima IA."

## Proposta
Hero animado, cena de rolagem da G15, seção "Veja de perto", fachada, clientes, CTA WhatsApp, catálogo 360 (v6, em produção) dos modelos X13, V20 Mini e V40 Pro com ângulos fiéis gerados no Flow a partir de fotos oficiais + referências Pinterest. Ângulos reconstruídos são identificados como ilustrativos. REGRA PERMANENTE (Douglas, 03/dez): preço NÃO entra em site nenhum. Todos os cards usam "Consultar disponibilidade". (Removidos na v6.2: R$ 6.500 da V20 Mini e "a partir de R$ 199" de pneus.)

## Fontes dos ativos
- Fotos oficiais: Instagram @newelectrikmarica (cards de fundo branco: X13 = post DgZxQJLlURl; V20 Mini = DfXEP4HBH6Q; V40 Pro = DfXD5ZdM9TV; G15 = post da G15; fachada = frame de reel; cliente = reel DXMudo_kdjl @cantorjeef, autorização pendente).
- Referências Pinterest (validação de ângulos): buscas "Inow V20 Mini ebike", "Inow V40 Pro ebike", "citycoco X13 scooter azul" em 03/dez/2026. Arquivos locais: /tmp/pin/{v20,v40,x13}/. Links dos pins a registrar.
- Geração: Google Flow (Nano Banana 2.1), projeto "dez. 03 - 17:38" / sessão "Electric Bike and Scooter Catalog", conta proximaia2030@gmail.com. 12 frames (4 por modelo), 1376x768 WebP.

## Referências de design (21st.dev)
Pesquisa em 03/dez/2026 (conta Próxima IA no 21st.dev, criada em 02/dez). Referências de card de produto e galeria para o catálogo:
- https://21st.dev/@ruixen.ui/components/product-image-card (Product Image Card)
- https://21st.dev/@beratberkayg/components/product-card-1 (Product Card)
- https://21st.dev/@shadcnblockscom/components/gallery4 (Gallery com cards de imagem)
Licenças: componentes da comunidade 21st.dev, uso livre conforme Termos do marketplace (https://21st.dev/terms); o catálogo final foi implementado em HTML/CSS próprio inspirado nesses padrões (nenhum código copiado).
- Repositório de princípios: https://github.com/kylezantos/design-principles (consulta de tipografia, espaçamento e hierarquia).

## Desenvolver, testar, publicar
- Fonte: index.html (HTML único, estático). Sem build.
- Testes: Lighthouse mobile (último: 96/96/96, LCP 2.7s, CLS 0.005), verificação 390px e 1440px com screenshots, teste de cartão OG no WhatsApp antes da abordagem.
- Publicar: push na branch main -> GitHub Pages (repo Proximaia-30/new-electrik-demo).

## Checklist de entrega (fluxo v2)
- Mídia WebP + lazy abaixo da dobra: aprovado
- CLS com dimensões reservadas: aprovado (0.005)
- SEO título/descrição/noindex: aprovado (noindex por ser demo)
- Open Graph + teste no WhatsApp: aprovado (03/dez, og.jpg 1200x630 52.8 KB)
- Schema LocalBusiness: aprovado (validator.schema.org, 03/dez: 0 erros, 0 avisos)
- Pixels desativados: aprovado (nenhum)
- Responsividade 390/820/1440: aprovado (v5.3)
- Acabamento (sem placeholders/links de teste): aprovado
PageSpeed/Lighthouse mobile (04/dez 09:26, Lighthouse local, v6.3): Desempenho 95, Acessibilidade 100, Boas práticas 96, SEO 63 (única perda: noindex intencional da demo; sem o noindex seria 100).
- Catálogo multi-ângulo X13/V20/V40 (4 ângulos cada, arrastar para girar): aprovado (v6, 03/dez)
- Autorização reel @cantorjeef: pendente (Douglas)
- Search Console: aprovado (propriedade https://proximaia-30.github.io/new-electrik-demo/ verificada por metatag em 03/dez)
- Ahrefs Webmaster Tools: aprovado (projeto verificado via GSC, auditoria concluída 03/dez: Health 100%, 11 URLs, 0 erros; 2 avisos esperados de demo: noindex/nofollow; meta description curta corrigida na v6.1; rotina semanal quinta 18h)
- Bing Webmaster Tools: aprovado (site importado do GSC em 03/dez)
- v6.3 (03/dez): seção "Veja de perto" (fotos de detalhe da G15: farol, painel, banco) removida a pedido do Douglas - imagens ruins e desconectadas do produto. Substituída por "Como funciona" (3 passos da consulta via WhatsApp), mantendo o corpo da página.
