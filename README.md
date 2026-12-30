<h1>
  <img src="logo-round.png" width="48" align="absmiddle" alt="TV Portugal" />
  TV Portugal
</h1>

🇵🇹 [Português](#pt) | 🇪🇸 [Español](#es)

---

<a id="pt"></a>
## 🇵🇹 Português

Reprodutor de TV e Rádio em direto (Portugal e Espanha) para **Android, Android TV e Fire TV (Fire OS)** — um único APK compatível com telemóvel, tablet e televisão (**Android 7.1 ou superior**).

> **Compatibilidade Fire TV:** compatível com dispositivos Fire TV baseados em **Fire OS (Android)**. **Não** é compatível com modelos com **Vega OS** (Linux), que não suportam ficheiros `.apk`.

> **Nota:** Este repositório publica apenas versões compiladas (**APK**) para uso pessoal e não comercial.

### Principais características

- **TV, Música e Rádios de Portugal e Espanha** com interface escura minimalista adaptada a qualquer ecrã (telemóvel vertical/horizontal, tablet e TV).
- **Guia EPG integrado** com programação atual, seguinte e barra de progresso em direto (ajustada automaticamente ao fuso horário do dispositivo).
- **Controlo total da reprodução e da imagem:** zapping direto com teclado numérico (`0–9`), retrocesso/avanço de **`±5 s`** em TV e Música (com buffer local de 60 s e barra temporal acelerada em TV/Fire TV para canais com DVR), ordenação manual de **★ Favoritos**, opção para ocultar/restaurar canais, **formato de imagem** (incluindo *Ajustar sem bordas*), seleção de **faixas de áudio e legendas** e **janela flutuante (Picture-in-Picture / PiP)** em telemóvel e tablet.
- **Modo Rádio em segundo plano** com controlos (`⏮ · ⏸/▶ · ⏭`) no ecrã de bloqueio, painel de notificações e auscultadores Bluetooth.
- **Suporte integrado de WireGuard (`.conf`):** túnel exclusivo para a aplicação (*split-tunneling*) com até **4 perfis** (Principal e Reserva para Portugal `PT-1`/`PT-2` e Espanha `ES-1`/`ES-2`), gestão automática por país e importação local ou via Wi-Fi (código QR).
- **Atualizações integradas na aplicação:** deteção automática de novas versões e instalação direta em **Definições → Procurar atualizações**.
- **Multilíngua:** Português, Español, English, Français, Deutsch e Italiano.

### Instalação

1. Acede à secção **Releases** deste repositório e transfere o ficheiro `.apk` mais recente.
2. Abre-o no teu dispositivo. Na primeira vez, o Android irá pedir para ativar **«Instalar aplicações de fontes desconhecidas»** (ou *Apps de fontes desconhecidas* no Fire TV / Android TV).
3. Instala a aplicação e abre-a. Nas versões seguintes, podes atualizar diretamente a partir da própria aplicação.

**Dica para Android TV / Fire TV:** podes transferir o APK diretamente com a app *Downloader* introduzindo a ligação do *release*, ou enviá-lo a partir do teu telemóvel com *Send Files to TV*.

### Controlos básicos

| Ação | Comando de TV | Telemóvel / Tablet |
| :--- | :--- | :--- |
| Mostrar / ocultar controlos e barra superior | — | Toque simples no ecrã |
| Abrir lista de canais | `OK` ou `←` | Tocar no ecrã e premir **Canais** |
| Mudar de canal (zapping) | `▲` / `▼`, `CH+` / `CH-` ou números `0–9` | Deslizar esquerda / direita |
| Salto rápido na lista (`±15`) | `⏪` / `⏩`, `CH+` / `CH-` ou `Page Up` / `Page Down` (com a lista aberta) | Deslizar na lista |
| Controlos de reprodução (`↺ 5` · `⏸/▶` · `↻ 5` / barra DVR acelerada) | Teclas multimédia (`⏯`, `⏪`, `⏩` — manter premido para acelerar) ou **Definições → Controlos de reprodução** (`◀`/`▶` na barra) | Controlos táteis em TV/Música (`↺ 5 · ⏸/▶ · ↻ 5`), **duplo toque** à esquerda/direita (`±5 s` acumulável) e cartão de Rádio (`⏮ · ⏸/▶ · ⏭`) |
| Abrir guia EPG | `→` ou botão `GUIDE` / `INFO` | Botão **EPG** |
| Abrir Definições | `OK` longo (ecrã inteiro), `MENU` / `SETTINGS` ou botão `⚙` | Botão `⚙` |
| Selecionar grupo de canais | `MENU` / `SETTINGS` (com a lista aberta) | Seletor de grupos no topo da lista |
| Favoritos, ordenar ou ocultar canal | `OK` longo sobre um canal na lista | Toque longo sobre um canal na lista |

### Configuração de VPN (opcional)

- Para ver canais em aberto do teu país não precisas de configurar nada.
- Se quiseres aceder a canais com restrição geográfica (por exemplo, canais portugueses fora de Portugal ou espanhóis fora de Espanha), podes importar os teus próprios ficheiros **WireGuard (`.conf`)** em **Definições → Adicionar / gerir VPN (.conf)**.
- Suporta servidor **Principal** e de **Reserva** para Portugal (`PT-1` / `PT-2`) e para Espanha (`ES-1` / `ES-2`), com mudança rápida em Definições, desligamento automático da VPN de Portugal ao mudar para Espanha e **Modo VPN Espanha** (*Automática apenas com geobloqueio*, *Sempre ativa* ou *Desativada*).
- Em televisões sem seletor de ficheiros, usa a opção **Carregar .conf por Wi-Fi** e lê o código QR com o teu telemóvel ligado à mesma rede.
- **Privacidade:** o APK não inclui configurações nem servidores VPN próprios. Qualquer ficheiro `.conf` que importes fica guardado apenas na memória privada do teu dispositivo.

### Aviso legal

Esta aplicação é exclusivamente um reprodutor multimédia de uso pessoal. **Não aloja, retransmite nem distribui conteúdo audiovisual próprio**; limita-se a reproduzir ligações públicas mantidas por fontes externas da comunidade e não tem qualquer afiliação com os canais ou emissoras listados. A disponibilidade de cada emissão depende dessas fontes externas.

A utilização deste software rege-se pelos termos incluídos no ficheiro [`LICENSE`](LICENSE).

### Licenças de terceiros

O APK inclui bibliotecas de código aberto de terceiros sob as respetivas licenças:

- **AndroidX Media3 / ExoPlayer** — Apache License 2.0
- **WireGuard Android Tunnel** — Apache License 2.0
- **OkHttp** — Apache License 2.0
- **Glide** — BSD / MIT / Apache License 2.0
- **AndroidSVG** — Apache License 2.0
- **ZXing** — Apache License 2.0

---

<a id="es"></a>
## 🇪🇸 Español

Reproductor de TV y Radio en directo (Portugal y España) para **Android, Android TV y Fire TV (Fire OS)** — un único APK compatible con móvil, tablet y televisor (**Android 7.1 o superior**).

> **Compatibilidad Fire TV:** compatible con dispositivos Fire TV basados en **Fire OS (Android)**. **No** es compatible con modelos con **Vega OS** (Linux), que no admiten archivos `.apk`.

> **Nota:** Este repositorio publica únicamente versiones compiladas (**APK**) para uso personal y no comercial.

### Características principales

- **TV, Música y Radios de Portugal y España** con interfaz oscura minimalista adaptada a cualquier pantalla (móvil vertical/horizontal, tablet y TV).
- **Guía EPG integrada** con programación actual, siguiente y barra de progreso en directo (ajustada automáticamente a la zona horaria del dispositivo).
- **Control total de la reproducción y la imagen:** zapping directo con teclado numérico (`0–9`), retroceso/avance de **`±5 s`** en TV y Música (con búfer local de 60 s y barra temporal acelerada en TV/Fire TV para canales con DVR), orden manual de **★ Favoritos**, opción para ocultar/restaurar canales, **relación de aspecto** (incluido *Ajustar sin bordes*), selección de **pistas de audio y subtítulos** y **ventana flotante (Picture-in-Picture / PiP)** en móvil y tablet.
- **Modo Radio en segundo plano** con controles (`⏮ · ⏸/▶ · ⏭`) en la pantalla de bloqueo, panel de notificaciones y auriculares Bluetooth.
- **Soporte integrado de WireGuard (`.conf`):** túnel exclusivo para la aplicación (*split-tunneling*) con hasta **4 perfiles** (Principal y Respaldo para Portugal `PT-1`/`PT-2` y España `ES-1`/`ES-2`), gestión automática por país e importación local o vía Wi-Fi (código QR).
- **Actualizaciones integradas en la app:** detección automática de nuevas versiones e instalación directa desde **Ajustes → Buscar actualizaciones**.
- **Multilenguaje:** Português, Español, English, Français, Deutsch e Italiano.

### Instalación

1. Ve a la sección **Releases** de este repositorio y descarga el archivo `.apk` más reciente.
2. Ábrelo en tu dispositivo. La primera vez, Android te pedirá activar **«Instalar aplicaciones de orígenes desconocidos»** (o *Apps de fuentes desconocidas* en Fire TV / Android TV).
3. Instala la aplicación y ábrela. En futuras versiones podrás actualizar directamente desde dentro de la app.

**Consejo para Android TV / Fire TV:** puedes descargar el APK directamente con la app *Downloader* introduciendo el enlace del *release*, o enviarlo desde tu móvil con *Send Files to TV*.

### Controles básicos

| Acción | Mando de TV | Móvil / Tablet |
| :--- | :--- | :--- |
| Mostrar / ocultar controles y barra superior | — | Toque simple en la pantalla |
| Abrir lista de canales | `OK` o `←` | Tocar la pantalla y pulsar **Canales** |
| Cambiar de canal (zapping) | `▲` / `▼`, `CH+` / `CH-` o números `0–9` | Deslizar izquierda / derecha |
| Salto rápido en la lista (`±15`) | `⏪` / `⏩`, `CH+` / `CH-` o `Page Up` / `Page Down` (con la lista abierta) | Desplazar la lista |
| Controles de reproducción (`↺ 5` · `⏸/▶` · `↻ 5` / barra DVR acelerada) | Botones multimedia (`⏯`, `⏪`, `⏩` — mantener pulsado para acelerar) o **Ajustes → Controles de reproducción** (`◀`/`▶` en la barra) | Controles táctiles en TV/Música (`↺ 5 · ⏸/▶ · ↻ 5`), **doble toque** a izquierda/derecha (`±5 s` acumulable) y tarjeta de Radio (`⏮ · ⏸/▶ · ⏭`) |
| Abrir guía EPG | `→` o botón `GUIDE` / `INFO` | Botón **EPG** |
| Abrir Ajustes | `OK` largo (pantalla completa), `MENU` / `SETTINGS` o botón `⚙` | Botón `⚙` |
| Seleccionar grupo de canales | `MENU` / `SETTINGS` (con la lista abierta) | Selector de grupos en la parte superior de la lista |
| Favoritos, ordenar u ocultar canal | `OK` largo sobre un canal en la lista | Toque largo sobre un canal en la lista |

### Configuración de VPN (opcional)

- Para ver canales en abierto de tu país no necesitas configurar nada.
- Si deseas acceder a canales con restricción geográfica (por ejemplo, canales portugueses desde fuera de Portugal o españoles desde fuera de España), puedes importar tus propios archivos **WireGuard (`.conf`)** desde **Ajustes → Añadir / gestionar VPN (.conf)**.
- Admite servidor **Principal** y de **Respaldo** para Portugal (`PT-1` / `PT-2`) y para España (`ES-1` / `ES-2`), con cambio rápido en Ajustes, apagado automático de la VPN de Portugal al pasar a España y **Modo VPN España** (*Automática solo si hay geobloqueo*, *Siempre activa* o *Desactivada*).
- En televisores sin selector de archivos, usa la opción **Cargar .conf por Wi-Fi** y escanea el código QR con tu móvil conectado a la misma red.
- **Privacidad:** el APK no incluye configuraciones ni servidores VPN propios. Cualquier archivo `.conf` que importes se almacena únicamente en la memoria privada de tu dispositivo.

### Aviso legal

Esta aplicación es exclusivamente un reproductor multimedia de uso personal. **No aloja, retransmite ni distribuye contenido audiovisual propio**; se limita a reproducir enlaces públicos mantenidos por fuentes externas de la comunidad y no tiene afiliación alguna con las cadenas o emisoras listadas. La disponibilidad de cada emisión depende de dichas fuentes externas.

El uso de este software se rige por los términos incluidos en el archivo [`LICENSE`](LICENSE).

### Licencias de terceros

El APK incluye bibliotecas de código abierto de terceros bajo sus respectivas licencias:

- **AndroidX Media3 / ExoPlayer** — Apache License 2.0
- **WireGuard Android Tunnel** — Apache License 2.0
- **OkHttp** — Apache License 2.0
- **Glide** — BSD / MIT / Apache License 2.0
- **AndroidSVG** — Apache License 2.0
- **ZXing** — Apache License 2.0
