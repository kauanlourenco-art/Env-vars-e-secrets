# Respostas do Desafio de Variáveis

### 1. Por que a Secret aparece no log como *** e a variável aparece normalmente?
O GitHub utiliza um mecanismo de máscara para Secrets. Como elas contêm dados sensíveis (senhas, tokens), o sistema as oculta automaticamente nos logs para evitar exposição. As Variables são para dados de configuração pública, por isso ficam visíveis.

### 2. O Job deploy_app consegue ler a variável BUILD_VERSION criada no Job build_app? Por quê?
Não. Variáveis definidas dentro de um Job têm escopo local. Além disso, cada Job no GitHub Actions roda em uma máquina virtual (runner) isolada e independente da outra.
