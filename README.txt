# PriceFinder AI — versão inicial

## O que está incluído
- Aplicação web responsiva para Android e computador.
- Pesquisa que cria links de pesquisa para AliExpress, Temu, Amazon, eBay e Google Shopping.
- Registo manual de ofertas com preço, moeda, loja e link original.
- Ordenação/comparação das ofertas guardadas.
- Conversão de referência entre AOA, USD, EUR, BRL, GBP e CNY usando uma API pública de câmbio.
- PWA: manifest e service worker para instalação quando alojada em HTTPS.

## Limitações honestas desta versão
Esta versão NÃO recolhe automaticamente preços/stock das lojas, não verifica automaticamente a reputação de vendedores e não garante que as páginas de pesquisa abram a aplicação nativa. Os resultados são links de pesquisa para as plataformas; confirma preço, vendedor, envio, impostos e disponibilidade no destino.
Para preços automáticos são necessárias integrações autorizadas (APIs oficiais, feeds de afiliados ou fornecedores de dados), backend seguro, chaves API guardadas no servidor e base de dados. Não coloques segredos no HTML.

## Como usar pelo telemóvel
1. Extrai o ZIP.
2. Publica os ficheiros num alojamento HTTPS estático (por exemplo, GitHub Pages ou Netlify).
3. Abre o endereço publicado no Chrome do Android.
4. No menu do Chrome, escolhe “Adicionar ao ecrã inicial” ou “Instalar aplicação”, se aparecer.

Abrir index.html localmente permite testar a interface, mas a instalação PWA e o service worker precisam de HTTPS ou localhost.
