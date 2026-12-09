# Referencia: NeDO (Neural Deformable Optimizer)

Guardado 2026-12-09 a pedido de José (vía Monkey; link compartido el 2026-12-08).
Estado: **referencia, no probado**.

- Código: https://github.com/zhojyu/nedo
- Página: https://zhoujingyu.com/nedo/
- Paper: https://zhoujingyu.com/nedo.pdf
- Autores: Dalian University of Technology + NVIDIA. Licencia Apache 2.0.

## Qué es (según los autores, sin verificar)

Solver neuronal iterativo para telas y cuerpos blandos.

- ~110 mil parámetros; checkpoint incluido en el repo.
- Entrenamiento sin supervisión: la pérdida es la energía física (potencial
  incremental de Euler implícito).
- 48 min de entrenamiento en una RTX 4090, ~9-10 GB de VRAM.
- Generaliza sin reentrenar a varias capas de tela, volúmenes blandos y un
  brazo Franka doblando una remera; sin interpenetraciones.
- Código oficial probado sólo en Linux + NVIDIA (CUDA 12).

## Viabilidad en esta Mac (Apple Silicon, 16 GB) — por evaluar

- El código oficial depende de CUDA: no corre tal cual en Mac.
- Inferencia: con ~110k parámetros el modelo en sí es trivial en memoria; el
  costo real está en el solver/mallado, no en los pesos.
- La página menciona ports de la comunidad a WebGPU/Three.js y a Rust + Vulkan
  (Vulkan en Mac vía MoltenVK). Ninguno probado por nosotros.
- Si se prueba algo: de a una cosa (primero el port WebGPU en el navegador,
  que no requiere instalar nada), y anotar el resultado acá.

No es un LLM: no entra en `rankings/` ni en el cascade del router.
