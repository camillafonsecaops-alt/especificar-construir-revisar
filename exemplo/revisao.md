# Revisão, requisito por requisito

Comparação do que foi construído com a [especificação](especificacao.md). Evidência: o [código](https://github.com/camillafonsecaops-alt/case-diagnostico-comercial/blob/main/hubspot/motivo-da-perda.cjs) e os [testes](https://github.com/camillafonsecaops-alt/case-diagnostico-comercial/blob/main/testes/decisao.test.js).

| Requisito | Veredito | Evidência |
|---|---|---|
| RN01 lista fechada | Atende | Constante `MOTIVOS` e teste "motivo fora da lista" |
| RN02 trecho existe | Atende | Função `conferir` e teste "trecho inventado" |
| RN03 sem motivo vai para revisão | Atende | Caso `sem_motivo_claro` em `conferir` e exemplo R6 |
| RN04 sugestão separada | Atende em parte | Está no desenho das propriedades. Não há portal configurado para mostrar |
| CA01 | Atende | Teste "trecho inventado, motivo fora da lista e JSON quebrado vão para revisão" |
| CA02 | Atende | Mesmo teste |
| CA03 | Atende | Teste com resposta 429: o erro é devolvido |
| CA04 | Atende | Teste com resposta 401: vai para revisão |
| CA05 | Atende | Teste em que qualquer chamada ao modelo faz falhar |
| CA06 | **Atende em parte** | O corte de 12 segundos está no código, sem teste |
| CA07 | **Não atende** | A conferência semanal está escrita como processo. Ninguém executou |

**Resultado:** 8 atendem, 2 em parte, 1 não atende.

## O que a revisão mudaria

1. Criar o teste de lentidão antes de ligar.
2. Não chamar de "pronto para produção". Está pronto para um piloto acompanhado.
3. A CA07 não é código. Precisa de nome e dia na agenda de alguém.

## O que aprendi com esta revisão

Sem a lista de requisitos, eu olharia os testes passando e diria que terminou. Os dois pontos que faltam não aparecem em nenhum teste, justamente porque ninguém os escreveu.
