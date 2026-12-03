 <p align="center">
  <img src="./gambiarra.png" alt="Gambiarra" width="220" />
</p>

<h1 align="center">gambiarra</h1>

<p align="center">
  <strong>Menos complicação. Mais solução.</strong><br />
  O caminho mais curto entre o problema e algo que funciona.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-Skill-black?style=flat-square" alt="Claude Code Skill" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License" />
</p>

---

## 🛠️ O que é?

**Gambiarra** é uma skill para Claude Code que ensina uma coisa simples: não complique o que não precisa ser complicado.

A proposta é desenvolver com pragmatismo. Entender o problema, encontrar o caminho mais simples, fazer a alteração necessária e conferir se tudo funciona.

Não é sobre escrever código de qualquer jeito. É sobre evitar:
- Arquiteturas desnecessárias.
- Refatorações que ninguém pediu.
- Dependências para resolver problemas simples.
- Agentes trabalhando sem motivo.
- Testes e processos que só fazem perder tempo.
- Gastar contexto investigando o que não importa.

**Preguiça inteligente também é engenharia.**

## 💤 Quando usar?

Use a Gambiarra sempre que precisar:

- Criar ou implementar funcionalidades.
- Corrigir bugs e investigar erros.
- Refatorar ou revisar código.
- Planejar mudanças técnicas.
- Continuar um trabalho já iniciado.
- Resolver aquele problema que parece simples, mas alguém quer transformar em um projeto de seis meses.

## ⚙️ Como ela trabalha?

| Etapa | O que acontece |
|---|---|
| 01. Entender | Descobre o que precisa ser feito e quando considerar concluído. |
| 02. Investigar | Olha apenas os arquivos e informações relevantes. |
| 03. Simplificar | Escolhe a menor solução correta, aproveitando o que já existe. |
| 04. Resolver | Implementa e corrige a causa do problema. |
| 05. Verificar | Executa os testes adequados e confere o resultado. |
| 06. Encerrar | Registra o que falta, se faltar algo, e para de mexer. |

## 📏 Algumas regras básicas

- **Não invente trabalho:** faça o que foi pedido, não o que sua criatividade mandar.
- **Menos é mais:** evite abstrações e dependências sem necessidade.
- **Não trabalhe à toa:** agentes paralelos só quando realmente ajudam. No máximo dois por padrão.
- **Não trapaceie nos testes:** nunca esconda erros removendo verificações importantes.
- **Segurança não é opcional:** cuidado com permissões, autenticação, dados e segredos.
- **Não finja que funcionou:** diga exatamente o que foi implementado e o que foi testado.
- **Saiba a hora de parar:** resolveu? Verificou? Então acabou.

## 📦 Instalação

Coloque a pasta `gambiarra` no diretório de skills do Claude Code.

**Windows**
```powershell
%USERPROFILE%\.claude\skills\gambiarra\
```

**Linux / macOS**
```bash
~/.claude/skills/gambiarra/
```

A estrutura deve ficar assim:

```text
gambiarra/
├── SKILL.md
├── README.md
└── gambiarra.png
```

**Importante:** no início do `SKILL.md`, confira se o identificador está correto:

```yaml
---
name: gambiarra
---
```

Renomear a pasta não altera automaticamente o nome definido no arquivo.

## 📝 Como deve responder?

Nada de relatórios gigantes para uma correção de duas linhas.

A preferência é por algo assim:

```text
Feito: Corrigido o problema de autenticação.

Verificado: Typecheck e testes executados com sucesso.

Pendente: Nada.
```

Sem listar cada arquivo, cada comando e cada pensamento da IA. Só o que realmente importa.

## 💡 Filosofia

A Gambiarra não quer reinventar a roda.

Quer que a roda gire.

Não precisa de 15 arquivos para resolver um problema de 3 linhas. Não precisa de três agentes para mudar um botão. E definitivamente não precisa transformar cada tarefa em uma reforma completa.

**Faça o necessário. Faça direito. Teste. E vá viver.**

<p align="center">
  <strong>Se funciona, está seguro e foi verificado, não complique.</strong>
</p>

---

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE).
