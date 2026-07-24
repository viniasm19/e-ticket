# 🎫 e-Ticket

Aplicação web de venda de ingressos, desenvolvida como projeto de estudo de HTML, CSS e JavaScript.

## 📋 Sobre o projeto

O e-Ticket simula a compra de ingressos para um evento, com três tipos disponíveis: **Pista**, **Cadeira superior** e **Cadeira inferior**. O usuário escolhe o tipo e a quantidade desejada, e o sistema atualiza o estoque disponível de cada categoria em tempo real.

## 🎮 Como usar

1. Escolha o **tipo de ingresso** (Pista, Cadeira superior ou Cadeira inferior)
2. Informe a **quantidade** desejada (de 1 a 10)
3. Clique em **Comprar**
4. Se houver disponibilidade, a compra é confirmada e o estoque do tipo escolhido é atualizado
5. Se a quantidade pedida for maior que o estoque disponível, o sistema avisa que não há ingressos suficientes

## ✨ Funcionalidades

- Seleção de tipo de ingresso via dropdown
- Definição de quantidade com validação de limite (1 a 10)
- Verificação de estoque antes de confirmar a compra
- Atualização do estoque disponível em tempo real na tela
- Feedback de sucesso ou indisponibilidade para o usuário

## 🛠️ Tecnologias utilizadas

- **HTML5** — estrutura da página e formulário
- **CSS3** — estilização com Grid/Flexbox, tipografia customizada (Google Fonts) e imagens de fundo
- **JavaScript** — lógica de compra, controle de estoque e manipulação do DOM

## 📁 Estrutura de arquivos

```
e-ticket/
├── index.html
├── styles/
│   ├── style.css
│   └── _reset.css
├── js/
│   └── app.js
└── assets/
    ├── PNG/
    │   ├── Logo e-tricket.png
    │   ├── Arrow down.png
    │   └── Imagem com borda.png
    └── SVG/
        ├── Ingresso.svg
        ├── Grafismo verde.svg
        └── Hachuras.svg
```

## 🚀 Como executar

1. Clone o repositório:

```bash
git clone https://github.com/viniasm19/e-ticket.git
```

2. Abra a pasta do projeto:

```bash
cd e-ticket
```

3. Abra o arquivo `index.html` no seu navegador — não é necessário nenhum servidor ou instalação.

## 📚 Aprendizados

Projeto desenvolvido como estudo de JavaScript, explorando:

- Captura de valores de `<select>` e `<input type="number">`
- Estruturas condicionais para direcionar a lógica de compra por tipo
- Conversão de texto para número com `parseInt()`
- Atualização dinâmica do conteúdo da página com `textContent`
- Uso de `alert()` para feedback ao usuário

## 👤 Autor

Feito por **Vini Melo** — [GitHub](https://github.com/viniasm19)
