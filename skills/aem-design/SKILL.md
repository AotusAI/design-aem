---
name: Adobe Experience Manager (HTL) design rules
description: Adobe Experience Manager (HTL) design edit rules. Use when editing Adobe Experience Manager source from Design Mode or for design changes in that stack.
trigger: manual
---
# Adobe Experience Manager (HTL): Design Mode edit rules

Adobe Experience Manager. Components live in ui.apps/src/main/content/jcr_root/apps/<site>/components/<name>/: <name>.html (HTL), _cq_dialog/.content.xml (the author dialog) and .content.xml (the component node).
Change classes and markup in HTL; keep data-sly-* attributes, ${} expressions (with their @ context options) and data-sly-use models intact. Never remove the XSS context of an expression.
Styles and scripts live in ui.frontend (webpack) and reach pages through client libraries; component styles go in ui.frontend/src/main/webpack/components/.
New author-editable fields need a dialog field in _cq_dialog/.content.xml and a Sling Model getter in core/; page content itself is edited in the AEM editor, never in the repository.
Core Components proxies (sling:resourceSuperType core/wcm/components/...) are extended, never copied from /libs.
