# cosmic-osk en COSMIC

Categoría: Núcleo del escritorio

## Rol en COSMIC
Teclado virtual en pantalla.

## Relación con otros componentes
Se integra con entrada Wayland/text-input del compositor y la configuración de accesibilidad/teclado.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: `src/` y `justfile`.

Dificultad orientativa: ★★★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-osk` · Upstream: `pop-os/cosmic-osk`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
