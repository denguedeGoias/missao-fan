# MISSÃO 14 — Conheça, entenda e investigue

Projeto independente de fãs. Não é o site oficial do Partido Missão.

## Como publicar (GitHub Pages)
1. Crie uma conta no GitHub e um repositório novo (público).
2. Envie todos os arquivos desta pasta para a raiz do repositório (Add file → Upload files). Inclua a pasta `data` e o arquivo `.pages.yml`.
3. No repositório: Settings → Pages → "Deploy from a branch" → ramo `main`, pasta `/ (root)` → Save. O endereço aparece ali em poucos minutos.

## Como editar o conteúdo (painel)
1. Abra https://app.pagescms.org e entre com o GitHub.
2. Autorize o Pages CMS no seu repositório e abra-o.
3. Escolha Notícias, Vídeos, Verdade ou Mentira?, Propostas, O Partido ou Renan Santos, edite e salve.
4. Cada salvamento vira uma atualização no repositório, e o GitHub Pages republica o site em alguns minutos.

## Onde ficam os dados
Pasta `data/`: noticias.json, videos.json, checagens.json, propostas.json, partido.json, renan.json. O painel edita esses arquivos; você também pode editá-los direto no GitHub.

## Cuidados
- Abra o site por um endereço web (GitHub Pages). Abrir o `index.html` direto do computador não carrega os dados.
- Em Propostas, cada item precisa de um identificador único (letras minúsculas e hífen, ex.: p-saude).
- Em Vídeos, use só o código do YouTube (os 11 caracteres depois de `v=`).
- Confirme a autoria e a autorização de uso das imagens (foto de fundo, logotipo do partido, foto do deputado) antes de publicar.
