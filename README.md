# Progetto 3 — Variant calling (identificazione di mutazioni)

Identificazione di varianti genetiche a partire dall'allineamento paired-end
del [Progetto 2](https://github.com/erikascimmi/progetto2-mapping-paired-end),
sul cromosoma 4 di *Drosophila melanogaster*, con bcftools.

## Cosa contiene
- `varianti.vcf.gz` — tutte le varianti chiamate (prima del filtro)
- `varianti_filtrate.vcf.gz` — varianti dopo il filtro di qualità (QUAL≥20)
- `varianti_igv.png` — visualizzazione delle varianti in IGV
- `osservazioni_variant_calling.txt` — interpretazione dei risultati
- `comandi.txt` — comandi bcftools usati, per rendere il progetto riproducibile

## Risultati principali
Sono state chiamate 92 varianti candidate, di cui 9 hanno superato il filtro
di qualità (QUAL≥20). Le varianti risultano raggruppate in due cluster sul
cromosoma 4: uno di 2 varianti (posizioni 354.967-354.968) e uno di 7 varianti
(posizioni 1.239.954-1.240.283), quest'ultimo interamente all'interno del gene
*Cadps*. La visualizzazione in IGV mostra che, per ciascuna variante del
cluster principale, la base alternativa è presente in modo consistente nella
maggior parte delle read a supporto, un elemento a favore dell'affidabilità
delle chiamate.

![Varianti in IGV](varianti_igv.png)
