# ARCA SDK

Facturación electrónica argentina desde cualquier app, sin intermediarios.

Emitir un comprobante válido ante ARCA (ex AFIP) —autenticación, numeración, cálculo de totales,
validación previa y QR— en una sola llamada. El certificado fiscal y la clave privada nunca salen
de tu propia infraestructura.

```ts
const arca = new Arca({ cuit, cert, key, env: "production" })

const factura = await arca.facturar({
  puntoVenta: 1,
  tipo: "FACTURA_B",
  receptor: { docTipo: "CUIT", docNro: "30712345678", condicionIva: "RESPONSABLE_INSCRIPTO" },
  items: [{ descripcion: "Servicio de consultoría", cantidad: 1, precioUnitario: 100000, alicuotaIva: 21 }],
})

factura.cae      // "75123456789012"
factura.numero   // 1234
factura.qr       // data URL del QR RG 4892
```

## Estado

**En desarrollo, sin release.** Todavía no hay código publicado ni paquete en npm — el ejemplo de
arriba es la API objetivo, no algo que hoy funcione. El nombre definitivo del paquete está sin
definir.

## Principios

- **DX brutal.** El caso común requiere el mínimo de información posible; el SDK deriva el resto.
- **Cero intermediarios.** La única red que toca el SDK es ARCA. Sin proxy, sin telemetría.
- **Validación previa.** Las reglas conocidas de ARCA se chequean localmente, con errores tipados
  que dicen qué campo corregir y por qué.
- **Confiabilidad de serie.** Cache del ticket, reintentos con backoff, idempotencia y separación
  estricta de entornos, sin código adicional.

## Requisitos

Node.js 20 o superior.

## Licencia

MIT
