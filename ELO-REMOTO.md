# Elo Remoto para Windows

Primeira adaptação do cliente RustDesk 1.5.4 para suporte acompanhado. O mesmo executável portátil serve para o técnico e para a pessoa atendida. O cliente mantém a captura, os codecs, o controle autorizável de mouse e teclado, a sinalização de rede e o transporte direto ou retransmitido do RustDesk. Não usa o servidor JavaScript do Elo Remoto anterior.

No primeiro uso, a aprovação por clique é o padrão e a transferência de arquivos vem desativada. A interface tem ícone, nome e cores próprios. O pacote mantém os avisos e a licença AGPL-3.0 do projeto original. O servidor de identificação e retransmissão pode ser configurado no cliente. Esta adaptação não provisiona infraestrutura e não promete acesso contínuo à infraestrutura pública do RustDesk.

## Compilar no GitHub Actions

1. Crie um repositório GitHub vazio, chamado `elo-remoto-native`. Use o conteúdo desta pasta inteira, incluindo `.github` e `libs/hbb_common`. Mantenha o repositório anterior do Render separado.
2. No Git Bash, iniciado dentro desta pasta, execute os comandos abaixo. Troque `SEU-USUARIO` pelo nome da sua conta do GitHub. O `--force` inclui os ícones e outros arquivos de origem que o `.gitignore` herdado ignora. A pasta extraída contém somente os arquivos que devem ser enviados.

   ```sh
   git init -b main
   git add --force --all
   git commit -m "Elo Remoto baseado no RustDesk 1.5.4"
   git remote add origin https://github.com/SEU-USUARIO/elo-remoto-native.git
   git push -u origin main
   ```

3. No novo repositório, abra **Actions → Compilar Elo Remoto para Windows x64 → Run workflow**. Quando a execução finalizar com sucesso, abra o artefato **Elo-Remoto-Windows-x64**. Ele traz `EloRemoto.exe`, a licença e o ZIP do código-fonte correspondente. Guarde o código junto a cada versão distribuída e ofereça acesso a quem recebe o executável, conforme a licença. O build não usa assinatura Authenticode.

## Testar nos dois PCs

Abra o mesmo `EloRemoto.exe` nos dois PCs. No PC atendido, copie o ID exibido em **Receber suporte**. No PC do técnico, informe o ID em **Prestar suporte** e solicite a conexão. No PC atendido, confira quem solicitou e aceite. Teste digitação, rolagem e movimento primeiro na mesma rede e depois nas redes que vocês usarão. Confira no cliente se a sessão foi direta ou retransmitida. A qualidade depende de rede, máquina e disponibilidade do servidor de retransmissão.

## Origem e verificações

- [RustDesk 1.5.4](https://github.com/rustdesk/rustdesk/tree/244a2dc3e66453747902824b618f5a73dfd17d80)
- [Submódulo hbb_common](https://github.com/rustdesk/hbb_common/tree/4aa4ed26519b15ede45ca3fa5b955c687b4cd3ae), incluído no pacote de fonte.
- [Licença original](LICENCE).

Esta versão inicial precisa passar pelo primeiro build Windows e pelo teste de conexão real antes de ser distribuída para atendimento.
