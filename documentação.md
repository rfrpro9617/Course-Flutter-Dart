# Comando para criar um novo projeto

> flutter create <nome-do-projeto>

# Como os arquivos .dart são analisados?

O parsed de cima para baixo e no final o código é convertido para linguagem de máquina.

# Qual a vantagem de usar const nos seus widgets?

Evita que o widget seja reconstruído quando a tela atualiza (rebuild), reutilizando a mesma instância na memória e melhorando a performance do app.

# Gerenciamento simples do estado do aplicativo

- No Flutter, faz sentido manter o estado acima dos widgets que o utilizam.