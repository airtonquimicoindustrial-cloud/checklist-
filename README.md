# Inicializa git dentro da pasta dist
git init

# Adiciona os arquivos
git add .

# Faz o primeiro commit
git commit -m "Checklist Água Adicionada de Sais - Build"

# Adiciona o repositório remoto (troque pelo seu usuário e repo)
git remote add origin https://github.com/SEU-USUARIO/checklist-agua-sais.git

# Envia para o branch principal
git branch -M main
git push -u origin main
