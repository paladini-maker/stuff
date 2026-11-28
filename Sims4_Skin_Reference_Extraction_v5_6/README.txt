Sims 4 — extracción de referencias de piel v5.6
=============================================

Extractor: 5.6.0
Raíz de instalación: D:\Program Files (x86)\Steam\steamapps\common\The Sims 4
Alcance del escaneo: all *.package recursively under installation root, excluding Mods/Saves/cache folders

Paquete fuente: ClientFullBuild0.package
Recursos CASP analizados: 7,069
CASP SkinDetail seleccionados: 8
CASP de cabeza seleccionados: 3
GEOM referenciados: 15
GEOM SimSkin: 12
GEOM Phong: 3
Recursos exportados: 773
Referencias resueltas fuera del paquete principal: 526
Referencias todavía no encontradas: 4
TONE activos indexados en Simulation*Build*: 218
TONE parseados: 218
Extensiones TONE opacas preservadas: 181
TONE fallidos: 0
Referencias lógicas TONE resueltas: 458/458
Codificaciones TONE encontradas: 497
Conflictos activo+tombstone: 50
Tombstones 0xFFE0 ignorados: 50

El extractor sigue TGIs exactos de CASP y de las tablas internas de GEOM.
Inspecciona índices de todos los .package bajo la raíz de instalación (excluye Mods, Saves y cachés).
Admite campos TGI constantes DBPF, offsets corto/largo y RefPack con validación de tamaños.
Las referencias TONE alternativas se resuelven por rol, sin marcar como faltante la codificación no utilizada.
Las extensiones TONE desconocidas se preservan sin inventar su significado.
No modifica los paquetes originales ni hace una prueba dentro del juego.
