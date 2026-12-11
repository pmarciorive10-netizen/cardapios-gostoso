# Cardápios digitais — São Miguel do Gostoso

Cardápios digitais hospedados como sites estáticos gratuitos no Render
(abrem na hora; não dormem). Cada cardápio envia o pedido ao seu backend
de pedidos e também ao WhatsApp do restaurante.

- `naim/` — Naim Pizzas Gostosenses (delivery)
  - Pedidos: https://naim-pedidos-backend.onrender.com
  - WhatsApp: (84) 99454-9409
- `barraca/` — Barraca do Camarão, Praia de Tourinhos (consumo no local)
  - Pedidos: https://barraca-pedidos-backend.onrender.com
  - WhatsApp de pedidos: (84) 99182-5363
- `caipirao/` — Caipirão Gostoso, Av. dos Arrecifes 1066, Centro
  - Pedidos: https://caipirao-pedidos-backend.onrender.com
  - WhatsApp de pedidos: (84) 99479-2537
- `painel-caipirao/` — Painel da cozinha do Caipirão Gostoso (PIN da equipe)
  - Pedidos: https://caipirao-pedidos-backend.onrender.com

Os painéis da cozinha (PIN por restaurante) leem os pedidos desses backends.
Para atualizar um cardápio, basta substituir o `index.html` da pasta e
o Render publica sozinho.
