# sankler.com.br: instruções do projeto

- Site estático em HTML e CSS, publicado pelo GitHub Pages: tudo o que está no repositório vai ao ar. Arquivos de ferramenta (`PRODUCT.md`, `DESIGN.md`, `.impeccable/`, notas `*.webp.json`) ficam fora do Git pelo `.gitignore`.
- Português em `/` e inglês em `/en/`. Toda mudança vale para as duas páginas.
- O site é sempre escuro. A marca Sankler mora em `assets/brand/`; este é o kit oficial e os outros projetos copiam os arquivos daqui.
- O único script é o snippet do Cloudflare Web Analytics. Sem cookies; o rodapé diz que as visitas são contadas, então não prometa "sem rastreadores".
- Toda página HTML (inclusive página nova ou 404) leva a `<meta http-equiv="Content-Security-Policy" ...>` logo depois de `<meta charset="utf-8">`, antes de qualquer CSS ou script, mantendo a política das páginas existentes (sem `'unsafe-inline'`, `'unsafe-eval'` nem `data:`).
- Versão: aparece no rodapé das duas páginas (`.version`).
- Publicar é fazer push na `main` (o Pages atualiza em cerca de um minuto). Confirme com o dono antes.
