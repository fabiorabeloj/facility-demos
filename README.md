# Recepcionista digital

Simulação de atendimento para uma clínica, um salão e uma pizzaria. O ponto do estudo é decidir **o que o sistema pode responder e o que precisa ir para uma pessoa**.

**[Abrir a conversa no navegador](https://fabiorabeloj.github.io/facility-demos/demo/)**

[![Conversa com a clínica: a pergunta sobre convênio é encaminhada para a recepção](docs/demo.png)](https://fabiorabeloj.github.io/facility-demos/demo/)

## Como ela decide

| Ordem | Situação | O que acontece |
| --- | --- | --- |
| 1 | A pessoa pede atendimento humano | Encaminha |
| 2 | Existe uma regra para o assunto | Responde só com o que está cadastrado |
| 3 | Não existe regra | Diz que vai confirmar e encaminha |

Abaixo de cada resposta, a tela mostra a regra usada.

## Três perguntas para testar na clínica

| Pergunta | Resposta esperada |
| --- | --- |
| Tem horário essa semana? | Oferece três horários da agenda de exemplo |
| Vocês atendem convênio? | Encaminha para a recepção, sem prometer cobertura |
| Quanto custa um clareamento? | Explica que o valor depende da avaliação |

A terceira pergunta revelou um erro na revisão de 17/12/2026. A regra geral de preço vinha antes da regra de tratamento, e a clínica respondia só o valor da avaliação. A ordem foi corrigida em [`demo/index.html`](demo/index.html).

## Limites

- As respostas vêm de regras escritas em JavaScript. Não há modelo de linguagem.
- Negócios, preços e horários são fictícios. Nenhuma mensagem sai do navegador.
- O encaminhamento é simulado. Não há WhatsApp, agenda ou recepção conectados.

## Rodar no computador

```sh
python -m http.server 8000
```

Abra http://localhost:8000/demo/. São HTML, CSS e JavaScript, sem instalação.

---

**English:** a rule-based front desk simulation for a clinic, a salon and a pizzeria. It shows which rule produced each answer and hands the conversation to a person when there is no rule. [Open the demo](https://fabiorabeloj.github.io/facility-demos/demo/).

Projeto pessoal de [Fabio Rabelo](https://github.com/fabiorabeloj), desenvolvido com apoio de IA.
