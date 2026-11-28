# 📝 EscreveAki

> Um post-it digital que funciona offline: lembretes, progresso de etapas e fotos com legenda, tudo numa folha amarela só sua.

Feito por **Anthony William Staiger**, com apoio do Claude (Anthropic) · Cosmópolis, SP, Brasil · 2026

<!-- Coloque aqui os prints do app (pasta assets/) -->
<!-- ![Tela principal](assets/tela-principal.png) -->
<!-- ![Tela de fotos](assets/tela-fotos.png) -->

---

## O que é

O EscreveAki nasceu de uma necessidade simples: anotar ideias soltas ao longo do dia sem esquecer, e ter um jeito leve de registrar o que foi feito em cada projeto, como um pequeno diário de obra.

É um app Android com cara de post-it: folha amarela, alfinete no topo e canto dobrado. Sem conta, sem nuvem, sem peso.

## Funções

- **Lembretes** com caixinha de marcar e data. Cada item leva uma etiqueta de autoria: **EU** (anotado por mim) ou **CRAUDIO** (recebido do Claude).
- **Progresso de etapas:** a seção "Recebido" mostra um cronograma com barra de progresso e checklist. Cada etapa concluída é marcada.
- **Fotos com legenda:** uma tela separada para organizar fotos em ordem, escrever uma legenda curta em cada uma e gerar um **pacote compacto** para compartilhar.
- **Importar:** o botão "Importar do Craudio" traz um cronograma pronto para dentro do app.
- **Funciona offline.**

## Instalação

1. Baixe o APK mais recente na aba **[Releases](../../releases)**.
2. No celular Android, permita a instalação de apps de fontes externas, se pedir.
3. Abra o arquivo baixado e instale.

> Requer Android 7.0 (API 24) ou superior.

## Para quem quer compilar

O app foi feito com [Apache Cordova](https://cordova.apache.org/).

```bash
npm install
cordova platform add android
cordova build android
```

## Status

Versão **1.0.0**, em fase de testes. Feedback e ideias são bem-vindos, é só abrir uma *issue*.

## Autor

**Anthony William Staiger** · [GitHub](https://github.com/anthonystaiger8-bit)

## Licença

<!-- Escolha a licença antes de publicar. Exemplo: -->
<!-- CC BY-NC-ND 4.0 · Copyright (c) 2026 Anthony William Staiger -->

---

*"Anota aqui, que depois a gente não esquece."*
