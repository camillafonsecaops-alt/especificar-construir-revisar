# Especificar, construir, revisar: como uso IA sem perder o controle

> Método de trabalho para construir automações com apoio de IA. O exemplo usa cenário e dados fictícios.

## Em um minuto

IA constrói rápido o que você pediu, inclusive o que você pediu errado. O gargalo deixou de ser escrever código. Passou a ser **decidir bem antes e conferir de verdade depois.**

```mermaid
flowchart LR
  A[Especificar] --> B{Aprovado?}
  B -- não --> A
  B -- sim --> C[Construir só o que está escrito]
  C --> D[Revisar requisito por requisito]
  D -- falhou --> C
  D -- passou --> E[Entregar e registrar]
```

## Veja funcionando

O exemplo percorre um recurso real deste portfólio, o motivo da perda sugerido por IA no HubSpot:

1. **[Especificação](exemplo/especificacao.md):** problema, regras, critérios de aceite e o que fica de fora.
2. **[Código](https://github.com/camillafonsecaops-alt/case-diagnostico-comercial/blob/main/hubspot/motivo-da-perda.cjs)** construído a partir dela.
3. **[Revisão](exemplo/revisao.md):** 8 requisitos atendem, 2 em parte e 1 não atende.

Deixei o "não atende" de propósito. Todos os testes passavam. Quem achou o que faltava foi a revisão.

## As três etapas

| Etapa | Quem decide | Regra que não abro mão |
|---|---|---|
| Especificar | Pessoa, com entrevista de uma pergunta por vez | Tem seção "fora de escopo". Sem ela, tudo entra |
| Construir | IA, dentro do que foi aprovado | Ideia nova volta para a etapa 1 |
| Revisar | IA compara, pessoa dá o veredito | Sem evidência, não atende |

## Perguntas que evitam retrabalho

- O que acontece hoje quando isso dá errado, e quem descobre?
- Que decisão muda se isso existir?
- O que fazemos quando o dado faltar?
- O que alguém vai pedir na semana que vem e a resposta é não?
- Quem mantém quando eu não estiver?

## Quando não uso

Ajuste de cinco minutos, teste que vou jogar fora e exploração de dados. Especificar tudo é outra forma de perder tempo. Uso quando outra pessoa vai depender do resultado ou quando o erro alcança cliente, dinheiro ou dado pessoal.

## Usar

Copie o [modelo de especificação](MODELO.md), preencha até "Fora de escopo" e só então peça a construção.
