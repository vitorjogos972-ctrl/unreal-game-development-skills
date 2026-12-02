# Unreal Game Development Skills

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Release](https://img.shields.io/badge/release-v0.1.0%20pre--release-orange)](https://github.com/vitorjogos972-ctrl/unreal-game-development-skills/releases/tag/v0.1.0)


Coleção de skills para agentes de IA que trabalham com Blender e Unreal Engine.

## Skills disponíveis

| Skill | Finalidade |
|---|---|
| [unreal-technical-art-director](skills/unreal-technical-art-director/SKILL.md) | Direção técnica de arte, exportação, materiais, terreno, vegetação, QA visual e desempenho |
| [unreal-character-equipment-director](skills/unreal-character-equipment-director/SKILL.md) | Personagens, rigging, pele, cabelo, vestuário, equipamentos modulares e Chaos Cloth |

São documentos de instrução reutilizáveis, não plugins da Unreal, add-ons do Blender, servidores MCP ou geradores automáticos de assets. Não incluem scripts ou assets privados do projeto de origem.

## Instalação

Com Node.js/npm disponíveis:

```sh
npx skills add vitorjogos972-ctrl/unreal-game-development-skills
```

Para instalar apenas uma:

```sh
npx skills add vitorjogos972-ctrl/unreal-game-development-skills --skill unreal-character-equipment-director
```

Também é possível copiar a pasta completa de uma skill para a pasta de skills do agente (por exemplo `.claude/skills/` no Claude Code). Preserve `SKILL.md` e `references/`.

## Exemplos

- "Audite meu pipeline de exportação Blender → Unreal e valide escala, pivôs e colisões."
- "Otimize materiais de terreno mantendo a qualidade visual e comparando o tempo de quadro."
- "Crie um personagem modular com roupas independentes e valide uma capa simulada em movimento."

## Limitações e compatibilidade

A estrutura segue o [padrão Agent Skills](https://agentskills.io/specification). As duas skills foram reconhecidas e instaladas localmente no Windows com Skills CLI v1.9.1, conforme informado pelo mantenedor. A ativação e a execução prática da edição pública no Claude Code, Codex, Blender e Unreal ainda não foram validadas. As APIs variam por versão. As lições técnicas descrevem observações de um piloto anterior, não garantias de resultado.

Ferramentas e skills externas são opcionais e não estão incluídas. Veja [THIRD_PARTY.md](THIRD_PARTY.md).

As instruções internas estão em inglês para facilitar distribuição internacional; o agente pode responder no idioma do usuário.

## Licença e contribuições

MIT para o conteúdo original sobre o qual o publicador possui direitos; licenças de terceiros continuam aplicáveis. Consulte [CONTRIBUTING.md](CONTRIBUTING.md) e [CHANGELOG.md](CHANGELOG.md).
