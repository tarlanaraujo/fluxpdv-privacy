# Como publicar a Política de Privacidade no GitHub Pages

## 1. Criar repositório no GitHub

1. Acesse https://github.com/new
2. Nome do repositório: `fluxpdv-privacy`
3. Marcar como **Public** (obrigatório para GitHub Pages gratuito)
4. NÃO inicializar com README (já temos os arquivos)
5. Clique em **Create repository**

## 2. Subir o código

Abra o PowerShell nesta pasta (`c:\FluxPDV\privacy-policy`) e rode:

```powershell
# Configure sua identidade (uma vez só)
git config --global user.email "SEU@EMAIL.COM"
git config --global user.name "Seu Nome"

# Aponte para o repositório criado (substitua SEU_USUARIO)
git remote add origin https://github.com/SEU_USUARIO/fluxpdv-privacy.git
git branch -M main
git push -u origin main
```

## 3. Ativar GitHub Pages

1. No repositório, vá em **Settings → Pages**
2. Em **Source**, selecione: `Deploy from a branch`
3. Branch: `main` / Folder: `/ (root)`
4. Clique em **Save**
5. Aguarde ~2 minutos. A URL será:
   `https://SEU_USUARIO.github.io/fluxpdv-privacy/`

## 4. Inserir a URL no Play Console

No Play Console → **Configuração do app → Política de privacidade**:
```
https://SEU_USUARIO.github.io/fluxpdv-privacy/
```

---

## Exemplo com usuário `tarsystem`

Se seu GitHub é `tarsystem`:
- Remote: `https://github.com/tarsystem/fluxpdv-privacy.git`  
- URL final: `https://tarsystem.github.io/fluxpdv-privacy/`
