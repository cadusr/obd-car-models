# obd-car-models

Banco de modelos 3D do app OBD. O app lê `catalog.json`, encontra o modelo do carro
conectado (campo `match`, comparado com marca/modelo/nome em minúsculas), mostra o
tamanho e baixa o `.glb` de `https://raw.githubusercontent.com/cadusr/obd-car-models/main/<file>`.

## Adicionar um carro
1. Comprimir: `npx @gltf-transform/cli optimize original.glb models/<id>.glb --compress draco --texture-compress false`
2. Calcular tamanho e SHA-256 (`Get-FileHash -Algorithm SHA256`).
3. Acrescentar a entrada em `catalog.json` (`bodyType`: 0 hatch, 1 sedan, 2 SUV, 3 picape).
