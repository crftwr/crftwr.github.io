---
layout: default
description: Keyboard-driven tools for operating your computer faster. Windows, macOS, and terminal.
# The cards at the top: one entry for each product, in this order.
products:
  - name: Keyhac
    url: https://crftwr.github.io/keyhac/
    what: Key customization tool
    image: /images/1.jpg
  - name: XeFM
    url: https://crftwr.github.io/xefm/
    what: Dual pane file manager
    image: /images/2.jpg
  - name: EoSh
    url: https://crftwr.github.io/eosh/
    what: Terminal shell with rich tab-completion and context-switching
    image: /images/3.gif
  - name: PuiKit
    url: https://crftwr.github.io/puikit/
    what: Cross platform GUI/TUI framework for Python
    image: /images/4.png
  - name: ExoHands
    url: /exohands/
    what: AI agent that works in any desktop app, alongside you (in development)
    image: /images/5.png
---

# craftware

<p class="lead">Keyboard-driven tools for operating your computer faster.<br>Windows, macOS, and terminal.</p>

<div class="cards">
{%- for p in page.products %}
<a class="card" href="{{ p.url | relative_url }}"><img src="{{ p.image | relative_url }}" alt="{{ p.name }}"><b>{{ p.name }}</b><span>{{ p.what }}</span></a>
{%- endfor %}
</div>

## Other Products

- [Keyhac 1](https://crftwr.github.io/keyhac/) - Key customization tool - Windows and macOS (succeeded by Keyhac 2)
- [CraftLaunch](clnch/) - Command line styled application launcher
- [内骨格](cfiler/) - Two pane file commander
- [LREdit](lredit/) - Text editor
- [CraftMemo](cmemo/) - Desktop memo

## Contact us

- [GitHub - crftwr](https://github.com/crftwr)
- [X - @crftwr](https://x.com/crftwr)
