# Especificar, construir, revisar: meu método com IA

> Método de trabalho para construir automações e sistemas com apoio de IA sem perder o controle do escopo.

```mermaid
flowchart LR
  A[Especificar] --> B{Aprovado?}
  B -- não --> A
  B -- sim --> C[Construir só o que está escrito]
  C --> D[Revisar requisito por requisito]
  D -- falhou --> C
  D -- passou --> E[Entregar e registrar]
```

## 1. Especificar

Entrevista de descoberta, uma pergunta por vez, até existir um documento com problema, regras, fora de escopo e critérios de aceite. Modelo em [MODELO.md](MODELO.md).

## 2. Construir

A IA implementa o que está na especificação. Ideia nova não entra no meio: volta para a etapa 1.

## 3. Revisar

Cada requisito recebe **atende**, **atende em parte** ou **não atende**, com a evidência que sustenta o veredito. Sem evidência, não atende.

## Por que funciona

- A decisão de negócio fica com a pessoa, escrita e rastreável.
- A revisão compara com o combinado, não com a impressão de que "parece pronto".
- Outra pessoa consegue retomar o trabalho pelo documento.
