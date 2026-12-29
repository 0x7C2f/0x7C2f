<!-- ──────────────────────────────────────── -->
<!--  0x7C2f | BloodShell-Themed Profile      -->
<!-- ──────────────────────────────────────── -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b0b0e,55:7f1d1d,100:dc2626&height=210&section=header&text=0x7C2f&fontSize=64&fontColor=f4f4f5&fontAlignY=36&desc=BloodShell%20%E2%80%A2%20Systems%20%E2%80%A2%20Autonomous%20Tooling&descAlignY=58&descSize=18&animation=fadeIn" alt="0x7C2f header banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/0x7C2f/bloodshell">
    <img src="https://img.shields.io/badge/Featured-BloodShell%20(bs)-dc2626?style=for-the-badge&labelColor=111113&logo=linux&logoColor=ef4444" alt="BloodShell badge" />
  </a>
  <a href="https://0x7c2f.github.io/bloodshell/">
    <img src="https://img.shields.io/badge/Docs-bloodshell-7f1d1d?style=for-the-badge&labelColor=111113" alt="BloodShell docs badge" />
  </a>
  <a href="https://twitter.com/0x7C2f">
    <img src="https://img.shields.io/badge/X-%400x7C2f-18181b?style=for-the-badge&labelColor=111113&logo=x&logoColor=f4f4f5" alt="X follow badge" />
  </a>
  <a href="https://grimdevelopment.com">
    <img src="https://img.shields.io/badge/Web-GrimDevelopment-18181b?style=for-the-badge&labelColor=111113&logo=vercel&logoColor=ef4444" alt="Website badge" />
  </a>
</p>

<p align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&pause=1400&color=ef4444&center=true&vCenter=true&width=720&lines=Building+BloodShell+%E2%80%94+native+GPU+terminal+in+Blood.;Wayland+%2F+Linux+tooling+with+wgpu-native+v29.;Autonomous+systems+%26+low-level+engineering."
    alt="Typing animation"
  />
</p>

<br>

<!-- ─────────────── Featured Project ─────────────── -->

<h2 align="center">🩸 Featured Project — <a href="https://github.com/0x7C2f/bloodshell">BloodShell (<code>bs</code>)</a></h2>

<p align="center">
  <a href="https://github.com/0x7C2f/bloodshell">
    <img src="https://raw.githubusercontent.com/0x7C2f/bloodshell/main/docs/banner.jpeg" alt="BloodShell banner" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://0x7c2f.github.io/bloodshell/">
    <img src="https://img.shields.io/badge/Website-0x7c2f.github.io%2Fbloodshell-dc2626?style=flat-square&labelColor=111113" alt="BloodShell website" />
  </a>
  <a href="https://aur.archlinux.org/packages/bloodshell-git">
    <img src="https://img.shields.io/badge/AUR-bloodshell--git-ef4444?style=flat-square&labelColor=111113&logo=archlinux&logoColor=f4f4f5" alt="AUR package" />
  </a>
  <a href="https://github.com/0x7C2f/bloodshell/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-7f1d1d?style=flat-square&labelColor=111113" alt="MIT License" />
  </a>
  <img src="https://img.shields.io/badge/Wayland%20%2F%20Linux-wgpu--native%20v29-18181b?style=flat-square&labelColor=111113" alt="Wayland and wgpu-native" />
</p>

<p align="center">
  A minimal native GPU terminal emulator written in <a href="https://blood-lang.org"><b>Blood</b></a>,<br>
  built on <code>ui</code>, <code>ui.tokens</code>, <code>ui.terminal</code>, <code>pty</code>, and <code>vt</code> — charcoal ground (<code>#111113</code>), crimson cursor (<code>#dc2626</code>).
</p>

<table align="center">
  <tr>
    <td><b>⚡ GPU-Accelerated</b></td>
    <td>Native Wayland / Linux rendering via <code>wgpu-native</code> v29</td>
  </tr>
  <tr>
    <td><b>🖥️ Full VT + PTY</b></td>
    <td>Non-blocking PTY, truecolor VT, IME, mouse, clipboard, resize &amp; titles</td>
  </tr>
  <tr>
    <td><b>🔤 Font Fallback</b></td>
    <td><code>FiraCode Nerd Font Mono</code> → <code>Hack Nerd Font Mono</code> → <code>DejaVu Sans Mono</code></td>
  </tr>
  <tr>
    <td><b>🛠️ Scriptable CLI</b></td>
    <td><code>-e</code>, <code>-c</code>, <code>--cwd</code>, <code>--title</code>, <code>--config</code>, <code>--font</code>, <code>--theme</code>, <code>--size</code></td>
  </tr>
  <tr>
    <td><b>⚙️ Simple Config</b></td>
    <td><code>~/.bsrc</code> or <code>~/.bs/config</code> — themes: <code>blood</code>, <code>dark</code>, <code>light</code></td>
  </tr>
</table>

<p align="center">
  <sub>Quick install (Arch / CachyOS): <code>yay -S bloodshell-git</code> &nbsp;•&nbsp; Or clone &amp; run <code>./install.sh</code></sub>
</p>

<details align="center">
  <summary><sub><code>bs --logo</code></sub></summary>

```text
               :-
              =%%+
            .#@%###:
           =%%%%*%##=
         .+%%%*. +%#**:
        -**#%=    :#*:.:
       +*+#*.       .-*@#.
     :.:=*=        -*%@*:.-
    +@#-.        :***=: -+*+.
  .:.=#@%=       *+++   :+*#*:
 .#+=: -#@#=.    :+***+-.:::-*-
 **=+-   :+##+.    .-=*###*+- :.
:**+=      =**#=        :=#%%#:
:*+++.   :+**=.            =%%%.
 +++=  -*#+-   :-----=:   ..=%%.
 .-. -**+:     .:.::::.  .=:-@-
   :+*=:               :==--+-
    .. .-=-::.....::-+++=--:
       :--===+++++**++=-:.
          ..:------:..

      bloodshell  [ BS ]
```

</details>

<br>

<!-- ─────────────── Ecosystem ─────────────── -->

<h2 align="center">⚙️ Also in the Blood Ecosystem</h2>

<p align="center">
  <a href="https://github.com/0x7C2f/marrow"><b>marrow</b></a> — unified toolkit of native Linux utilities &amp; daemons written in Blood<br>
  <a href="https://github.com/0x7C2f/bansible"><b>bansible</b></a> — native Blood port of a local Ansible playbook runner
</p>

<br>

<!-- ─────────────── About ─────────────── -->

<h2 align="center">👁️ About</h2>

<p align="center">
  <b>Developer. Builder. Systems Thinker.</b><br>
  Exploring the intersection of native systems, GPU interfaces, AI orchestration, and developer tooling.<br>
  <sub>Building fast, minimal software with <b>Blood</b>, <b>Linux / Wayland</b>, <b>Laravel / Filament</b>, and agentic pipelines.</sub>
</p>

<br>

<!-- ─────────────── Stats ─────────────── -->

<h2 align="center">📊 Stats</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=0x7C2f&show_icons=true&count_private=true&hide_border=true&hide=issues,contribs&bg_color=00000000&title_color=ef4444&icon_color=dc2626&text_color=f4f4f5&cache_seconds=86400">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=0x7C2f&show_icons=true&count_private=true&hide_border=true&hide=issues,contribs&bg_color=00000000&title_color=dc2626&icon_color=dc2626&text_color=18181b&cache_seconds=86400">
    <img height="180em" src="https://github-readme-stats.vercel.app/api?username=0x7C2f&show_icons=true&count_private=true&hide_border=true&hide=issues,contribs&bg_color=00000000&title_color=ef4444&icon_color=dc2626&text_color=f4f4f5&cache_seconds=86400" alt="0x7C2f's GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=0x7C2f&layout=compact&hide_border=true&bg_color=00000000&title_color=ef4444&text_color=f4f4f5&langs_count=6&hide=jupyter%20notebook,tex,css,php&cache_seconds=86400">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=0x7C2f&layout=compact&hide_border=true&bg_color=00000000&title_color=dc2626&text_color=18181b&langs_count=6&hide=jupyter%20notebook,tex,css,php&cache_seconds=86400">
    <img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=0x7C2f&layout=compact&hide_border=true&bg_color=00000000&title_color=ef4444&text_color=f4f4f5&langs_count=6&hide=jupyter%20notebook,tex,css,php&cache_seconds=86400" alt="Top languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=0x7C2f&hide_border=true&background=00000000&ring=dc2626&fire=ef4444&currStreakNum=f4f4f5&sideNums=f4f4f5&currStreakLabel=ef4444&sideLabels=a1a1aa&dates=71717a">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=0x7C2f&hide_border=true&background=00000000&ring=dc2626&fire=dc2626&currStreakNum=18181b&sideNums=18181b&currStreakLabel=dc2626&sideLabels=52525b&dates=71717a">
    <img src="https://streak-stats.demolab.com?user=0x7C2f&hide_border=true&background=00000000&ring=dc2626&fire=ef4444&currStreakNum=f4f4f5&sideNums=f4f4f5&currStreakLabel=ef4444&sideLabels=a1a1aa&dates=71717a" alt="GitHub streak stats" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-trophy.vercel.app/?username=0x7C2f&theme=darkhub&no-frame=true&no-bg=true&row=2&column=3&margin-w=8">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-trophy.vercel.app/?username=0x7C2f&theme=flat&no-frame=true&no-bg=true&row=2&column=3&margin-w=8">
    <img src="https://github-profile-trophy.vercel.app/?username=0x7C2f&theme=darkhub&no-frame=true&no-bg=true&row=2&column=3&margin-w=8" alt="GitHub trophies" />
  </picture>
</p>

<p align="center">
  <sub>
    🏅 Pair Extraordinaire ×2 &nbsp;•&nbsp; 🦈 Pull Shark ×2 &nbsp;•&nbsp; ⚡ Quickdraw &nbsp;•&nbsp; 🎲 YOLO &nbsp;•&nbsp; ✅ GitHub Developer Program Member
  </sub>
</p>

<br>

<!-- ─────────────── Contribution Flow ─────────────── -->

<h2 align="center">🧩 Contribution Flow</h2>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0x7C2f/0x7C2f/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/0x7C2f/0x7C2f/output/github-contribution-grid-snake.svg">
    <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/0x7C2f/0x7C2f/output/github-contribution-grid-snake-dark.svg" width="95%">
  </picture>
</p>

<br>

<!-- ─────────────── Tech Stack ─────────────── -->

<h2 align="center">🧰 Tech Stack</h2>

<p align="center">
  <sub><b>Systems &amp; Backend</b></sub><br>
  <img src="https://skillicons.dev/icons?i=linux,python,php,laravel,docker" alt="Systems and backend stack icons" />
</p>

<p align="center">
  <sub><b>Frontend &amp; Infra</b></sub><br>
  <img src="https://skillicons.dev/icons?i=vue,typescript,tailwind,git,cloudflare" alt="Frontend and infra icons" />
</p>

<p align="center">
  <sub><i>Blood · Wayland · wgpu-native · Vulkan · Pragmatic tooling that scales.</i></sub>
</p>

<br>

<!-- ─────────────── Connect ─────────────── -->

<h2 align="center">🤝 Connect</h2>

<p align="center">
  <a href="https://0x7c2f.github.io/bloodshell/"><b>bloodshell</b></a> •
  <a href="https://grimdevelopment.com"><b>grimdevelopment.com</b></a> •
  <a href="https://twitter.com/0x7C2f"><b>@0x7C2f</b></a> •
  <a href="https://github.com/0x7C2f"><b>github.com/0x7C2f</b></a>
</p>

<br>

<p align="center">
  <a href="https://github.com/0x7C2f">
    <img src="https://komarev.com/ghpvc/?username=0x7C2f&color=dc2626&labelColor=111113&style=flat-square&label=Profile+Views" alt="Visitor counter" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:dc2626,45:7f1d1d,100:0b0b0e&height=100&section=footer" alt="Footer banner" width="100%" />
</p>
