# Repository Abstract
This is the second of two repositories dedicated to the _Quant's Bible_, a public and open-access knowledgebase containing rigorous mathematical foundations for independent quant researchers. This specific repository provides the web container that the viewer can see and interact with. Note that the other [repository](https://github.com/slacker021/quant_bible_notes.git) holds the markdown files and Lean proofs. 

This repository is a [clone](https://github.com/oleeskild/obsidian-digital-garden.git) of the Obsidian Digital Garden plugin repository, which contains the raw files needed to start an empty web container that acts as a statistic site generator. The original Digital Garden SSG was created by *Ole Elskild Steensen*, and more information on its features can be found in the [Digital Garden Manual](https://docs.forestry.md/). 

### Mandated Separation from Notes Repo
It is worth noting that an attempt was made to merge this repository with the other that holds the notes and Lean files. However, the structure of the original Digital Garden repository by Steensen was only made to hold the web components. Adding the markdown and lean files led to the website being unable to deploy properly. As of now, a dedicated repository for the website is necessary. Aside from holding said web components for the SSG, this repository does not do anything else. Hence, this repository will not see much alterations aside from published being added/altered/removed. Most of the project activity can be seen in the markdown/lean repository. 

---
# Technical Specifications

### Hosting via Vercel
The notes are hosted with the use of _Vercel_, an agentic website development platform that enables easy hosting. More information on the deployment metrics can be found in the [deployment display](https://vercel.com/crapdosis/quant_notes) while the website itself is accessible via its [domain](https://quantnotes.vercel.app/). 

### Plugins
In addition to the Digital Garden plugin for Obsidian, select sub-plugins are installed to add additional functionality. These plugins are considered different from the built-in plugins included in Digital Garden: 

##### Extensions by Ole Eskild Steensen**
- _Copy Code Button_ adds a copy button to every code block, enabling readers to easily copy the code they are reading rather than having to manually scroll through and select the code block, which usually results in the copied code being weirdly formatted. 
- _Giscus Comments_ allows readers with Github accounts to comment on the page they are reading. This is useful for suggestions or spotting errors.
- _Image Lightbox_ allows readers to click on any image and view it full-sized.
- _Sidebar Controls_ allows readers to collapse the left sidebar, which provides a file tree that allows them to switch between various notes in the repository, and the right sidebar, which allows them to conveniently fast-forward or backward between various parts of the specific note they are reading.

##### Extensions by Kolten Bendickson**
- _Appearance & Reading_ enables the rendering of 2D and 3D [Easy-TikZ figures](https://community.obsidian.md/plugins/easy-tikz), with the figures being rendered as SVGs. This is a simplifed version of `LaTeX`-based `TikZ`, which is a package that [enables](https://tikz.net/) the rendering of scientific figures in `LaTeX` documents. 
- _Clean Print_ adds a small print icon on the bottom-left that gives readers a:
	- 	 Live layout preview to see how the page will look like before printing.
	- 	 Study-sheet presets that allow for the alteration of size notes to account for reader's choice of paper used.
	- 	 Option theme styling for readers who want it to be printed with the original look and colors (default print presets are white).
	- 	 Styling and page numbering if the printed page is long.
-  _Reading Progress & Reusume_ provides a progress bar on the top of the UI, along with optional per-note resume prompts. The reader can more easily track their progress with this one. 
- _Resizable Panes & Reading Width_ gives accessible side-pane resizing, reversible collapse, and a live centered reading-width control.
