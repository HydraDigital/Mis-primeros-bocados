# Mis Primeros Bocados — España

Página de ventas para España (precio en euros), clonada de la versión de Argentina.

- Página: `index.html` (estática, sin build).
- Imágenes y vídeo: `assets/img/`. Estilos de la plataforma original: `assets/css/`.
- Checkout: los botones de compra llevan a `checkout/` (página propia, igual a la de Argentina) y le pasan las UTMs. El pago lo procesa Whop dentro de la página (tarjeta y los medios locales que Whop muestre según el país: Bancontact, transferencia, débito SEPA…). El plan está en `checkout/index.html`, en la constante `PLAN`.
- Ofertas extra (Mis Primeros Juegos / Mis Primeras Noches): en `checkout/index.html`, lista `BUMPS`. Están ocultas mientras su `plan` esté vacío; crea cada producto en Whop y pega su `plan_…` para activarlas.
- Después del pago, Whop lleva al comprador a `gracias/`, que dispara el evento Purchase del píxel de Meta.
- Precio: 9,90 € (antes 29,90 €). Bonos valorados en 15 € cada uno.
