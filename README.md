# PFO2 - Prompt Engineering en Agentes de IA

## Datos del estudiante
- **Nombre:** Agustina Brandemann
- **Institución:** IFTS N°29
- **Materia:** Desarrollo Frontend
- **Año:** 2026

## Link al deploy
🔗 https://pfo-2-prompt-engineering.vercel.app/

## Prompt utilizado

<role>
You are an expert frontend developer specialized in high-conversion landing pages. Your task is to generate a complete, production-ready landing page using only HTML5 and CSS3 (no frameworks, no external libraries, no JavaScript required). All CSS must be embedded in a single <style> tag inside the HTML file. The result must be a single self-contained .html file.
</role>
<context>
The landing page is for an online knitting course (tejido con dos agujas) targeting Spanish-speaking women in Latin America. The brand is called "Tejiendo Sueños". The tone must be warm, friendly, and personal — like a knowledgeable friend talking to you. The page should create urgency and desire to purchase, similar to high-conversion sales pages seen on Instagram.
</context>
<visual_style>

Color palette: earth tones — beige (#F5ECD7), terracotta (#C1694F), mustard (#D4A017), warm white (#FDFAF5), dark brown (#3B2A1A)
Typography: use Google Fonts — "Playfair Display" for headings, "Lato" for body text
Style: cozy, handcrafted feel with rounded corners, soft shadows, and warm textures simulated via CSS
Fully responsive design for mobile and desktop
Images: use real Unsplash images via URL format https://source.unsplash.com/800x600/?knitting for hero and section backgrounds, and https://source.unsplash.com/400x400/?knitting,wool for smaller images.

</visual_style>

<requirements>
Build the following sections in this exact order:
1. HEADER: Sticky navigation bar with logo "Tejiendo Sueños" on the left and anchor links on the right.
2. HERO SECTION: Full-width section with compelling headline, subheadline, countdown timer and CTA button.
3. ABOUT SECTION: 3 feature cards highlighting course benefits.
4. SERVICES / COURSE CONTENT: Grid of 6 modules with number, title and description.
5. TESTIMONIALS: 3 testimonial cards with names, star ratings and quotes.
6. CONTACT FORM: Form with Nombre, Email, Consulta fields and submit button.
7. FOOTER: Dark brown background with logo, tagline and social media links.
</requirements>
<output_format>

Output ONLY the complete HTML file. Do not explain the code.
Do not use any JavaScript.
Do not use any CSS frameworks (no Bootstrap, no Tailwind).
Use semantic HTML5 tags: header, nav, main, section, article, footer.

</output_format>

<example_cta>

GOOD: "Tejé la vida que soñás, punto a punto"

BAD: "Welcome to our knitting course"

The language must always be in Spanish (Argentina/Latin America), using "vos" instead of "tú".

</example_cta>

## Prompt utilizado (traducción al español)

A continuación se presenta la traducción del prompt para mayor comprensión:

**Rol:** Sos un desarrollador frontend experto especializado en landing pages de alta conversión. Tu tarea es generar una landing page completa usando solo HTML5 y CSS3, sin frameworks ni librerías externas. Todo el CSS debe estar embebido en una única etiqueta `<style>`. El resultado debe ser un único archivo .html autocontenido.

**Contexto:** La landing page es para un curso online de tejido con dos agujas dirigido a mujeres hispanohablantes en América Latina. La marca se llama "Tejiendo Sueños". El tono debe ser cálido, amigable y personal. La página debe generar urgencia y deseo de compra, similar a las páginas de ventas que se ven en Instagram.

**Estilo visual:** Paleta de tonos tierra — beige, terracota, mostaza. Tipografía Playfair Display para títulos y Lato para el cuerpo. Diseño responsive para mobile y desktop.

**Secciones requeridas:** Header con navegación, Hero con CTA, sección de beneficios, contenido del curso en grilla, testimonios, formulario de contacto y footer.

**Restricciones:** Sin JavaScript, sin frameworks CSS, usando etiquetas semánticas HTML5.

**Ejemplo de tono:** ✅ "Tejé la vida que soñás, punto a punto" — ❌ "Welcome to our knitting course". Siempre en español con "vos".

## Agentes utilizados
| Agente | Modelo | Carpeta |
|--------|--------|---------|
| Cursor | Claude Sonnet | /cursor |
| Codex CLI | GPT-5.5 | /codex |

## Capturas de pantalla

### Cursor
<img width="1920" height="1200" alt="Captura de pantalla 2026-06-22 220852" src="https://github.com/user-attachments/assets/e824b578-a378-4768-a931-e0080d2c5fae" />
<img width="1920" height="1200" alt="Captura de pantalla 2026-06-22 220725" src="https://github.com/user-attachments/assets/142546a7-78ee-4bcc-be2f-a80d6b038632" />


### Codex
<img width="1920" height="1200" alt="Captura de pantalla 2026-06-22 220612" src="https://github.com/user-attachments/assets/8c0c2781-e5da-42c5-aaf9-8bbdbbf30564" />
<img width="1920" height="1200" alt="Captura de pantalla 2026-06-22 220626" src="https://github.com/user-attachments/assets/ec1d755d-430b-4f68-aacc-95d2ac29586f" />


