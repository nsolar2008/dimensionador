# NexVolt Engenharia Elétrica · Dimensionador FV

Site estático: abra `index.html` em qualquer hospedagem (GitHub Pages, Netlify, Hostinger).

- `index.html` – dimensionador, orçamento e gerador da proposta comercial em PDF.
- `catalogo.json` – catálogo de módulos, inversores e estruturas das distribuidoras.
  O site lê este arquivo ao abrir. A tarefa semanal do Claude atualiza ele toda segunda-feira.

Edições feitas na aba Catálogo ficam salvas no navegador de quem editou.
Para que valham para todos, use "Exportar catalogo.json" e substitua o arquivo no repositório.

Inversores no catálogo: uma linha por marca e por fase, por exemplo
`Solis (mono): 3,4,5,6,8,10`, `Solis (tri): 15,20,25` (trifásico 380 V) e `Solis (tri 220V): 15,20,25` (trifásico 220 V).
Microinversores e híbridos levam `(micro)` e `(híbrido)`; se forem trifásicos, `(micro tri)` e `(híbrido tri)`.
