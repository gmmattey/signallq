# Workflow do repositório

O time, o fluxo, o Handoff e os vereditos estão em [`TIME.md`](TIME.md). Este arquivo guarda o que é do SignallQ. A governança vive em [`AGENTS.md`](../AGENTS.md).

- Pergunta ou ideia em voz alta não é ordem: pede análise de produto e impacto, sem tocar em código.
- Mudança que aciona o gate arquitetural tem design doc revisado pelo Mateus antes do código. Plano que precisa sobreviver à sessão vai em `.agents/architecture-plan.md`.

---

## Hotfix

Build quebrada ou fluxo crítico de produção inoperante: Camillo faz o conserto cirúrgico mínimo, Renan valida o caminho crítico, Lucas registra depois de estabilizar. Urgência não autoriza esconder risco, remover teste, inventar dado de medição nem alterar contrato em silêncio. Se a causa for estrutural, abra o gate arquitetural depois.

---

## Comandos canônicos de validação

Rode antes de considerar qualquer alteração concluída:

| Área | Comandos |
| :--- | :--- |
| **Android** (`android/`) | `./gradlew test` · `./gradlew ktlintCheck detekt` · `./gradlew assembleDebug` |
| **Workers** (`integrations/cloudflare/<worker>/`) | testes definidos no `package.json` do Worker |
| **Web** (`web/`) | comandos do `web/AGENTS.md` / `package.json` |
| **Windows** (`windows/`) | `npm test` e `cargo test` em `windows/src-tauri` (ver `docs/windows/`) |
| **Docs e skills** | `bash scripts/validar-docs.sh --base origin/main` · `bash scripts/sync-skills-mirrors.sh --check` |

---

## As 3 regras inegociáveis de qualidade

1. **Compilou não é funcionou.** Só se entrega após prova de comportamento no cenário feliz e no de erro.
2. **Honestidade de dado.** Erro, timeout ou falta de dado **nunca** viram zero nem sucesso inventado.
3. **Mudança cirúrgica.** Não toque em arquivo fora do escopo combinado; menos linhas alteradas, menos chance de quebra.

---

## Declare o estado real da entrega

Documentado, implementado localmente, validado em emulador, validado em aparelho físico, enviado ao teste fechado e publicado são estados diferentes. Diga qual deles vale e o que **não** foi executado.
