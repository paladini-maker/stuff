Sims 4 — extracción de referencias de piel v5.4
=============================================

Extractor: 5.4.0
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
Referencias todavía no encontradas: 423
TONE activos indexados en Simulation*Build*: 218
TONE parseados (completos o parciales): 218
TONE parciales / fallidos: 181 / 0
Referencias TONE resueltas: 497/916
Tombstones 0xFFE0 ignorados: 50
Referencias con activo + tombstone en distintos paquetes: 50

El extractor sigue TGIs exactos de CASP y de las tablas internas de GEOM.
Inspecciona índices de todos los .package bajo la raíz de instalación (excluye Mods, Saves y cachés); tolera paquetes DBPF vacíos y offsets corto/largo.
Las compresiones DBPF 0xFFFE/0xFFFF solo se decodifican si la firma RefPack coincide.
Los TGIs activos y eliminados simultáneamente se listan como conflictos de precedencia.
No modifica los paquetes originales ni hace una prueba dentro del juego.
