# Proyecto — Curaduría de vinilos (Juan Daniel)

## Método "tripleta"
Al evaluar un vinilo se decide con **tres ejes**:
1. **Edición** (Discogs): qué prensado exacto es.
2. **Planta / mastering** (runout/deadwax, créditos): quién cortó y dónde se prensó.
3. **DR** (dr.loudness-war.info): rango dinámico.
   - **Fuente DR principal = `dr.loudness-war.info`** (lo que importa es la COBERTURA; es la más completa, ~170k).
   - **dyradb.com** = solo respaldo por **barcode** cuando loudness-war no tenga el disco; su cobertura es pobre (le faltan clásicos como Kind of Blue / Waltz for Debby). No usar como principal.
   - **lufs.to** = NO usar: mide LUFS (loudness percibido), no DR. Otra métrica, no comparable.

## Reglas permanentes
- **Mostrar la ficha/detalles ANTES de agregar** y pedir un "sí" explícito.
- **No asumas nada**: verificar por runout/deadwax/barcode/créditos.
- **"Deadwax manda"**: si el runout contradice la ficha, gana el runout.
- Compra solo desde **USA** (envío).
- Plantas top: QRP, RTI, Optimal, Pallas, Record Industry, SRC, PRS Hannover,
  Columbia (Terre Haute/Carrollton/Pitman/Santa Maria).
- **Descarte del usuario**: Rainbo, GZ Media, URP (salvo excepción que él apruebe).

## Perfil de gusto (Juan Daniel)
- Lanes: indie rock, electrónica, rap/hip-hop, y jazz.
- Jazz: le emocionan el **tenor soulful** (Stanley Turrentine, Ben Webster) y la
  **voz** (Sheila Jordan, Billie, Nina). Prefiere lo **melódico/soulful y con matices**.
- El **groove pesado de órgano/vibráfono a veces lo empalaga** — NO es anti-vibráfono
  (ama *Time for Tyner* con Hutcherson), es cuestión de mood. "Días de días".
  → No saturar de boogaloo-órgano; balancear con baladas/voz/tenor cálido.

## Carpetas Discogs (usuario `juanDanielCaro`)
- Audiófilos: 9636592
- Audiófilos Jazz: 9638958
- Audiófilos Electrónica: 9641811
- Autografiados: 9641630
- Uncategorized: 1

## Referencias (usar al evaluar discos)
- **Jazz** — `data/jazz-reference/`: **Penguin Core Collection** (canon esencial)
  y **Crown Albums** (favoritos de los críticos). Marcar si un disco es
  **Core 📚** y/o **Crown 👑**.
- **Rock/indie/electrónica/etc.** — `data/pitchfork-reference/`: listas de mejores
  álbumes de Pitchfork (indie all-time, por década 1960s–2020s, electrónica).
  Marcar si aparece y en qué puesto.
En ambos casos, cruzar contra su colección (Discogs `juanDanielCaro`) para
wishlists de canon faltante.
- **Equipos/HiFi** — `data/hifi-reference/`: links a Stereophile "Recommended
  Components – Loudspeakers" (2018–2026, primavera y otoño). Usar al buscar/comparar
  bocinas y equipo de audio. (Stereophile bloquea fetch; abrir en navegador.)

## Discogs — acceso SOLO autenticado (dic 2026)
⚠️ **Discogs cerró el acceso anónimo a su API** (las lecturas directas por `curl`
sin token dan 401/429). **TODO va por GitHub Actions**, que usan el secret
`DISCOGS_TOKEN` (sigue válido mientras los workflows corran OK).

**Para ORGANIZAR la colección (altas/bajas/movimientos):**
- `data/collection-import.txt` → altas (workflow `discogs-add`).
- `data/collection-remove.txt` → bajas (workflow `discogs-remove`).
- `data/folder-move.txt` → mover a carpeta (workflow `discogs-folder`, formato
  `# FOLDER: <nombre>` + `release_id instance_id`).

**Para LEER (buscar/ficha/tracklist), que antes hacía por curl:**
- `data/lookup-query.txt` (una query por línea) → workflow `discogs-lookup`
  busca + trae tracklist autenticado y lo escribe en `data/lookup-result.txt`.
- `discogs-folder-dump` vuelca el contenido de carpetas.

**Flujo:** escribir el archivo → commit → push (dispara el workflow) → esperar
run `completed` → `git pull --rebase` para leer el resultado commiteado.
Si una lectura da 401/429 por curl directo, NO reintentar así: usar el workflow.

**Si los workflows empiezan a fallar:** el token caducó → regenerar Personal
Access Token en discogs.com/Settings/Developers y actualizar el secret
`DISCOGS_TOKEN` en GitHub (nunca pegar el token en el chat).
