# Entrada de produtos CD / Recebimento

Fluxo de operações logística, relacionadas a etapa de recebimento no CD (Centro de Distribuição) e seus vínculos com os sistemas que são da competência da squad de tecnologia logística.

❗ Nomenclatura de interfaces GC:
* INT_E - GC para WMS
* INT_S - WMS para GC
* DET - Detalhe
* CAB - Cabeçalho

As etapas são:

1. (GCAN) Com a chegada do caminhão contendo os produtos do fornecedor 
2. (GCAN) Vínculo das NFTs com a placa cadastrada 
3. (GC) Input na interface `CTR_NOTA_FISCAL_RECEB`
4. (GC) Input `INT_E_CAB_NOTA_FISCAL` e 'INT_E_DET_NOTA_FISCAL'


## (GCAN) Com a chegada do caminhão contendo os produtos do fornecedor 
Com a chegada dos produtos no CD, o time de recebimento cria na tela `LG360F` a placa do caminhão (imagem abaixo). 
![image](https://user-images.githubusercontent.com/104908994/234868175-b3b6cc1e-cba9-46f1-9f66-9f4252da3bfd.png)
![image](https://user-images.githubusercontent.com/104908994/234868246-842edaac-d605-4ec3-945d-5ca0ae1bb70b.png)

## (GCAN) Vínculo das NFTs com a placa cadastrada 
Uma vez criada a placa, são vinculadas as NFT (Notas Fiscais de Terceiros) a essa placa pela tela `RC101F` (imagem abaixo).
![image](https://user-images.githubusercontent.com/104908994/234870850-376e74b2-ad8e-4e98-a4f1-5e7cc4532ab6.png)

## (GC) Input na interface `CTR_NOTA_FISCAL_RECEB`
Após o preenchimento e liberação da tela de vínculo, é inputado o registro na interface `CTR_NOTA_FISCAL_RECEB` (imagem abaixo). Lá é possível averiguar a placa e suas NFTs vinculadas. A query normalmente 
![image](https://user-images.githubusercontent.com/104908994/234877472-752b3e86-229d-4f30-bdaf-66eb22a2beee.png)

Exemplo de query pela NF e data de entrada:
```
SELECT
      ctr.ID_RECEBIDO,
      ctr.ID_PROCESSADO,
      ctr.*, ROWID
      FROM CTR_NOTA_FISCAL_RECEB ctr
      WHERE NU_NOTA IN &NOTA
      AND DT_ADDROW >= '01/03/2023'
```

## (GC) Input `INT_E_CAB_NOTA_FISCAL` e `INT_E_DET_NOTA_FISCAL`
Na sequência, as informações devem ser disponibilizadas para serem integradas no WMS, as de cabeçalho (CAB/pedido) e de detalhes (DET/itens)
`INT_E_CAB_NOTA_FISCAL` e `INT_E_DET_NOTA_FISCAL`. Essas informações são disponibilizadas nessas interfaces através do NiFi.
❗ (ID_PROCESSADO como funciona? Quais opções tem? CD_PRODUTO é o SKU?).
![image](https://user-images.githubusercontent.com/104908994/234949313-de9a05d8-8186-4f59-9bec-c0409c583de6.png)
![image](https://user-images.githubusercontent.com/104908994/234949606-73f2b2ac-cde8-4ccd-91a4-4698c84ac6a9.png)


❗ ❗ ❗ Acertar imagens de banco, diminuir altura
