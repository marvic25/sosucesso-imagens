# 12.12 Sosucesso

Campanha do último grande giro do ano — ofertas para farmácias, drogarias, hospitais e clínicas (venda exclusiva PJ).

## Janela

- **08/12/2026 a 12/12/2026** (o dia 12 entra inteiro; sai à meia-noite de 13/12).
- A janela vive em `src/components/FlagCampanha.tsx` (`inicio`/`fim` em MM-DD), não no registro.
- Nos registros da coleção `ofertas` a saída está em `encerrar_em` = `2026-12-13 02:59:00.000Z` (meia-noite de 13/12 em Recife).

## Duas pistas — não misturar

A vitrine `/ofertas` é **pública**. RDC 96/2008 art. 27 não permite propaganda de medicamento sob prescrição para o público, e preço na peça é o que caracteriza a propaganda.

**Pista pública** — coleção `ofertas`, aparece para qualquer visitante:

| arte | produto | status |
|---|---|---|
| arte-04 | MultiGrip c/20 | isento — MS 1.1819.0230 |
| arte-05 | Compressa de gaze c/10 | não é medicamento |
| arte-07 | Dipirona Sódica 500 mg c/240 EMS | isento — MS 1.0235.0523 |
| arte-08 | Dermex Loção 200 mL | cosmético |
| arte-09 | Dorflex c/300 | isento — MS 1.8620.0008 |
| arte-10 | Hipoglós Pomada 40 g | cosmético |
| arte-11 | Dipirona Sódica 500 mg c/500 Prati | isento — MS 1.2568.0041 |

**Pista restrita** — coleção `pecas_cliente`, leitura só com sessão de farmácia com CNPJ:

| arte | produto | status |
|---|---|---|
| arte-02 | DIAD levonorgestrel 1,5 mg | venda sob prescrição médica |
| arte-03 | Hora H Uno levonorgestrel 1,5 mg | venda sob prescrição médica |
| arte-06 | Dapagliflozina 10 mg EMS | venda sob prescrição — MS 1.0235.1455 |

## arte-01 é a capa — e ela NÃO vai para o site público

A capa lista preço de levonorgestrel, dapagliflozina e Glifage numa só imagem. Serve como lista de preços para farmacêutico (área PJ, disparo no WhatsApp do consultor), **nunca** como banner de página aberta. A flag do site é tipografia, não esta arte.

**Correção feita em 08/12**: o rodapé da capa dizia `(81) 99900-1234`, que não é o número da empresa. Regravado para `(81) 98627-7744` sobre o mesmo fundo. Se a capa for refeita na origem, conferir o telefone antes de subir.

## Arquivos

`arte-01.jpg` … `arte-11.jpg`, todos 1000×1094 JPEG q86 (~320 KB). Originais 1199×1312 entregues pelo dono.
