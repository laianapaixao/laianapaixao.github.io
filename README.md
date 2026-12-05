# Laiana Farias Paixão

Página pessoal: secretária executiva, servidora federal na UFPA e mestranda em Administração Pública (PROFIAP/UFRA).

Site estático, sem etapa de build. Publicação prevista em https://laianapaixao.github.io

## Estrutura

    index.html            conteúdo da página
    assets/css/style.css  cores, fontes e layout
    assets/foto.jpg       foto do topo
    .nojekyll             publica os arquivos como estão no GitHub Pages

## Ver no computador

    python3 -m http.server 8000

Depois abra http://localhost:8000

## Como atualizar

- **Texto:** em `index.html`, cada seção tem um `id` (sobre, formacao, trajetoria, pesquisa, cursos, contato).
- **Nova produção:** copie um bloco `<article class="feature">` na seção `pesquisa`.
- **Foto:** substitua `assets/foto.jpg` (vertical, proporção próxima de 3:4).
- **Cores:** variáveis no início de `assets/css/style.css`.

Fonte dos dados profissionais: [Currículo Lattes](http://lattes.cnpq.br/6580954550847475) e informações fornecidas pela titular.
