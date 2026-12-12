# Radar de editais em saúde e dados

Página pública da Patients2Python com editais, chamadas, consultorias e bancos de consultores abertos em saúde pública e dados em saúde.

A página (`index.html`) lê os editais de uma planilha Google publicada na web, mostra só os que ainda estão abertos, do prazo mais próximo para o mais distante, e usa a lista gravada na própria página como reserva se a planilha não responder.

Colunas da planilha (aba `editais`): titulo, quem_oferece, tipo, resumo, quem_pode, prazo (AAAA-MM-DD), link, data_entrada (AAAA-MM-DD).

## Página de vagas

`vagas.html` (https://patients2python.github.io/editais/vagas.html) lê a aba `vagas` da mesma planilha pública, com as colunas:

`cargo | organizacao | modalidade | local | vinculo | resumo | requisitos | prazo | link | data_entrada`

`modalidade` é um destes valores: Remoto, Híbrido, Presencial ou A confirmar. Datas em AAAA-MM-DD.

## Página de artigos

`artigos.html` (https://patients2python.github.io/editais/artigos.html) lê a aba `artigos` de uma planilha pública própria, "Radar de artigos - público" (id `1CR6p_tOpFpWIQZ8S7N2T4ppSa0uvUIFoZVtmFz3NLxs`, aberta a quem tem o link), com as colunas:

`data_entrada | titulo_pt | titulo_original | revista | ano | tipo_estudo | achado | tema | pmid | doi | link`

Cada edição semanal repete a mesma `data_entrada` (AAAA-MM-DD). A página mostra a edição mais recente e lista as 7 anteriores. Se a planilha não responder, usa a edição gravada na própria página.

## O que as páginas escondem

As páginas de editais e de vagas escondem o que tem prazo vencido e, quando não há prazo, o que entrou há mais de 30 dias (pela `data_entrada`). Nada é apagado da planilha.
