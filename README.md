# Max Music – anúncios do player

`ads.json` é lido pelo app Max Music (celular) e mostrado no lugar da capa do player.
É atualizado sozinho: o n8n escolhe os produtos (Shopee e Mercado Livre) a cada 6 h e a Action
`Atualizar anúncios` copia a lista para cá a cada 3 h.

Para desligar os anúncios no app: em `ads.json`, troque `"enabled": true` por `false`.
