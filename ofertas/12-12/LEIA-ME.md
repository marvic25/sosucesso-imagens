# 12.12 Sosucesso

Campanha do último grande giro do ano — ofertas para farmácias, drogarias, hospitais e clínicas (venda exclusiva PJ).

- **Janela no site:** 08/12/2026 a 12/12/2026 (o dia 12 entra inteiro).
- **Arte principal:** `arte-01.jpg` (1000 × 1094), a mesma usada na flag do topo do site e no WhatsApp.
- **A peça não imprime data.** Ela promete "por tempo limitado" e a data real vive no código do site (`src/components/FlagCampanha.tsx`), onde se corrige em um segundo. Se um dia a peça passar a ter data impressa, corrigir a imagem antes de subir — texto vencido dentro da arte é promessa quebrada.
- **Ofertas de produto:** cada item vai para a coleção `ofertas` com preço real; esta pasta guarda só a arte de campanha.
