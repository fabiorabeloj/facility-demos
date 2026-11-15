# Facility demos

Página de vendas e demonstrações interativas de uma **recepcionista digital** para pequenos negócios: o atendimento automático que responde clientes no WhatsApp com cardápio, horários, agendamento e pedidos.

**[Ver ao vivo →](https://fabiorabeloj.github.io/facility-demos/)**

![Página inicial da Facility](docs/landing.png)

## O que tem aqui

| Página | O que mostra |
|---|---|
| [`index.html`](https://fabiorabeloj.github.io/facility-demos/) | Página de vendas: problema, como funciona em 3 passos, planos e chamada para contato. |
| [`demo/`](https://fabiorabeloj.github.io/facility-demos/demo/) | Conversa simulada no navegador com três tipos de negócio (pizzaria, salão e clínica), com perguntas sugeridas e passagem para atendimento humano. |
| [`pietra/`](https://fabiorabeloj.github.io/facility-demos/pietra/) | Demonstração de uma secretaria digital para escola: dúvidas de pais, agendamento de visita e matrícula. |
| [`privacidade.html`](https://fabiorabeloj.github.io/facility-demos/privacidade.html) | Política de privacidade em linguagem simples, alinhada à LGPD. |

![Demonstração no navegador](docs/demo.png)

## Como foi feito

- HTML, CSS e JavaScript puros, sem framework e sem etapa de build.
- Layout pensado primeiro para o celular.
- As respostas da demonstração são simuladas no próprio navegador, com dados de exemplo; nada é enviado a servidor.
- Publicado com GitHub Pages.

## Rodar localmente

```sh
python -m http.server 8000
```

Abra http://localhost:8000.

---

**English:** sales page and in-browser demos of a digital receptionist for small businesses (restaurant, salon, clinic and a school front desk). Plain HTML/CSS/JavaScript, mobile-first, simulated responses with sample data, deployed on GitHub Pages. [Live demo](https://fabiorabeloj.github.io/facility-demos/).

Feito por [Fabio Rabelo](https://github.com/fabiorabeloj).
