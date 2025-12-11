📋 Diagnóstico Capilar – Formulário Interativo

## 🌟 Visão Geral do Projeto

Um formulário **profissional**, **moderno** e totalmente **responsivo** desenvolvido para analisar o perfil capilar do usuário e recomendar a linha de tratamento ideal com base em suas respostas.

Este projeto utiliza **HTML + CSS + JavaScript puro**, sem dependências externas, e foi pensado para entregar uma experiência fluida, estética e altamente funcional.

## 🎯 Objetivo

O propósito do formulário é oferecer uma **análise personalizada** de cuidados capilares com base em três fatores principais:

1.  **Textura do cabelo**
2.  **Principais preocupações**
3.  **Objetivo final desejado**

Com isso, o sistema aplica uma **lógica de pontuação ponderada** para determinar qual linha de tratamento é a mais adequada.

---

## ✨ Principais Funcionalidades

### 🧠 Sistema de Diagnóstico Inteligente

O formulário utiliza um algoritmo de pontuação com base em pesos diferentes para cada pergunta:

| Pergunta | Peso | Importância |
| :------- | :--- | :---------- |
| 1        | 1    | Baixa       |
| 2        | 3    | **Alta** |
| 3        | 2    | Média       |

As combinações resultam na linha ideal entre as seguintes:
* `Acqualift`
* `Banana & Mel`
* `BB Cream`
* `Extreme Power`
* `Magic Apple`
* `Nano S.O.S`
* `Ouro 24K`
* `Plástica dos Fios`
* `Classic`

### 🧮 Lógica Ponderada de Recomendação

> * Cada resposta adiciona pontos específicos a uma ou mais linhas.
> * Ao final, o sistema identifica a linha com maior pontuação.
> * Em caso de empate, opta pela primeira linha listada.

### 🎨 Design e Experiência do Usuário (Glassmorphism)

* ✔ Efeito glass / blur (**Liquid Glass**)
* ✔ Cards interativos
* ✔ Ícones e imagens ilustrativas
* ✔ Animações suaves (fade-in e hover)
* ✔ **Responsividade total** (mobile, tablet, desktop)

### 🚀 Navegação e Feedback

* **Barra de Progresso Dinâmica:** Mostra o avanço do usuário ao longo do diagnóstico.
* **Navegação Inteligente:** Botões Voltar e Avançar, Pré-validação de respostas, Rolagem automática para o topo.
* **Modal Explicativo:** Cada opção possui um botão "Mais informações" que exibe detalhes adicionais.
* **Tela de "Loader":** Overlay animado indicando que o diagnóstico está sendo processado.

### 🧾 Resultado Personalizado

Ao final, o usuário recebe:

* Saudação personalizada com **nome**
* **Imagem** da linha recomendada
* **Texto completo** explicando o diagnóstico
* **Cupom exclusivo** (`premium-black`)
* Botão para o **site** da linha
* Botão de **WhatsApp** direcionado para consultoras (com mensagem automatizada)

---

## 📌 Tecnologias Utilizadas

| Tecnologia | Versão/Tipo | Observação |
| :--------- | :---------- | :--------- |
| HTML5      | -           | Estrutura |
| CSS3       | -           | Estilização |
| JavaScript | Vanilla     | Lógica e Interação |
| UI/UX      | Glassmorphism | Design Moderno |
| Layout     | Responsivo  | Uso de *media queries* avançadas |

**Nenhuma biblioteca externa é necessária.**

---

## 🧪 Lógica Interna Resumida

1.  O usuário responde **nome** + **3 perguntas**.
2.  O sistema coleta as respostas.
3.  Para cada pergunta, aplica **pesos específicos** (1, 3 e 2).
4.  Cada resposta adiciona **pontos** às linhas correspondentes.
5.  A linha com **maior pontuação** é a **recomendação final**.
6.  É exibida a interface de resultado com: Nome do usuário, Imagem da linha, Texto descritivo, Link do produto, Cupom e WhatsApp com mensagem pronta.

---

## 📱 Responsividade e Acessibilidade

### 📐 Adaptação do Layout

O layout é totalmente adaptável para: Smartphones pequenos, Tablets e Monitores grandes.

Principais elementos adaptáveis:
* Tamanho das imagens
* Colunas das opções
* Tipografia
* Espaçamento interno de containers

### ♿ Acessibilidade

O projeto inclui:
* Uso correto de `aria-hidden`.
* Fechamento de modais via tecla **ESC**.
* Overlay clicável para fechar modais.
* Botões grandes e fáceis de tocar em mobile.

---

### 📸 Visuais do Projeto

* **Página 1 do Formulário:**
 
    <img width="944" height="600" alt="image" src="https://github.com/user-attachments/assets/c12d6f08-bf97-4d99-b7a8-4f010bb2d508" />

* **Pergunta 1 do Formulário:**
 
    <img width="492" height="829" alt="image" src="https://github.com/user-attachments/assets/c690e445-9a6b-4f68-bb52-816354c2af05" />

* **Pergunta 2 do Formulário:**
  
   <img width="365" height="897" alt="image" src="https://github.com/user-attachments/assets/cebe038d-56c2-4c0e-91a8-63592317458f" />

* **Pergunta 3 do Formulário:**
  
  <img width="368" height="935" alt="image" src="https://github.com/user-attachments/assets/8d6c0d24-85c8-4558-94c4-49976ffe2db0" />

* **Resultado Final (Recomendação):**
 
    <img width="366" height="562" alt="image" src="https://github.com/user-attachments/assets/742b21e1-2aa4-4959-9bad-469442cad436" />


## 📄 Licença

Este projeto pode ser usado e adaptado livremente. Se publicar, considere mencionar a Prohair ❤️
