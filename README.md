# M Studios — canal de atualizações

Este repositório só serve `manifest.json`, lido pelo próprio M Studios (tela
Ajustes > Atualizações) para saber se existe uma versão nova.

## Como publicar uma versão nova

1. Vá em **Releases > Draft a new release** neste repositório.
2. Crie a tag no formato `vX.Y.Z` (ex.: `v1.2.0`) e anexe o instalador
   (`MStudiosSetup.exe`) como arquivo da release. Publique.
3. Calcule o sha256 do arquivo publicado (`sha256sum MStudiosSetup.exe` ou,
   no Windows, `CertUtil -hashfile MStudiosSetup.exe SHA256`).
4. Edite `manifest.json` neste repositório com a nova versão, o link de
   download da release (`.../releases/download/vX.Y.Z/MStudiosSetup.exe`) e
   o sha256 calculado.

O M Studios confere o sha256 antes de aceitar qualquer download — um
manifesto com link ou hash errado é rejeitado automaticamente, não instala
nada quebrado nem adulterado.
