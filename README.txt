# MENTORA 1.0 — PWA experimental

## O que já funciona
- Interface responsiva escura.
- Tarefas e prioridades.
- Caderno de ideias.
- Registro manual de entradas e saídas.
- Temas de estudo.
- Hábitos diários.
- Avaliação semanal.
- Backup e restauração em JSON.
- Voz experimental pelo reconhecimento e síntese de voz do navegador.

## Limitações importantes
- Esta versão ainda NÃO usa um modelo de IA. As respostas de voz são regras locais demonstrativas.
- Reconhecimento de voz depende do navegador, conexão e permissão de microfone.
- Dados ficam no armazenamento local do navegador. Limpar os dados do navegador pode apagá-los.
- Faça backups regularmente.
- Não armazene senhas, documentos sensíveis ou dados bancários completos.

## Como publicar gratuitamente com GitHub Pages
1. No GitHub, crie uma conta ou entre na sua conta.
2. Crie um repositório novo chamado `mentora`.
3. Envie todos os arquivos desta pasta para a raiz do repositório (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`).
4. Abra Settings > Pages.
5. Em Build and deployment, escolha Deploy from a branch.
6. Selecione a branch `main` e a pasta `/ (root)`, depois Save.
7. Aguarde a publicação e abra o endereço HTTPS que o GitHub Pages fornecer.
8. No Android, abra esse endereço no Chrome, menu ⋮ > Instalar app ou Adicionar à tela inicial.

## Teste local
Service workers e instalação PWA exigem HTTPS ou localhost. Abrir o `index.html` diretamente como arquivo não ativa a instalação/offline.
