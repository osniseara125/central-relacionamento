# Central de Relacionamentos | Grupo Vamooh

Página estática (um único arquivo HTML) com a rede de relacionamento da carteira: anunciante, agência, planejadora e catalisador.

## Contatos protegidos

Os e-mails e telefones estão dentro do `index.html` criptografados (AES-256, chave derivada da senha). Sem a senha, o arquivo não revela nenhum contato. Ao clicar no nome de um contato do anunciante ou da agência, a página pede a senha e mostra os e-mails e o telefone.

Compartilhe a senha por um canal separado (nunca no repositório) e use uma senha longa. Quem tiver a senha vê todos os contatos.

## Publicar no GitHub Pages

1. Crie um repositório (por exemplo `central-relacionamentos`).
2. Envie `index.html` e `README.md` para a branch `main`.
3. Em Settings > Pages, em Build and deployment, escolha Deploy from a branch, branch `main` e pasta `/ (root)`. Salve.
4. Aguarde cerca de um minuto. O endereço será `https://SEU-USUARIO.github.io/central-relacionamentos/`.

Não envie o arquivo `senha.txt` para o repositório.
