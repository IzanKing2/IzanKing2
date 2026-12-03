<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=gradient&customColorList=6,11,20&height=220&section=header&text=Izan%20Carlo%20Celis&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full%20Stack%20Developer%20%C2%B7%20AI-Native%20Developer&descSize=18&descAlignY=60" alt="Izan Carlo Celis"/>

<img
  src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&duration=3000&pause=1000&color=00F7FF&center=true&vCenter=true&width=650&lines=Creador+de+Between+%E2%80%94+betweengame.com;Next.js+16+%7C+React+19+%7C+TypeScript+%7C+Supabase;Laravel+%7C+PHP+%7C+Java+%7C+Spring+Boot;Spec-Driven+Development+con+IA;Claude+Code+%7C+MCPs+%7C+Agent+Skills"
  alt="Typing SVG"
/>

<br/><br/>

<a href="https://betweengame.com"><img src="https://img.shields.io/badge/Between-betweengame.com-E0457B?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Between"/></a>
<a href="https://portafolio-izan.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/izan-celis-afonso-4a4a1036b/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:izanwork2@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/></a>

<br/>

<img src="https://img.shields.io/badge/disponible_para-colaborar-2ea44f?style=flat-square" alt="Disponible"/>
<img src="https://img.shields.io/badge/ubicaci%C3%B3n-Ag%C3%BCimes%2C_Canarias-555?style=flat-square" alt="Ubicación"/>
<img src="https://img.shields.io/badge/idiomas-ES_nativo_%C2%B7_EN_B1-555?style=flat-square" alt="Idiomas"/>

</div>

---

## 👨‍💻 Sobre mí

**Técnico Superior en DAW** y desarrollador Full Stack. Actualmente trabajo como **Desarrollador Web en la FULP** (Iniciativa de Empleo Juvenil), tras una beca Cataliza y 466 horas de FP Dual en Servibyte S.L. En paralelo he diseñado, construido y lanzado mi propio producto: **[Between](https://betweengame.com)**.

Me defino como **desarrollador AI-native**: no uso la IA para "generar código", la uso como parte de un proceso de ingeniería con especificaciones, decisiones documentadas, tests y revisión.

---

## ⭐ Proyecto estrella: [Between](https://betweengame.com)

<p>
  <a href="https://betweengame.com"><img src="https://img.shields.io/badge/estado-beta_cerrada_en_producci%C3%B3n-2ea44f?style=flat-square" alt="Estado"/></a>
  <img src="https://img.shields.io/badge/tests_unitarios-556-blue?style=flat-square" alt="Tests unitarios"/>
  <img src="https://img.shields.io/badge/tests_e2e-17-blue?style=flat-square" alt="Tests e2e"/>
  <img src="https://img.shields.io/badge/migraciones_SQL-125-blue?style=flat-square" alt="Migraciones"/>
  <img src="https://img.shields.io/badge/ADRs-6-blue?style=flat-square" alt="ADRs"/>
</p>

**Un juego privado y persistente para parejas**, instalable como PWA: retos, misiones diarias y semanales, minijuegos en tiempo real y a distancia, partidas asíncronas, recompensas, logros y rachas. Producto completo hecho por mí de punta a punta (especificación, diseño, código, despliegue, legal y marketing) y en **beta cerrada con usuarios reales**.

<details open>
<summary><b>Lo más interesante a nivel técnico</b></summary>
<br/>

- 🔒 **Privacidad y consentimiento como reglas estructurales**, no como avisos: cada pareja es un espacio aislado con **Row Level Security** en todas las tablas, y los límites de cada usuario se aplican en el motor de selección de contenido sin revelarse nunca a la otra persona.
- 🧠 **Lógica de negocio en PostgreSQL**: funciones `security definer`, triggers y tareas `pg_cron` para misiones, cofres semanales, economía de puntos, rachas y recordatorios.
- ⚡ **Tiempo real** entre los dos móviles con Supabase Realtime, más partidas "sin prisa" asíncronas.
- 🔔 **Web Push y email** mediante Edge Functions (Deno), con copy genérico en la pantalla de bloqueo y deduplicado.
- 🧩 **Motor de juego separado del contenido**: catálogo de retos por niveles de intensidad con esquema propio, sin texto hardcodeado en la lógica.
- 💳 **Planes opcionales con Stripe** (Checkout + Billing Portal) detrás de un único punto de control de acceso.
- ✅ **Calidad**: 556 tests unitarios (Vitest), 17 e2e (Playwright) y 16 scripts SQL que prueban RLS actuando como cada miembro de la pareja y como un extraño.
- ⚖️ **RGPD / LOPDGDD**: registro de tratamientos, evaluación de impacto (DPIA) y protocolo de brechas.

</details>

`Next.js 16` `React 19` `TypeScript` `Tailwind CSS 4` `shadcn/ui` `Supabase` `PostgreSQL` `RLS` `pg_cron` `Edge Functions` `Web Push` `PWA` `Stripe` `Vitest` `Playwright` `Vercel`

---

## 🤖 Desarrollo con IA

Construyo software con agentes de IA (sobre todo **Claude Code**) siguiendo un flujo de ingeniería, no de "prompt y copiar":

| | |
|---|---|
| 📐 **Spec-Driven Development** | Cada funcionalidad nace de una especificación: Between tiene una spec de producto de 100+ secciones, specs técnicas por servicio y **ADRs** para cada decisión transversal. La IA implementa contra la spec. |
| 🧰 **Agent Skills propias** | Skills específicas del dominio que el agente carga solo cuando las necesita: consentimiento y seguridad, aislamiento con RLS, sistema de diseño, notificaciones, coherencia con la spec, vídeos de marketing… |
| 🔌 **MCPs** | El agente trabaja conectado a Supabase (verificación en solo lectura), Vercel, el navegador y otras herramientas. |
| 📝 **Contexto de proyecto** | `CLAUDE.md` y memoria persistente con principios no negociables, comandos, flujo de despliegue y convenciones. |
| 🧪 **Verificación siempre** | Tests, typecheck, scripts SQL contra el stack local y comprobación en el navegador antes de dar algo por terminado. |

---

## 💼 Experiencia

### FULP — Desarrollador Web (Iniciativa de Empleo Juvenil)
`Diciembre 2026 – Presente`

Trabajo en proyectos de la fundación con **Laravel** y arquitectura de software, aplicando a diario spec-driven development y programación agéntica.

### Servibyte S.L. — Desarrollador Web (Beca Cataliza)
`Junio 2026 – Diciembre 2026`

**GestiCAB V4**: rediseño de una plataforma **multi-tenant** de inscripciones y control de aforo de eventos municipales.

- 🏗️ Erradiqué los *god controllers*: arquitectura desacoplada con **DTOs y servicios de dominio**.
- ⬆️ Migración de **PHP 7.4 → 8.3** y **Laravel 7 → 13** en seis pasos, con **189 tests en verde** y avisos de seguridad de dependencias **de 31 a 0**.
- 🔐 Bloqueos pesimistas para la concurrencia, **CSP con nonces**, **HSTS** y **RBAC** con 20+ middlewares.
- 🚀 CI/CD con GitHub Actions; nuevas funcionalidades como exportación a Excel y creación de plantillas.

`PHP` `Laravel` `Vue` `MySQL` `PHPUnit` `GitHub Actions` `Docker`

### Servibyte S.L. — Desarrollador Web en Prácticas (FP Dual)
`2025 – 2026 · 466 horas`

Desarrollo Full Stack de módulos para aplicaciones en producción, optimización de código heredado e integración de asistentes de IA en el flujo de entrega.

---

## 🚀 Otros proyectos

| Proyecto | Descripción | Stack |
|---|---|---|
| 🍽️ [**SaborSemanal**](https://github.com/IzanKing2/saborsemanal) | PWA de planificación semanal de comidas: recetas, alérgenos, porciones, lista de la compra y modo offline. RPC transaccionales, RLS y tests con pgTAP. | Next.js · Supabase · PostgreSQL · pgTAP |
| 🛒 [**GeekZone**](https://github.com/IzanKing2/geekzone-ecommerce) | E-commerce de coleccionables con carrito, panel de administración y API REST documentada. | Laravel · MySQL · Docker · JWT · Swagger |
| 📚 [**API REST Libros y Autores**](https://github.com/IzanKing2/API-REST-de-Libros-y-Autores) | Spring Security + JWT, validaciones, manejo global de excepciones y tests de integración. | Java · Spring Boot · MySQL · JUnit · Mockito |
| 🌐 [**Portfolio**](https://portafolio-izan.vercel.app/) | Portfolio bilingüe (ES/EN) pre-renderizado (SSG), con fichas técnicas por proyecto. | React · Vite · TypeScript |

---

## 🛠️ Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,vue,angular,supabase,postgres,mysql,sqlite&perline=10" alt="Frontend y datos"/>
<br/>
<img src="https://skillicons.dev/icons?i=php,laravel,java,spring,python,docker,githubactions,git,linux,vercel&perline=10" alt="Backend y DevOps"/>

<br/>

**Testing:** Vitest · Playwright · Testing Library · PHPUnit · pgTAP · JUnit · Mockito

</div>

---

## 📊 GitHub

<div align="center">

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=IzanKing2&theme=tokyonight" alt="Perfil"/>
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=IzanKing2&theme=tokyonight" alt="Estadísticas"/>
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=IzanKing2&theme=tokyonight" alt="Repos por lenguaje"/>
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=IzanKing2&theme=tokyonight" alt="Lenguajes más usados"/>

<img src="https://streak-stats.demolab.com?user=IzanKing2&theme=tokyonight&hide_border=true" alt="Racha"/>

</div>

---

## 🎓 Formación

- **Técnico Superior en Desarrollo de Aplicaciones Web (DAW)** · CIFP Villa de Agüimes · `2024 – 2026`
- **Bachillerato Tecnológico** · IES Playa de Arinaga · `2020 – 2022`

---

<div align="center">

### 📬 ¿Hablamos?
Si buscas a alguien que construya productos completos y con criterio de ingeniería, escríbeme por [LinkedIn](https://www.linkedin.com/in/izan-celis-afonso-4a4a1036b/) o a [izanwork2@gmail.com](mailto:izanwork2@gmail.com).

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer&animation=twinkling" alt=""/>

</div>
