# Burlesco userscript

A partir da versão 15.0, o userscript e a extensão para Firefox são gerados
no repositório [burlesco/burlesco](https://github.com/burlesco/burlesco).
Envie contribuições e relatos de problemas por lá.

A versão 14.3 serve para direcionar as próximas atualizações automáticas
ao novo repositório. Para instalações novas, use o
[userscript da versão mais recente](https://github.com/burlesco/burlesco/releases/latest/download/burlesco.user.js).

## Como gerar a versão antiga

O script `build.py` é um pré-processador de userscript.

### @webRequestItem
O Tampermonkey [não suporta múltiplas entradas para a tag @webRequest](https://github.com/Tampermonkey/tampermonkey/issues/397), então teríamos que escrever todos os filtros de URL em uma linha. Porém isso prejudicaria os diffs e deixaria o código pouco legível.

Com a tag `@webRequestItem`, podemos especificar um elemento do array de `@webRequest` separadamente. O pré-processador `build.py` então converte essas entradas em um único `@webRequest`.
