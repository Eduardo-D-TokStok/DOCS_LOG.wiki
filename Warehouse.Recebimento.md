# Entrada de produtos CD / Recebimento

Fluxo de operações logística, relacionadas a etapa de recebimento no CD (Centro de Distribuição) e seus vínculos com os sistemas que são da competência da squad de tecnologia logística.

As etapas são:

1. (GCAN) Com a chegada do caminhão contendo os produtos do fornecedor


## (GCAN) Com a chegada do caminhão contendo os produtos do fornecedor
Com a chegada dos produtos no CD, o time de recebimento cria na tela XXXXXX a placa do caminhão (imagem abaixo). Uma vez criada a placa é vinculada as NFS (Notas Fiscais de Saída) a essa placa pela mesma tela do GCAN.



* Cria placa caminhão no - GCAN
* Vincular todas NFE recebidas na placa - GCAN
* Autorização de desembarque (`CTR_NOTA_FISCAL_RECEB` -- ID_GUIA = numero de ID da placa)
* INT_E_CAB_NOTA_FISCAL - Integração WMS

❗ Nomenclatura de interfaces GC:
* INT_E - GC para WMS
* INT_S - WMS para GC
* DET - Detalhe
* CAB - Cabeçalho