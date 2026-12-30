# Especificação: motivo da perda sugerido por IA

Escrita para este exemplo a partir do recurso publicado em [case-diagnostico-comercial](https://github.com/camillafonsecaops-alt/case-diagnostico-comercial). Cenário fictício.

## Problema
Reuniões que não viram venda ficam sem motivo registrado. A liderança não sabe o que atacar, e pedir que o vendedor escolha em uma lista traz "preço" em quase tudo.

## Resultado esperado
Negócio perdido passa a ter motivo com prova. Medida: 90% das perdas com motivo e trecho em até um dia útil.

## Regras de negócio
- **RN01:** o motivo vem de uma lista fechada de seis opções.
- **RN02:** só é gravado o motivo cujo trecho exista na anotação.
- **RN03:** cliente que não disse o motivo vai para revisão, nunca para "preço".
- **RN04:** a sugestão fica separada do motivo oficial.

## Critérios de aceite
- **CA01:** Dado um trecho que não está na anotação, quando a IA responde, então o caso vai para revisão.
- **CA02:** Dado um motivo fora da lista ou resposta fora do formato, quando a IA responde, então o caso vai para revisão.
- **CA03:** Dado limite de requisições no provedor, quando a ação roda, então o erro volta para o workflow tentar de novo.
- **CA04:** Dada uma chave inválida, quando a ação roda, então o caso vai para revisão sem repetir a chamada.
- **CA05:** Dada uma anotação vazia, quando a ação roda, então o modelo não é chamado.
- **CA06:** Dado um provedor lento, quando passam 12 segundos, então a chamada é cortada e o caso vai para revisão.
- **CA07:** Dada uma semana de uso, quando ela termina, então uma pessoa conferiu 20 casos gravados.

## Fora de escopo
- Ler gravação de áudio.
- Preencher o motivo oficial sem pessoa.
- Avaliar vendedor.

## Dados e segurança
Só a anotação sai do CRM, sem nome de contato nem empresa. Chave no cofre da plataforma.
