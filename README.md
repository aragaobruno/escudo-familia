# Escudo Família — Protocolo Familiar Anti-Golpe

[![Live Demo](https://img.shields.io/badge/Live_Demo-aragaobruno.github.io%2Fescudo--familia-brightgreen?style=for-the-badge&logo=googlechrome)](https://aragaobruno.github.io/escudo-familia/)

**Live Demo:** [https://aragaobruno.github.io/escudo-familia/](https://aragaobruno.github.io/escudo-familia/)

O **Escudo Família** é uma ferramenta de código aberto, simples e focada em privacidade, projetada para ajudar famílias brasileiras a se protegerem contra fraudes financeiras urgentes. O foco principal é combater golpes ao vivo por telefone e mensagens, como o golpe da clonagem de voz e pedidos urgentes de Pix usando falsos novos números de parentes.

## O Problema

O Brasil enfrenta uma epidemia de golpes digitais e de engenharia social:
* **24 milhões de brasileiros** são vítimas de golpes anualmente.
* Os **idosos são os alvos preferenciais**, perdendo em média **5 vezes mais recursos financeiros** do que outros grupos demográficos.
* Golpistas hoje utilizam tecnologias avançadas de **Inteligência Artificial para clonar a voz** de filhos ou netos em ligações telefônicas dramáticas e urgentes. Nesses cenários, detectores comuns de spam ou aplicativos de segurança de mensagens são inúteis porque o contato ocorre em tempo real.

---

## O que a ferramenta faz

O aplicativo permite configurar em apenas **5 minutos** um protocolo de emergência familiar baseado em três pilares:
1. **Palavra-Código Secreta da Família:** Uma chave verbal que apenas os membros da família sabem e que nenhum golpista consegue adivinhar ou obter.
2. **Regra das Duas Confirmações:** Um processo mental simples de 10 segundos: Desligar a chamada imediatamente, perguntar a palavra-código e ligar de volta para um número pré-cadastrado.
3. **Cartão de Emergência Imprimível:** Um cartão visual físico para ser deixado perto do telefone residencial, na geladeira ou na carteira dos familiares mais vulneráveis.

---

## Compromisso com a sua Privacidade

O Escudo Família foi projetado sob a filosofia de **Segurança por Ausência de Dados (Zero-Server Architecture)**:
* **Zero Servidor:** Não há banco de dados nem APIs de terceiros.
* **Sem Contas ou Login:** Você não precisa cadastrar e-mail, CPF, telefone ou qualquer outra informação pessoal.
* **100% Local:** Todos os dados inseridos são armazenados unicamente no próprio dispositivo através do `localStorage` do seu navegador. Nada sai do seu aparelho.
* **Funciona Offline:** Por ser um Progressive Web App (PWA) com Service Worker, depois de abrir o site pela primeira vez, ele funcionará em qualquer lugar mesmo sem internet.

---

## Como usar em 3 Passos

1. **Configurar:** Acesse a primeira tela e defina a Palavra-Código da sua família, uma pergunta de segurança e insira até 3 números de telefone de parentes de confiança. Clique em "Salvar".
2. **Imprimir/Salvar:** Vá para a aba "Ver Cartão", marque se deseja imprimir a palavra-código (recomendamos deixar desmarcado e apenas memorizar por segurança) e clique em "Imprimir / Salvar em PDF".
3. **Treinar:** Pratique no simulador de golpes na terceira aba para condicionar o reflexo de desligar imediatamente ao receber ligações suspeitas.

---

## Guia prático: Como um Neto configura para um Avô/Avó

1. Abra o site no celular ou tablet do seu avô/avó.
2. Na aba **Configurar**, crie junto com eles uma palavra secreta divertida ou marcante (ex: `MelanciaAzul` ou `CafeComBolo`) que seja fácil de lembrar.
3. Insira o seu número de telefone e o de outros parentes próximos nos campos de contatos de confirmação.
4. Clique em **Salvar**.
5. No menu do navegador, clique em **"Adicionar à tela inicial"** para instalar o Escudo Família como um aplicativo no celular do seu avô/avó.
6. Imprima o PDF do cartão gerado e coloque-o em um local visível na casa deles (por exemplo, na porta da geladeira ou ao lado do telefone fixo).
7. Execute com eles o **Simulador de Golpes** (aba 3) para treinar o reflexo de desligar a chamada quando alguém pedir Pix urgente.

---

## Licença e Ecossistema

Este projeto é software livre, disponibilizado sob a **Licença MIT** (consulte o arquivo `LICENSE` para detalhes).

Ele é o primeiro módulo (**Projeto A**) de um ecossistema aberto de soluções tecnológicas anti-fraude e educação digital focado em proteger os cidadãos mais vulneráveis da nossa sociedade.
