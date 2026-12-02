# Brand voice kit

A Claude Code skill that writes, rewrites and reviews copy in your brand's voice, in French, English and Spanish, and removes the tics that make text read as AI-generated.

*Version française plus bas.*

## What is inside

```
skills/brand-voice/
  SKILL.md             the mechanics: typography per language, AI-tic hunting,
                       per-format playbooks, review procedure
  voice.template.md    the file you fill in with your brand's voice
  voice.example.md     a completed example for a fictional company
```

The skill separates what is universal (the mechanics) from what is yours (the voice file). You keep one `voice.md` per brand; the skill stays the same.

## Install

1. Copy `skills/brand-voice/` into `~/.claude/skills/` (all projects) or `.claude/skills/` in a repository (one project).
2. Copy `voice.template.md` to `voice.md` at the project root (or `.claude/brand-voice/voice.md`) and fill it in. No time? Ask Claude: "Create my voice file from these texts" and give it three to five pieces you consider on-voice.
3. Ask for copy as usual ("Write a LinkedIn post about…", "Review this landing page", "Translate en.json into Spanish"). The skill loads the voice file first.

## Credits

The AI-tic section is original writing, informed by public work on spotting machine-written prose. If you want a deeper English list, see [stop-slop](https://github.com/hardikpandya/stop-slop) by Hardik Pandya (MIT), which you can install alongside this skill.

## License

MIT, see [LICENSE](LICENSE).

---

# Kit de voix de marque

Un skill Claude Code qui rédige, réécrit et relit vos contenus dans la voix de votre marque, en français, anglais et espagnol, et retire les tics qui font passer un texte pour généré par IA.

## Contenu

- `skills/brand-voice/SKILL.md` : la mécanique (typographie par langue, chasse aux tics IA, règles par format, procédure de relecture).
- `skills/brand-voice/voice.template.md` : le fichier à remplir avec votre voix.
- `skills/brand-voice/voice.example.md` : un exemple rempli pour une entreprise fictive.

Le skill sépare ce qui vaut pour toutes les marques (la mécanique) de ce qui vous appartient (le fichier de voix). Un `voice.md` par marque, un seul skill.

## Installation

1. Copiez `skills/brand-voice/` dans `~/.claude/skills/` (tous les projets) ou dans `.claude/skills/` d’un dépôt (un projet).
2. Copiez `voice.template.md` en `voice.md` à la racine du projet (ou dans `.claude/brand-voice/voice.md`) et remplissez-le. Pas le temps ? Demandez à Claude « Crée mon fichier de voix à partir de ces textes » en lui donnant trois à cinq contenus qui vous ressemblent.
3. Demandez vos contenus comme d’habitude (« Écris un post LinkedIn sur… », « Relis cette landing page », « Traduis en.json en espagnol »). Le skill charge d’abord le fichier de voix.

## Crédits

La section sur les tics IA est rédigée pour ce kit. Pour une liste anglaise plus fournie, voir [stop-slop](https://github.com/hardikpandya/stop-slop) de Hardik Pandya (licence MIT), installable en complément.

## Licence

MIT, voir [LICENSE](LICENSE).
