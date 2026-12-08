# editaSkill

Skill **reel** para Claude Code: corta e edita um reel 9:16 a partir da gravação bruta de alguém falando.

Skill original de [Felpborges/skill-reel](https://github.com/Felpborges/skill-reel). Todo o crédito do método e do código é do autor.

## Instalar

```bash
git clone https://github.com/Lucas-Tundo/editaSkill.git /tmp/editaSkill
mkdir -p ~/.claude/skills
cp -R /tmp/editaSkill/skill-reel ~/.claude/skills/reel
```

Depois, no Claude Code, mande o vídeo e peça "edita esse reel" (ou use `/reel`).

## Mais detalhes

Requisitos da máquina, fluxo de corte e edição, estrutura de pastas e licenças do material embutido estão em [skill-reel/README.md](skill-reel/README.md).
