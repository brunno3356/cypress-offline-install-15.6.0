# Instalação Offline do Cypress (Versão 15.6.0) em Ambiente com Proxy Restrito

Este tutorial documenta o processo de instalação manual do **Cypress 15.6.0** em um ambiente corporativo com **restrições de acesso à internet**, onde a instalação padrão (`npx cypress install`) não funciona.

Ao invés de usar a instalação automática, realizamos a configuração manual adicionando o binário diretamente ao cache local do Cypress.

---

## ✅ Cenário

* Ambiente com **proxy restrito** (sem acesso liberado para download do Cypress)
* Necessidade de utilizar o Cypress em um projeto já existente
* Instalação tradicional falhando

---

## 🧭 Caminho do Cache do Cypress no Windows

O binário do Cypress precisa estar neste diretório:

```
C:\Users\SEU_USUARIO\AppData\Local\Cypress\Cache\15.6.0\
```

No caso específico deste ambiente:

```
C:\Users\estagiario52106\AppData\Local\Cypress\Cache\15.6.0\
```

Dentro dessa pasta precisam existir **duas** subpastas:

```
Cypress
binary_state
```

---

## 📦 Passos Realizados

### 1) Baixar o binário do Cypress

Baixamos o Cypress **já compilado** (binário), fora da rede restrita.

### 2) Criar estrutura de cache

Criamos manualmente a pasta correspondente à versão:

```
C:\Users\SEU_USUARIO\AppData\Local\Cypress\Cache\15.6.0
```

### 3) Inserir o binário

Copiamos a pasta `Cypress` e `binary_state` para dentro da pasta acima.

### 4) Verificar

Executar no terminal dentro do projeto:

```
npx cypress open
```

Se a instalação estiver correta, o Cypress irá abrir normalmente sem baixar nada da internet.

---

## 🎯 Resultado

Cypress abriu **com sucesso**, mesmo em ambiente com **proxy restrito**, sem necessidade de solicitar liberação da rede.

---

## 💡 Por que isso funciona?

Quando o Cypress é iniciado, ele procura por um binário **já presente** no cache.
Se encontrar, ele **não tenta fazer download**, contornando o bloqueio corporativo.

---

## 📝 Observação

Se você atualizar o Cypress no futuro, será necessário repetir esse processo para a nova versão, criando uma nova pasta:

```
C:\Users\SEU_USUARIO\AppData\Local\Cypress\Cache\<nova-versao>\
```

---

## 🌐 Compartilhando Com a Comunidade

Essa solução é **útil para qualquer pessoa** trabalhando em ambiente corporativo com proxy.

Se quiser contribuir:

* Dê ⭐ no repositório
* Crie issue sugerindo melhorias
* Compartilhe com sua equipe

---

### Feito por: **Brunno Araújo**

Estagiário de QA | Automatização & Resolução de Problemas em Ambientes Restritos 💻🚀

---

## 📣 Me siga no LinkedIn

[www.linkedin.com/in/brunno-gonçalves](http://www.linkedin.com/in/brunno-gonçalves)
