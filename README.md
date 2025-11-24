
#### 1\. `printer-adapters.js` (Capa de Hardware)

Define una interfaz común y adaptadores específicos. El componente Vue nunca importa `EpsonAdapter` directamente, solo usa la interfaz.

```javascript
/**
 * CLASE BASE (INTERFAZ)
 * Define los métodos que TODAS las impresoras deben tener.
 * Si un adaptador no tiene esto, lanzará error.
 */
class PrinterInterface {
  constructor(config) {
    this.config = config;
  }

  async connect() { throw new Error("Método 'connect' no implementado"); }
  async printInvoice(orderData) { throw new Error("Método 'printInvoice' no implementado"); }
  async printZReport() { throw new Error("Método 'printZReport' no implementado"); }
}

/**
 * ADAPTADOR 1: EPSON (Hardware Real)
 * Implementa la lógica sucia de comandos ESC/POS
 */
class EpsonAdapter extends PrinterInterface {
  async connect() {
    console.log(`Conectando a puerto COM${this.config.port}...`);
    // Lógica real de serialport aquí
    return true;
  }

  async printInvoice(orderData) {
    // Transforma el objeto limpio 'orderData' a comandos hexadecimales
    const commands = [
      '0x1B', '0x40', // Init
      `TEXTO: ${orderData.total}`,
      '0x1D', '0x56', '0x42', '0x00' // Cut paper
    ];
    console.log("Enviando bytes a Epson:", commands);
    return { success: true, ticket_number: 12345 };
  }
}

/**
 * ADAPTADOR 2: MOCK (Para desarrollo/debugging)
 * Permite probar el flujo de venta sin tener la impresora conectada.
 */
class MockPrinterAdapter extends PrinterInterface {
  async connect() {
    console.log("⚠️ MOCK PRINTER: Conectado virtualmente");
    return true; // Siempre conecta éxito
  }

  async printInvoice(orderData) {
    console.log("⚠️ MOCK PRINTER: Imprimiendo factura...", JSON.stringify(orderData, null, 2));
    // Simula un retardo de hardware
    await new Promise(r => setTimeout(r, 1000)); 
    return { success: true, ticket_number: 99999 };
  }
}

/**
 * FACTORY
 * Decide qué adaptador entregar según la configuración
 */
class PrinterFactory {
  static getPrinter(type, config) {
    switch (type) {
      case 'epson': return new EpsonAdapter(config);
      case 'bixolon': return new BixolonAdapter(config); // Asumiendo que existe
      default: return new MockPrinterAdapter(config);
    }
  }
}

module.exports = { PrinterFactory };
```

-----

#### 2\. `odoo-service.js` (Capa de Backend)

Normaliza los datos. El frontend no sabe si está hablando con Odoo 12 o 16.

```javascript
const xmlrpc = require('xmlrpc'); // Asumiendo uso de librería xmlrpc

class OdooService {
  constructor(config) {
    this.url = config.url;
    this.db = config.db;
    this.version = config.version; // ej: 12, 14, 16
  }

  /**
   * Crea una orden de venta.
   * Normaliza la entrada para que coincida con la versión de Odoo.
   */
  async createOrder(cleanOrderData) {
    let payload = {};

    if (this.version <= 12) {
      // Odoo 12 usa una estructura específica
      payload = {
        partner_id: cleanOrderData.clientId,
        date_order: cleanOrderData.date,
        // ...otros campos legacy
      };
    } else {
      // Odoo 14/16 cambiaron nombres de campos o lógica
      payload = {
        partner_id: cleanOrderData.clientId,
        date_order: cleanOrderData.date,
        pos_reference: `POS/${cleanOrderData.id}`, // Campo nuevo en versiones recientes
      };
    }

    try {
      const result = await this._sendToRpc('pos.order', 'create', [payload]);
      return this._normalizeResponse(result);
    } catch (error) {
      console.error("Error en OdooService:", error);
      throw error;
    }
  }

  /**
   * Convierte cualquier respuesta extraña de Odoo en un formato estándar
   * que Vue pueda entender sin fallar.
   */
  _normalizeResponse(odooResult) {
    // Ejemplo: Odoo a veces devuelve IDs solos [123], a veces objetos {id: 123}
    if (Array.isArray(odooResult)) return { id: odooResult[0], status: 'ok' };
    return { id: odooResult, status: 'ok' };
  }

  async _sendToRpc(model, method, args) {
    // Lógica genérica de conexión XMLRPC
    return new Promise((resolve) => resolve([555])); // Mock return
  }
}

module.exports = OdooService;
```

-----

#### 3\. `electron-main.js` (Main Process)

Orquesta todo. El frontend (Vue) está "sordo y mudo", solo pide cosas aquí.

```javascript
const { app, ipcMain } = require('electron');
const { PrinterFactory } = require('./printer-adapters');
const OdooService = require('./odoo-service');

// Inicialización (podría venir de un archivo de config)
const printerConfig = { type: 'epson', port: 'COM3' }; 
// Cambia type a 'mock' para debuggear sin hardware
const myPrinter = PrinterFactory.getPrinter(printerConfig.type, printerConfig);

const odooConfig = { url: 'http://localhost:8069', db: 'mydb', version: 14 };
const myOdoo = new OdooService(odooConfig);

// ESCUCHAS DE EVENTOS (IPC)
// El frontend invoca esto, no llama al hardware directamente.

ipcMain.handle('pos:print-ticket', async (event, orderData) => {
  try {
    await myPrinter.connect();
    const result = await myPrinter.printInvoice(orderData);
    return { success: true, msg: 'Impreso correctamente', details: result };
  } catch (error) {
    // Loguear error en archivo local aquí
    return { success: false, msg: error.message };
  }
});

ipcMain.handle('pos:sync-odoo', async (event, orderData) => {
  try {
    const response = await myOdoo.createOrder(orderData);
    return { success: true, data: response };
  } catch (error) {
    return { success: false, error: error.message };
  }
});
```

-----

#### 4\. `PaymentComponent.vue` (Frontend)

Limpio y fácil de leer. Sin lógica de hardware ni de versiones.

```javascript
<script setup>
import { ref } from 'vue';

const loading = ref(false);
const statusMessage = ref('');

const procesarPago = async (ordenActual) => {
  loading.value = true;
  statusMessage.value = 'Procesando...';

  try {
    // 1. Enviar a Odoo (Agnóstico de la versión)
    // Usamos window.electronAPI (definido en preload.js)
    const odooResp = await window.electronAPI.syncOdoo(ordenActual);
    
    if (!odooResp.success) throw new Error('Fallo al sincronizar con Odoo');

    // 2. Imprimir (Agnóstico de la marca de impresora)
    const printResp = await window.electronAPI.printTicket({
      ...ordenActual,
      odooId: odooResp.data.id
    });

    if (!printResp.success) throw new Error('Error de impresora: ' + printResp.msg);

    statusMessage.value = '¡Venta Exitosa!';
    
  } catch (err) {
    statusMessage.value = `Error: ${err.message}`;
    console.error(err);
  } finally {
    loading.value = false;
  }
};
</script>

<template>
  <div class="checkout">
    <button @click="procesarPago(cart)" :disabled="loading">
      {{ loading ? 'Procesando...' : 'Cobrar e Imprimir' }}
    </button>
    <p>{{ statusMessage }}</p>
  </div>
</template>
```

### errores comunes

Este error es el clásico dolor de cabeza en **Electron + Vue 3**.

Ocurre porque estás intentando enviar datos desde el **Renderer (Vue)** al **Main Process (Node)** a través de IPC (`ipcRenderer.invoke` o `send`), y el objeto que envías contiene cosas que **no se pueden clonar** (Structured Clone Algorithm).

En tu caso, el culpable es casi seguro **el sistema de reactividad de Vue (Proxies)**.

Cuando usas `ref` o `reactive` en Vue 3, el objeto no es un objeto plano de JavaScript, es un **Proxy**. Electron intenta clonar ese Proxy para pasarlo al otro proceso y falla estrepitosamente.

Aquí tienes 3 formas de solucionarlo, de la más rápida a la más profesional:

### 1\. La solución rápida: El truco del JSON (Deep Copy)

Esta es la técnica "nuclear". Convierte tu objeto a texto y luego otra vez a objeto. Esto elimina proxies, funciones, y cualquier "basura" de Vue, dejando solo los datos puros.

```javascript
const enviarDatos = async () => {
  const misDatosReactivos = miVariableRef.value;

  // ❌ ESTO FALLA: Envía el Proxy de Vue
  // await window.electronAPI.guardar(misDatosReactivos);

  // ✅ ESTO FUNCIONA: "Limpia" el objeto
  const datosLimpios = JSON.parse(JSON.stringify(misDatosReactivos));
  await window.electronAPI.guardar(datosLimpios);
}
```

### 2\. La solución de Vue: `toRaw`

Vue tiene una función nativa para esto. `toRaw` devuelve el objeto original de JavaScript sin el envoltorio reactivo. Es más eficiente que el truco del JSON.

```javascript
import { toRaw } from 'vue';

const enviarDatos = async () => {
  // ✅ Usar toRaw extrae el objeto plano
  await window.electronAPI.guardar(toRaw(carrito.value));
}
```

**Ojo:** Si tienes objetos reactivos *anidados* muy profundamente, a veces `toRaw` solo "pela" la primera capa. Si sigue fallando, usa la opción 1 o la 3.

### 3\. La solución arquitectónica: DTO (Data Transfer Object)

Si estás enviando un objeto gigante (ej. toda la respuesta de Odoo) que tiene referencias circulares o mil propiedades que no necesitas en el backend, vas a tener este error siempre.

Lo mejor es crear un objeto nuevo **solo con lo que necesitas enviar**.

```javascript
// En tu componente Vue
const finalizarVenta = () => {
  // Supongamos que 'orden' tiene mil cosas de la UI, logs, etc.
  
  // ✅ Crea un "DTO" (objeto de transferencia) limpio
  const payloadParaBackend = {
    cliente_id: orden.cliente.id, // Solo el ID, no todo el objeto cliente
    lineas: orden.productos.map(p => ({
      id: p.id,
      qty: p.cantidad,
      price: p.precio
    })),
    total: orden.total
  };

  window.electronAPI.crearOrden(payloadParaBackend);
}
```

### Resumen de culpables habituales en este error:

Además de los Proxies de Vue, revisa que no estés enviando:

1.  **Funciones:** `ipcRenderer` no puede enviar funciones `() => {}`.
2.  **Elementos del DOM:** No puedes enviar un `div` o `event.target`.
3.  **Promesas:** No puedes enviar una `Promise`.
4.  **Referencias Circulares:** Objeto A apunta a B, y B apunta a A. `JSON.stringify` te avisará de esto lanzando un error diferente.

**Mi recomendación:** Usa **`JSON.parse(JSON.stringify(data))`** por ahora. Aunque es un poco menos eficiente, te garantiza 100% que lo que llega al Main Process es un objeto plano y seguro, lo cual te ahorrará horas de debugging en este momento.
