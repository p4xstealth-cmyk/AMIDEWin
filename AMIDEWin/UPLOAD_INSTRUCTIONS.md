# INSTRUÇÕES PARA UPLOAD NO GITHUB 
 
## 1. Criar Repositório 
1. Vá para: https://github.com/new 
2. Repository name: **AMIDEWin** 
3. Description: **EFI Tools Collection for P4X Spoofer** 
4. Public 
5. Clique em "Create repository" 
 
## 2. Upload dos Arquivos 
1. Na página do repositório, clique em "uploading an existing file" 
2. Arraste todos os arquivos desta pasta (AMIDEWin) 
3. Commit message: "feat: AMIDEWin EFI Tools Collection" 
4. Clique em "Commit changes" 
 
## 3. Criar Release 
1. Vá para: https://github.com/redefinks/AMIDEWin/releases 
2. Clique em "Create a new release" 
3. Tag: **v1.0.0** 
4. Title: **AMIDEWin EFI Tools v1.0** 
5. Description: 
   ```markdown 
   ## 🛠️ AMIDEWin EFI Tools Collection 
ECHO est� desativado.
   Ferramentas EFI completas para P4X Spoofer v2.0 
ECHO est� desativado.
   ### 📦 Arquivos incluídos: 
   - amideefix64.efi - Ferramenta principal AMIDE 
   - afuefix64.efi - Ferramenta AFU 
   - ChgLogo.efi - Alteração de logo 
   - Compress.efi - Compressão 
   - flash2.efi - Flash tool 
   - logo.nsh - Script de logo 
   - efi/boot/ - Arquivos de boot EFI completos 
ECHO est� desativado.
   ### ✅ Compatível com P4X Spoofer v2.0 
   ``` 
6. Faça upload do arquivo **AMIDEWin-Complete.zip** 
7. Clique em "Publish release" 
 
## 4. Testar Download 
Após criar o release, teste se o P4X Spoofer consegue baixar de: 
- https://github.com/redefinks/AMIDEWin/releases/latest/download/AMIDEWin-Complete.zip 
