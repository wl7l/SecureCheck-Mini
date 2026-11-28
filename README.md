# 🛡️ SecureCheck

**SecureCheck** é um aplicativo que ajuda as pessoas a se protegerem de golpes digitais. O usuário envia um texto, um arquivo ou um print de algo que achou suspeito (uma mensagem, um link, um e-mail) e o app, usando inteligência artificial, analisa o conteúdo e mostra se ele parece seguro ou não.

Além da análise, o app também ensina: tem uma área de estudos com materiais sobre golpes e um quiz para o usuário testar o que aprendeu.

---

## 📌 Sobre o projeto

O SecureCheck é um projeto acadêmico desenvolvido em grupo na faculdade de Ciência da Computação.

- **Origem:** começou na UC de **Interação Humano-Computador (IHC)**, onde foi criado o protótipo de alta fidelidade no **Penpot**.
- **Continuação:** neste semestre virou um **projeto de extensão**, com uma versão funcional do app, e foi **aprovado na plataforma de extensão**.
- **Hoje:** o projeto é usado como base em outras UCs, e a ideia do grupo é continuar evoluindo o app.

---

## ✨ Funcionalidades

### 🔍 Análise com IA
O usuário envia um **texto, arquivo ou print** e a IA (Google Gemini) analisa o conteúdo. O resultado aparece de forma simples, por cores:

| Cor | Significado |
|-----|-------------|
| 🟢 **Verde** | Conteúdo parece seguro |
| 🟡 **Amarelo** | Atenção, pode ser suspeito |
| 🔴 **Vermelho** | Alto risco de golpe |

### 📚 Estudos
Cerca de **10 materiais** explicando os golpes digitais mais comuns e como se proteger deles.

### 🧠 Quiz
Quiz com **5 temas**, com perguntas geradas por IA, para o usuário testar seus conhecimentos.

### ⚙️ Ajustes (Acessibilidade)
- Modo escuro
- Modo fácil
- Texto maior
- Alto contraste

---

## 🖥️ Versões do app

| Versão | Descrição |
|--------|-----------|
| **SecureCheck (Java)** | Aplicativo desktop em Java com interface gráfica, feito no IntelliJ, fiel ao protótipo do Penpot e com IA integrada. |
| **SecureCheck Web (PWA)** | Versão web que pode ser acessada pelo navegador e instalada no celular. |
| **SecureCheck Mini** | Versão reduzida em Java Swing, feita do zero para a UC de Algoritmos e Programação. Tem materiais, quiz e acessibilidade, mas não tem a análise com IA. |

---

## 🧩 SecureCheck Mini

O SecureCheck Mini é a versão mais simples do app, feita para a UC de Algoritmos e Programação. Ele foi feito todo em Java Swing, sem bibliotecas de fora e sem precisar de internet para funcionar (só para abrir os vídeos e audiobooks). Como não tem a análise com IA, ele não precisa de chave de API.

### Como funciona

Quando o app abre, aparece uma tela de abertura com o nome **SecureCheck** por 2 segundos. Depois ele vai para a tela inicial, onde tem os botões **Materiais** e **Quiz**. Na parte de baixo fica a barra de navegação com **Home, Estudos, Quiz e Ajustes**, e o botão da tela em que o usuário está fica destacado.

**Estudos:** tem 5 materiais. Cada um abre em uma tela com o texto completo, com rolagem, e embaixo tem os botões **Voltar**, **Vídeo** (abre um vídeo no YouTube) e **Audiobook** (abre um áudio feito no NotebookLM). Os materiais são:

1. Como não cair em armadilhas digitais
2. Como proteger sua vida online
3. Protegendo sua família e seus dados
4. A importância de atualizar suas chaves de segurança
5. Compras online e pagamentos digitais com segurança

**Quiz:** o usuário escolhe o tema e quantas questões quer responder (5 ou 10). Os temas são **Geral** e um para cada material (Armadilhas digitais, Vida online, Família e seus dados, Chaves de segurança e Compras online). São 60 questões no total, 10 por tema, todas com 5 alternativas e baseadas nos materiais. As questões vêm embaralhadas, então cada quiz sai diferente.

Durante o quiz, o usuário marca uma alternativa e confirma. Aí a alternativa fica verde se acertou ou vermelha se errou, e aparece o gabarito. Dá para voltar para a questão anterior ou abandonar o quiz. No final aparece quantas questões ele acertou: se acertou mais de 60%, o resultado fica verde, se não, fica laranja.

**Ajustes:** tem os botões de Modo escuro, Modo fácil, Texto maior e Modo de alto contraste, cada um com Ligado e Desligado. O modo escuro troca o fundo branco do app inteiro por um fundo escuro.

### Arquivos do projeto

| Arquivo | O que faz |
|---------|-----------|
| `Main.java` | Abre o app. |
| `JanelaPrincipal.java` | Janela principal. Guarda as telas, os textos dos materiais e os links dos vídeos e audiobooks, e faz a troca entre as telas. |
| `Navegador.java` | Interface com os nomes das telas e o método `irPara`, usado para trocar de tela. |
| `BarraNavegacao.java` | Barra de baixo com os botões Home, Estudos, Quiz e Ajustes. |
| `Cores.java` | Cores do app e o modelo de botão usado nas telas. |
| `TelaSplash.java` | Tela de abertura. |
| `TelaHome.java` | Tela inicial. |
| `TelaEstudos.java` | Lista dos materiais. |
| `TelaMaterial.java` | Tela que mostra o conteúdo de cada material. |
| `TelaQuiz.java` | Escolha do tema, as questões e o resultado do quiz. |
| `TelaAjustes.java` | Tela de ajustes. |
| `TemaEscuro.java` | Faz o modo escuro funcionar em todas as telas. |

---

## 🛠️ Tecnologias

- **Java** (interface gráfica / Java Swing)
- **IntelliJ IDEA**
- **Google Gemini** (inteligência artificial)
- **Penpot** (protótipo)
- **HTML, CSS e JavaScript** (versão PWA)
- **Netlify** (hospedagem da versão web)
- **YouTube e NotebookLM** (vídeos e audiobooks dos materiais)

---

## ▶️ Como rodar (versão Java)

1. Clone ou baixe este repositório.
2. Abra a pasta do projeto no **IntelliJ IDEA**.
3. Configure a sua **chave da API do Gemini** no local indicado no código.
4. Execute a classe principal do projeto.
5. Pronto, o SecureCheck vai abrir na tela inicial.

> ⚠️ Não publique a sua chave da API em repositórios públicos.

## ▶️ Como rodar (SecureCheck Mini)

1. Clone ou baixe este repositório.
2. Abra a pasta do SecureCheck Mini no **IntelliJ IDEA**.
3. Use o **Java 25** ou mais novo, porque o código usa o `void main()` sem classe e o `_` nos eventos dos botões.
4. Execute o arquivo `Main.java`.
5. Pronto, o app vai abrir na tela de abertura e depois na tela inicial.

---

## 🗂️ Etapas do projeto

Durante o desenvolvimento, o grupo passou pelas seguintes etapas:

- Sprint 1
- Persona
- Mapa de empatia
- Jornada do usuário
- Proposta de valor
- Protótipo no Penpot
- Versão funcional em Java
- Versão web (PWA)
- SecureCheck Mini (Algoritmos e Programação)
- Vídeo pitch

---

## 🎯 Objetivo

Golpes digitais estão cada vez mais comuns e muitas pessoas não sabem identificar quando uma mensagem ou link é perigoso. O SecureCheck quer ser uma ferramenta simples e acessível, que qualquer pessoa consiga usar, para checar antes de clicar e aprender a se proteger.

---

## 📄 Licença

Projeto desenvolvido para fins acadêmicos.
