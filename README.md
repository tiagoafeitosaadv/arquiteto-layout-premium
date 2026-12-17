# arquiteto-layout-premium

Agente do Claude Code (subagente) de arquitetura e layout premium para sites, apps, sistemas jurídicos e interfaces de programas internos.

## O que faz
- Arquitetura de informação, fluxos e estados.
- Sistema de design (tokens de cor, tipografia, espaçamento, componentes).
- Sempre entrega 5 opções visuais em PNG, bem diferentes entre si.
- Revisão obrigatória por checklist antes da entrega.
- Playbooks para site comercial, app, sistema jurídico/processual e painel interno.

## Instalação
Copie o arquivo para a pasta de agentes do seu usuário:

```powershell
Copy-Item .\agents\arquiteto-layout-premium.md "$env:USERPROFILE\.claude\agents\"
```

Reinicie o Claude Code para que o agente seja carregado.

## Uso
Peça, por exemplo: "Use o arquiteto-layout-premium para montar a arquitetura e as 5 opções de layout do site do escritório."

## Referências
- Skill `ui-ux-pro-max` (base de estilos e paletas).
- WCAG 2.2, heurísticas de Nielsen, Apple HIG, Material Design.
- Coleções de agentes de UI/UX: [wshobson/agents](https://github.com/wshobson/agents), [HermeticOrmus/LibreUIUX-Claude-Code](https://github.com/HermeticOrmus/LibreUIUX-Claude-Code).
