# Guia de configuracion de cuentas — GitHub Sponsors, Ko-fi y Open Collective

Guia detallada para crear y gestionar todas las cuentas de financiamiento. Objetivo: **minimizar tasas** y **recibir todo via PayPal** (sin cuenta bancaria).

> 🌍 Idiomas: [English](../ACCOUNTS-SETUP.md) · [Español](ACCOUNTS-SETUP.md)

---

## Tabla de contenidos

1. [Estrategia general](#estrategia-general)
2. [GitHub Sponsors](#1-github-sponsors)
3. [Ko-fi](#2-ko-fi)
4. [Open Collective](#3-open-collective)
5. [Comparativa de tasas](#comparativa-de-tasas)
6. [Orden recomendado de configuracion](#orden-recomendado-de-configuracion)

---

## Estrategia general

### Tus restricciones
- ✅ Recibir todos los fondos via **PayPal** (sin cuenta bancaria).
- ✅ Pagar el **menor numero de tasas posible**.
- ✅ Sin servicios adicionales (solo donaciones/patrocinio).

### Hechos clave (a dic 2026)
- **GitHub Sponsors NO soporta PayPal** para pagos (desde 23 feb 2023). Los pagos van via Stripe Connect a una **cuenta bancaria**. Para recibir via PayPal, debes usar un **fiscal host** (ej. Open Source Collective) que te pague via PayPal.
- **Ko-fi soporta PayPal directamente** — los fondos llegan al instante a tu cuenta PayPal. Tasas: 0-5% Ko-fi + fees de PayPal (~3.49% + $0.49). Sin minimo de balance.
- **Open Collective** — si eres **payee** (recibiendo gastos), puedes recibir via PayPal. Si eres un **Collective** recaudando fondos, los pagos van a traves de tu fiscal host. Tasas de host 4-10% + fees de procesador.

### Estrategia recomendada para PayPal-only + minimas tasas

| Prioridad | Plataforma | Como recibir via PayPal | Tasas |
|---|---|---|---|
| 1 | **Ko-fi** (Free, solo tips) | Directo a PayPal | 0% Ko-fi + PayPal ~3.49%+$0.49 |
| 2 | **GitHub Sponsors** (via fiscal host Open Source Collective) | OSC te paga via PayPal | 0% GitHub + OSC 10% host fee + procesador |
| 3 | **Open Collective** (como Collective via OSC) | OSC te paga via PayPal | OSC 10% host fee + procesador |

> 💡 **Mejor combinacion para minimas tasas + PayPal**: Usa **Ko-fi** como principal (0% en tips, PayPal directo). Usa **GitHub Sponsors via Open Source Collective** como secundario (0% fee de GitHub, 10% host fee). Evita Open Collective como plataforma separada a menos que necesites transparencia/facturas.

---

## 1. GitHub Sponsors

### Que es
Programa de patrocinio nativo de GitHub. Los sponsors pueden apoyarte mensual o unica vez. Pagos via Stripe Connect (cuenta bancaria) o via fiscal host.

### Requisitos (a dic 2026)
- Cuenta de GitHub verificada (email confirmado).
- Vivir en una **region soportada** (ver regiones soportadas).
- Completar identidad fiscal (W-8/W-9 o equivalente).
- Elegir metodo de pago al registrarse: **Stripe Connect (cuenta bancaria)** o **fiscal host**. Solo se puede elegir al registrarse; cambiar despues requiere soporte de GitHub.

### Para recibir via PayPal (sin cuenta bancaria)
**No puedes** recibir directamente via PayPal. Debes usar un **fiscal host**:
1. Registrate en GitHub Sponsors → elige "Use a fiscal host".
2. Selecciona **Open Source Collective** (u otro host soportado).
3. Proporciona la URL de tu perfil en OSC.
4. OSC recibe fondos de GitHub Sponsors y te paga via PayPal.

### Tasas
- **Cuentas personales**: 0% fee de GitHub (100% del patrocinio te llega).
- **Cuentas de organizacion**: hasta 6% (3% procesamiento de tarjeta + 3% servicio GitHub). Ahorra 3% usando facturacion por invoice (min $5,000).
- **Fee de fiscal host**: OSC cobra 10% host fee sobre fondos entrantes.
- **Fees de procesador de pago**: fees de Stripe/PayPal aplican encima.

### Tiempos de pago
- Primer pago: **60 dias** despues del primer patrocinio (periodo de prueba).
- Luego: dentro de **30 dias** despues del cierre del mes.
- Stripe Connect: pagos el **dia 22** del mes (sin importar balance, aunque cross-border puede tener minimo).
- ACH/wire: tercer jueves, minimo **$100** de balance (se acumula si es menor).
- Pagos cross-border pueden tener monto minimo.

### Pasos de configuracion

1. **Crear perfil de GitHub Sponsors**
   - Ve a tu perfil de GitHub → **Sponsors** → "Set up GitHub Sponsors".
   - Elige tipo de cuenta: personal u organizacion.
   - Completa detalles del perfil (bio, metas, tiers).

2. **Elegir metodo de pago**
   - Selecciona "Use a fiscal host" (para PayPal).
   - Elige **Open Source Collective** del dropdown.
   - Ingresa la URL de tu perfil en OSC.

3. **Completar informacion fiscal**
   - Llena formulario W-8 (no-US) o W-9 (US).
   - Proporciona informacion financiera completa y precisa.

4. **Crear tiers**
   - Usa `github-sponsors/tiers.md` como base.
   - Define montos, perks y mensajes de agradecimiento.

5. **Publicar perfil**
   - Revisa y publica.

6. **Añadir FUNDING.yml a tu repo**
   - Copia `github-sponsors/FUNDING.yml` a `.github/FUNDING.yml`.
   - Reemplaza `{{GITHUB_USER}}`.

7. **Añadir snippet al README**
   - Añade `github-sponsors/README-snippet.md` al README de tu proyecto.

8. **Verificar**
   - Confirma que aparece el boton "Sponsor" en el repo.

### Gestion de pagos
- Ver: Perfil → Your sponsors → Dashboard → Payouts.
- Editar info de banco/fiscal host: solo via soporte de GitHub si usas fiscal host.
- Exportar recibos de pago como PDF (solo Stripe Connect).

### Notas importantes
- ⚠️ **No puedes cambiar** de Stripe Connect a fiscal host despues del registro (contacta soporte de GitHub).
- ⚠️ La info fiscal debe estar completa y precisa; info incorrecta puede retrasar o perder pagos.
- ⚠️ Primer pago tiene periodo de prueba de 60 dias.
- ⚠️ Pagos cross-border pueden tener montos minimos.

### Enlaces de cuenta
- Configuracion: https://github.com/sponsors
- Docs: https://docs.github.com/en/sponsors
- Regiones soportadas: https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/about-github-sponsors
- Fiscal hosts: https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/using-a-fiscal-host-to-receive-github-sponsors-payouts

---

## 2. Ko-fi

### Que es
Plataforma simple de donaciones/membresias. Los fondos van **directa e instantaneamente** a tu cuenta PayPal o Stripe. Sin minimo de balance, sin calendario de pagos.

### Requisitos (a dic 2026)
- Cuenta de Ko-fi (gratis de crear).
- Cuenta de PayPal o Stripe (se puede crear durante la configuracion).
- No se requiere verificacion fiscal para empezar (segun pais).

### Para recibir via PayPal
1. Crea cuenta de Ko-fi.
2. Ve a **Payment Settings** → conecta **PayPal**.
3. Tambien puedes conectar Stripe (opcional, para pagos con tarjeta).
4. Los fondos llegan al instante a tu cuenta PayPal.

### Tasas
- **Ko-fi Free (opt-out de Standard)**: 0% en tips unicos; 5% en membresias, tienda, comisiones.
- **Standard (default para nuevos creadores)**: 5% en todo.
- **Ko-fi Gold ($12/mes)**: 0% en todo.
- **Fees de procesador de pago**: PayPal ~3.49% + $0.49 (US); Stripe ~2.9% + $0.30.
- **Sin fees de pago, sin minimo, sin periodo de retencion** (Ko-fi nunca retiene tu dinero).

### Optimizacion de tasas para PayPal-only
- Para **tips unicos**: opt-out de Standard mode → 0% fee de Ko-fi. Solo fee de PayPal (~3.49% + $0.49).
- Para **membresias/tienda**: 5% Ko-fi + fee de PayPal. Considera Ko-fi Gold ($12/mes) si el volumen lo justifica.
- Configura la moneda de Ko-fi para que coincida con la moneda de PayPal para evitar fees de conversion.

### Pasos de configuracion

1. **Crear pagina de Ko-fi**
   - Ve a https://ko-fi.com → "Start a Page" o reclama tu pagina gratis.
   - Añade nombre, bio, foto de perfil.

2. **Conectar PayPal**
   - Ve a **Payment Settings** → "Connect PayPal".
   - Inicia sesion en PayPal y autoriza.
   - Opcionalmente conecta Stripe tambien.

3. **Configurar pagina**
   - Establece moneda (coincidir con moneda de PayPal).
   - Establece metafora de "cafe" o cambiala.
   - Configura mensajes de agradecimiento.

4. **Definir tiers/donaciones**
   - Tips unicos: establece montos sugeridos ($3, $5, $10).
   - Membresias (opcional): establece tiers mensuales.
   - Tienda/comisiones (opcional).

5. **Opt-out de Standard (para 0% en tips)**
   - Settings → Payment → desactiva "Get all of Ko-fi".
   - Esto elimina el 5% fee en tips pero pierdes funciones extra.

6. **Añadir a tu repo**
   - Copia `kofi/README-snippet.md` al README del proyecto.
   - Reemplaza `{{KOFI_URL}}`.
   - Añade badge de Ko-fi de `assets/badges/README.md`.

7. **Promocionar**
   - Comparte enlace de Ko-fi en redes sociales, README, etc.

### Gestion de pagos
- Los pagos llegan al instante a PayPal — no hay que solicitar pago.
- Ver historial de transacciones en el dashboard de PayPal.
- El dashboard de Ko-fi muestra supporters y mensajes.
- Reembolsos se gestionan via PayPal.

### Notas importantes
- ⚠️ PayPal puede poner fondos en espera hasta 21 dias para cuentas nuevas o actividad inusual.
- ⚠️ Los fondos en espera de PayPal aun permiten recibir pagos; solo se retrasa el acceso.
- ⚠️ Considera añadir Stripe como respaldo para acceso mas rapido mientras fondos de PayPal estan en espera.
- ⚠️ Fees de PayPal Checkout (3.49% + $0.49) son mas altos que Stripe (2.9% + $0.30) — pero prefieres PayPal, acepta el tradeoff.
- ⚠️ Pagos internacionales añaden 1.5% en ambos procesadores.

### Enlaces de cuenta
- Crear pagina: https://ko-fi.com
- Configuracion de pagos: https://ko-fi.com/manage/payments (despues de login)
- Tasas: https://ko-fi.com/pricing
- Ayuda: https://help.ko-fi.com

---

## 3. Open Collective

### Que es
Plataforma de financiamiento transparente. Los fondos se gestionan publicamente. Puedes ser un **Collective** (recaudando fondos) o un **payee** (recibiendo gastos). Pagos via fiscal host.

### Requisitos (a dic 2026)
- Cuenta de Open Collective (gratis).
- Si recaudas fondos como Collective: necesitas un **fiscal host** (ej. Open Source Collective) o tu propia entidad legal.
- Si recibes como payee: cuenta de PayPal (verificada) para pagos via PayPal.

### Para recibir via PayPal
Open Collective soporta PayPal de dos formas:

**A) Como payee recibiendo gastos:**
- Conecta tu cuenta de PayPal via flujo de autorizacion OAuth.
- Recibe info de identidad verificada de PayPal.
- Recibe pago via PayPal Payouts (por lotes, cada hora).

**B) Como Collective recibiendo contribuciones:**
- Los donantes pueden pagar via PayPal (si el fiscal host lo habilita).
- Los fondos van a la cuenta de PayPal del fiscal host.
- El fiscal host te paga (como payee) via PayPal.

### Tasas
- **Host fee**: fiscal host cobra 4-10% (OSC: 10%).
- **Fees de plataforma**: Open Collective ahora usa planes de suscripcion para Organizations (marzo 2026+):
  - Discover: $0/mes (hasta 1 Collective activo, 10 gastos/mes).
  - Basic: $60/mes (integraciones de procesador de pago incluyendo PayPal).
  - Pro: $320/mes (docs legales, sincronizacion bancaria, etc.).
- **Fees de procesador de pago**: fees de PayPal/Stripe/Wise (varian por metodo/moneda).
- **Platform tips**: tips opcionales y voluntarios de contribuyentes (pueden reemplazar fee de plataforma).

### Optimizacion de tasas para PayPal-only
- Usa **tier Discover ($0)** si tienes ≤1 Collective y ≤10 gastos/mes.
- Si necesitas pagos via PayPal, necesitas **tier Basic ($60/mes)** — esto añade integracion de pago via PayPal.
- Alternativamente, permanece en Discover y usa pagos manuales via PayPal (contacta al host).
- El host fee de OSC es fijo 10% — no hay forma de evitarlo si usas OSC.
- Para minimizar: usa Ko-fi/GitHub Sponsors como principal (tasas mas bajas), Open Collective solo si necesitas transparencia/facturas.

### Pasos de configuracion (como Collective via Open Source Collective)

1. **Crear cuenta de Open Collective**
   - Ve a https://opencollective.com → registrate.

2. **Crear un Collective**
   - Click "Create Collective" → completa nombre, descripcion, logo, enlaces.

3. **Elegir fiscal host**
   - Busca "Open Source Collective" → aplica para unirte.
   - OSC revisa y aprueba (puede tomar unos dias).
   - OSC cobra 10% host fee sobre fondos entrantes.

4. **Configurar PayPal (para recibir contribuciones)**
   - El fiscal host debe habilitar pagos via PayPal (contacta a OSC).
   - Como payee, conecta PayPal via flujo OAuth (Settings → Payout Methods → PayPal).

5. **Configurar tiers**
   - Backers: $5, $15, $50/mes.
   - Sponsors: $100, $250, $500+/mes.
   - Donaciones unicas: cualquier monto.

6. **Añadir a tu repo**
   - Copia `open-collective/README-snippet.md` al README del proyecto.
   - Reemplaza `{{OC_URL}}`.
   - Añade badge de Open Collective.

7. **Gestionar gastos/pagos**
   - Envía gastos (como payee) con PayPal como metodo de pago.
   - El fiscal host aprueba y paga via PayPal Payouts (por lotes, cada hora).
   - Rastrea via dashboard de PayPal Payouts (batch ID en timeline del gasto).

### Gestion de pagos via PayPal
- El payee conecta PayPal via OAuth (badge "Verified" mostrado).
- Metodos de pago legacy (unverified) aun funcionan pero pueden requerir reconexion.
- PayPal Payouts: procesamiento por lotes, cada hora.
- Fees: pagados por el collective (deducidos del balance).
- Limite: hasta $20,000 por gasto (con PayPal Payouts).
- El receptor tiene 30 dias para aceptar el pago si no tiene cuenta PayPal.

### Notas importantes
- ⚠️ **Collectives independientes** (sin fiscal host) deben usar Wise para pagos, no PayPal.
- ⚠️ PayPal Payouts requiere una cuenta PayPal Business con acceso a Payouts.
- ⚠️ El fiscal host debe tener balance suficiente en PayPal para pagar gastos.
- ⚠️ Fees de PayPal varian por pais y moneda — verifica la pagina de fees de PayPal para tu region.
- ⚠️ Suscripcion de plataforma (tier Basic $60/mes) necesaria para integracion de pago via PayPal.
- ⚠️ Tier Discover ($0) no incluye integraciones de procesador de pago.

### Enlaces de cuenta
- Crear cuenta: https://opencollective.com
- Docs: https://documentation.opencollective.com
- Precios: https://documentation.opencollective.com/why-open-collective/pricing
- Open Source Collective (fiscal host): https://opencollective.com/opensource
- Fees de OSC: https://docs.oscollective.org/welcome-and-introduction-to-osc/fees
- Docs de pago via PayPal: https://documentation.opencollective.com/fiscal-hosts/expense-payment/paying-expenses-with-paypal

---

## Comparativa de tasas

### Escenario: donacion de $10/mes, recibiendo via PayPal

| Plataforma | Fee Ko-fi | Host fee | Fee procesador (PayPal) | Fee total | Tu recibes |
|---|---|---|---|---|---|
| **Ko-fi (Free, tips)** | 0% | — | ~3.49%+$0.49 | ~$0.84 | ~$9.16 |
| **Ko-fi (Standard)** | 5% | — | ~3.49%+$0.49 | ~$1.34 | ~$8.66 |
| **GitHub Sponsors (personal, via OSC)** | 0% | 10% | ~3.49%+$0.49 | ~$1.84 | ~$8.16 |
| **GitHub Sponsors (org, via OSC)** | 6% | 10% | ~3.49%+$0.49 | ~$2.44 | ~$7.56 |
| **Open Collective (Discover, via OSC)** | 0%* | 10% | ~3.49%+$0.49 | ~$1.84 | ~$8.16 |
| **Open Collective (Basic $60/mes, via OSC)** | $60/mes | 10% | ~3.49%+$0.49 | $60+$1.84 | varia |

*Discover tier tiene 0% fee de plataforma pero sin integracion de pago via PayPal (solo manual).

### Recomendaciones de optimizacion de tasas

1. **Principal**: Ko-fi (Free, tips opt-out) → 0% Ko-fi + fee de PayPal. Tasas mas bajas, PayPal directo.
2. **Secundario**: GitHub Sponsors (personal, via OSC) → 0% GitHub + 10% host fee. Bueno para sponsors nativos de GitHub.
3. **Terciario**: Open Collective (solo si necesitas transparencia/facturas) → 10% host fee + suscripcion de plataforma.
4. **Evitar**: Cuentas de organizacion en GitHub Sponsors (6% fee) a menos que necesites funciones de org.
5. **Evitar**: Tier Basic de Open Collective ($60/mes) a menos que necesites integracion de pago via PayPal y tengas suficiente volumen.

### Minimizar fees de PayPal
- Configura la moneda de Ko-fi/Open Collective para que coincida con la moneda de PayPal → evitar fee de conversion del 1.5%.
- Para montos pequeños, el fee fijo de PayPal ($0.49) es proporcionalmente alto — considera incentivar donaciones mas grandes.
- Stripe tiene fees de procesador mas bajos (2.9%+$0.30) pero prefieres PayPal — acepta el tradeoff.

---

## Open Collective — Configuracion detallada para recibir pagos

### Como payee (recibiendo gastos via PayPal)

1. **Crear cuenta de Open Collective**
   - Ve a https://opencollective.com → registrate con email o GitHub.

2. **Conectar PayPal via OAuth**
   - Ve a tu perfil → **Settings** → **Payout Methods**.
   - Click **Add Payout Method** → selecciona **PayPal**.
   - Click **Connect with PayPal** → autoriza Open Collective.
   - Tu cuenta de PayPal debe estar **verificada** (identidad confirmada, email, cuenta bancaria vinculada a PayPal).
   - Despues de la conexion, aparece un badge **Verified** en tu metodo de pago.

3. **Completar verificacion de identidad**
   - Open Collective recibe tu nombre, email y pais de PayPal.
   - El pais puede mostrar "unknown" temporalmente (scope de PayPal pendiente) — se resolvera despues.

4. **Enviar gastos**
   - Ve a tu Collective → **Expenses** → **New Expense**.
   - Selecciona **PayPal** como metodo de pago.
   - Ingresa monto y descripcion.
   - Envia para aprobacion.

5. **El fiscal host aprueba y paga**
   - El fiscal host revisa y aprueba el gasto.
   - El pago se procesa via **PayPal Payouts** (por lotes, cada hora).
   - El Batch ID aparece en el timeline del gasto para reconciliacion.
   - El receptor tiene **30 dias** para aceptar el pago si no tiene cuenta PayPal.

6. **Rastrear pagos**
   - Verifica estado del gasto: Processing → Paid (o Error si fallo).
   - Revisa el dashboard de PayPal Payouts para detalles del lote.
   - Reconcilia usando el Batch ID.

### Como Collective (recaudando fondos via Open Source Collective)

1. **Crear Collective** (ver seccion 3 arriba).
2. **Aplicar a Open Source Collective** (fiscal host).
3. **Habilitar PayPal para contribuciones** (contacta a OSC para habilitar PayPal como metodo de pago).
4. **Configurar tiers** (Backers y Sponsors).
5. **Añadir snippet al README** y promocionar.

### Requisitos de pago via PayPal
- Cuenta PayPal **Business** con acceso a **Payouts** (solicitar via portal de desarrolladores de PayPal).
- El fiscal host debe tener balance suficiente en PayPal para pagar gastos.
- El payee debe tener cuenta PayPal verificada (identidad, email, banco/tarjeta vinculada).
- Metodos de pago legacy (unverified) aun funcionan pero pueden requerir reconexion.

### Suscripcion de plataforma Open Collective (marzo 2026+)
- **Discover**: $0/mes — hasta 1 Collective activo, 10 gastos pagados/mes. Sin integraciones de procesador de pago.
- **Basic**: $60/mes — incluye integraciones de pago via PayPal/Wise.
- **Pro**: $320/mes — docs legales, sincronizacion bancaria, fondos gestionados.
- Si necesitas pagos via PayPal, necesitas tier **Basic** ($60/mes) O usa pagos manuales via fiscal host.

---

## Configuracion para España

### GitHub Sponsors — Stripe Connect (cuenta bancaria)

Como estas en España y quieres usar una **cuenta bancaria** (en lugar de PayPal):

1. **Registrate en GitHub Sponsors** → elige **Stripe Connect** (no fiscal host).
2. **Onboarding de Stripe Connect (España)**:
   - Stripe soporta España. Necesitaras:
     - **IBAN** (numero de cuenta bancaria española, empezando por ES).
     - **NIF/NIE** — tu numero de identificacion fiscal español.
     - **Identificacion personal** (DNI/NIE/pasaporte).
     - **Direccion** en España.
   - El onboarding de Stripe Connect Express toma ~2 minutos.
   - Asegurate de que toda la info sea correcta antes de enviar (dificil de actualizar despues).

3. **Informacion fiscal (W-8/W-9)**
   - Como residente español (no-US), enviaras **Formulario W-8BEN** (Certificado de Status Extranjero del Beneficiario).
   - GitHub/Stripe te pediran durante la configuracion.
   - Puedes necesitar tu **NIF** y posiblemente un **TIN de US** (no siempre requerido para W-8BEN).
   - Consulta con un asesor fiscal español para la declaracion correcta de ingresos extranjeros.

4. **Pagos**
   - Primer pago: 60 dias despues del primer patrocinio.
   - Luego: dia 22 de cada mes (Stripe Connect) sin importar balance (cross-border puede tener minimo).
   - Los pagos van a tu cuenta bancaria española via transferencia SEPA (gratis, 1-2 dias habiles).
   - Moneda: USD convertido a EUR a la tasa de cambio de Stripe (puede aplicar pequeña comision).

5. **Consideraciones de IVA**
   - Los pagos de GitHub Sponsors son servicios B2B. Como residente español, puede que necesites:
     - Registrarte como **autonomo** o tener una empresa.
     - Emitir facturas por los servicios (GitHub actua como plataforma, no como tu cliente).
     - Declarar ingresos en tu **IRPF** (persona fisica) o **IS** (sociedades).
     - IVA: GitHub Sponsors es un servicio de US; puede aplicar inversion del sujeto pasivo. Consulta con tu asesor fiscal.
   - Guarda registros de todos los pagos para la declaracion de impuestos.

6. **Configuracion de Stripe Connect**
   - Inicia sesion en Stripe Dashboard → Settings → Payouts.
   - Establece calendario de pagos (diario/semanal/mensual) — default es automatico.
   - Verifica cuenta bancaria (micro-depositos o verificacion instantanea).
   - Habilita pagos SEPA (automatico para cuentas bancarias de la UE).

### Ko-fi — PayPal (España)

1. **Crear cuenta de Ko-fi** → conecta **PayPal**.
2. **Cuenta de PayPal España**:
   - Cuenta PayPal personal o Business (ambas funcionan).
   - Vincula una cuenta bancaria española o tarjeta a PayPal para retirar fondos.
   - Fees de PayPal para España: ~3.49% + €0.35 para domesticos; internacionales +1.5%.
3. **Retiros**: Transfiere de PayPal a tu cuenta bancaria española (gratis, 1-3 dias habiles; instantaneo con comision).
4. **Impuestos**: Igual que arriba — declara ingresos, emite facturas si eres autonomo.

### Open Collective — PayPal (España)

1. **Crear cuenta de Open Collective** → aplica a Open Source Collective.
2. **Conectar PayPal** via OAuth (cuenta PayPal verificada requerida).
3. **PayPal España**: mismos requisitos que arriba.
4. **Pagos**: via PayPal Payouts (por lotes, cada hora) a tu cuenta PayPal.
5. **Impuestos**: mismas consideraciones que arriba.

### Checklist fiscal español (autonomo / freelance)

- [ ] Registrarte como **autonomo** (RETA) si no lo estas ya.
- [ ] Obtener **NIF** (o NIE para extranjeros).
- [ ] Registrarte en **Hacienda** (AEAT) para actividad economica.
- [ ] Emitir **facturas** por todos los ingresos (incluso de plataformas).
- [ ] Declarar ingresos en **IRPF trimestral** (Modelo 130) y **IRPF anual** (Modelo 100).
- [ ] IVA: si aplica, presentar **Modelo 303** (trimestral) y **Modelo 390** (anual).
- [ ] Guardar todos los recibos de pago y estados de plataforma.
- [ ] Consultar con un **gestor/asesor fiscal** para configuracion adecuada.

### Recomendacion: gestor fiscal
Para un proyecto open source pequeño con donaciones, un gestor (asesor fiscal) cobra tipicamente €30-60/mes y gestiona todos los tramites. Altamente recomendado para evitar errores.

---

## Orden recomendado de configuracion

1. **Ko-fi** (mas facil, tasas mas bajas, PayPal directo) — configura primero.
2. **GitHub Sponsors** (via Open Source Collective) — configura segundo para sponsors nativos de GitHub.
3. **Open Collective** (solo si se necesita para transparencia/facturas) — configura tercero.
4. **Licencias** — elegir por proyecto antes de publicar.
5. **README + badges + graficas** — aplicar plantillas a cada repo.

### Checklist

- [ ] Crear cuenta de Ko-fi y conectar PayPal.
- [ ] Opt-out de Standard mode para 0% en tips.
- [ ] Configurar moneda de Ko-fi para coincidir con PayPal.
- [ ] Crear perfil de GitHub Sponsors con fiscal host (Open Source Collective).
- [ ] Completar info fiscal para GitHub Sponsors.
- [ ] Aplicar a Open Source Collective.
- [ ] Conectar PayPal via OAuth en Open Collective (si se usa).
- [ ] Añadir FUNDING.yml, snippets de README, badges a los repos.
- [ ] Probar con una pequeña donacion de un amigo.
- [ ] Promocionar en redes sociales/comunidad.

---

## Enlaces de cuenta (resumen)

| Plataforma | Crear cuenta | Docs | Tasas |
|---|---|---|---|
| GitHub Sponsors | https://github.com/sponsors | https://docs.github.com/en/sponsors | https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes |
| Ko-fi | https://ko-fi.com | https://help.ko-fi.com | https://ko-fi.com/pricing |
| Open Collective | https://opencollective.com | https://documentation.opencollective.com | https://documentation.opencollective.com/why-open-collective/pricing |
| Open Source Collective (fiscal host) | https://opencollective.com/opensource | https://docs.oscollective.org | https://docs.oscollective.org/welcome-and-introduction-to-osc/fees |
| PayPal | https://paypal.com | https://www.paypal.com/us/business/paypal-business-fees | Varia por pais |