![image](https://github.com/Eduardo-D-TokStok/DOCS_LOG/assets/104908994/b260fde0-66ea-4b22-8f54-be2604deb715)

Material acerca de realocação de produtos dentro do CD e suas interações sistêmicas.

A realocação dentro do CD podem ser realizadas por 2 motivos, sendo:

* Abastecimento de picking (veja mais sobre picking em XXXX)
* Mudança de endereço / abastecimento picking forma automática (por alguma necessidade eventual no CD)

Ao atingir a quantidade mínima parametrizada para o produto na área de picking (quantidade igual o menor), o WMS gera uma onda com a tarefa para abastecimento/realocação dos itens em níveis superiores para aquela área. A quantidade a ser abastecida (quantidade máx suportada no endereço, quantidade máx com reserva...) é parametrizável no WMS. A movimentação de abastecimento desse endereço de coleta é demonstrada pela quantidade "Trânsito", podendo ser observada pela tela "Consulta estoque por endereço".

![image](https://github.com/Eduardo-D-TokStok/DOCS_LOG/assets/104908994/009157bb-b8a6-423b-8e16-e643ab5f4902)

**Obs:** WMS gera a onda com a tarefa para abastecimento automático, porém também existe um job que valida as quantidades nos endereços de picking para gerar o abastecimento.
Dúvida: o WMS gera a onde automática ou faz pela tela "Geração da Realocação de Estoque" ou os 2?