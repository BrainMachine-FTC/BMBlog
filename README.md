# Blog da BrainMachine

Este é o pacote do site público. Os posts são escritos no painel **Blog da equipe** do BMConnect e aparecem aqui assim que são publicados.

1. Publique os arquivos de regras v11 no **Firestore Database → Regras** e no **Storage → Regras** do projeto **bmconect-19ee8**.
2. Atualize o repositório atual do BMConnect com o ZIP v11. Entre como líder, abra **Blog da equipe** e use **Copiar configuração**.
3. Descompacte o pacote do blog. Substitua a linha de **blog-config.js** pela linha copiada. Envie todos os arquivos à raiz do outro repositório, incluindo **.nojekyll**.
4. No repositório do blog, configure **Settings → Pages → Deploy from a branch**, usando a branch desejada e **/ (root)**. O blog usa links com fragmento para abrir posts no GitHub Pages.
5. Para comentários e votos, confira se o provedor **Google** está ativo e se o domínio do blog (exemplo: **brainmachine-ftc.github.io**) está em **Authentication → Settings → Authorized domains**. Se o blog e o BMConnect usam o mesmo domínio, a autorização existente cobre os dois caminhos.
6. Para fotos e PDFs, o domínio público precisa estar no CORS do bucket existente. Se você já usa o encurtador no mesmo domínio, o CORS existente pode atendê-lo. Para outro domínio, acrescente a origem às entradas atuais do bucket. O arquivo **cors-storage.json** é um modelo e deve incluir também as origens que o bucket já atende antes de aplicar com gcloud storage buckets update gs://bmconect-19ee8.firebasestorage.app --cors-file=cors-storage.json.

## Uso diário

- Deixe **Publicar no blog** desmarcado para salvar como rascunho. Volte a marcar para publicar.
- Cada post aceita até seis anexos, entre fotos JPG/PNG/WEBP de até 5 MB e PDFs de até 15 MB.
- Adicione o usuário do Instagram e, se quiser, uma enquete de duas a quatro opções. A enquete mantém as opções após a publicação para preservar os votos.
- O público pode ler sem conta. Uma conta Google pode votar uma vez na enquete e escrever um comentário por post. A líder aprova, oculta ou exclui comentários no painel.
- O link **Projetos e links** é exibido quando a URL do catálogo está preenchida em **Nosso encurtador** no BMConnect.

Documentação: [Google no Firebase](https://firebase.google.com/docs/auth/web/google-signin) e [Downloads e CORS](https://firebase.google.com/docs/storage/web/download-files).
