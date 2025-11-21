# Práctica 9 | Informática Gráfica
### Shaders

**Autor:** Raúl Marrero Marichal    
**Enlace codesandbox:** https://codesandbox.io/p/sandbox/ig-practica-9-25ymvr   
**Enlace al vídeo:** https://youtu.be/f2QXjXiTjGY

# Desarrollo

En esta práctica se parte de la [Práctica 8](https://github.com/raulm1906/IG_P8_solarSystem2), modificando visualmente la representación de los bólidos sobre el planeta Tierra usando shaders para un mejor efecto visual.

El efecto visual consiste en reemplazar las esferas originales por indicadores circulares que aparecen y desaparecen a lo largo del tiempo con un efecto del pulso. Este efecto es independiente de la velocidad de simulación del sistema. Al ser un shader semitransparente, permite que dos indicadores cercanos se solapen creando un color más intenso donde coincidan. Este efecto se ve mejor en la parte oscura de la Tierra donde no hay luz solar.

# Explicación técnica

Para crear el shader, se ha hecho la función `getFireballMaterial()` en `fireball.js` que, como su nombre indica, devuelve el material usado para los mesh de los inicadores. Esto se hace así ya que se quiere tener control de los parámetros uniform del material desde el loop de animación presente en el archivo principal.

Como se explicó anteriormente, este `ShaderMaterial` dibuja un marcador circular animado. Se trata de un pulso radial (halo) que se anima en el tiempo y está recortado por una máscara circular con borde suavizado (feather). Este recorte es necesario para no provocar un efecto no deseado donde la animación se extiende más allá del tamaño del mesh y provoca que se vea como un cuadrado en lugar de el círculo deseado.

## Componentes principales

### Vertex shader

```glsl
varying vec2 vUv;

void main() {
    vUv = uv;
    gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
}
```

- **Propósito:** pasa las coordenadas UV del plano al fragment shader mediante vUv.
- **Notas:** es el vertex shader estándar para un PlaneGeometry con UVs en rango [0,1].

### Fragment shader

```glsl
uniform float uTime;
  uniform vec3  uColor;
  uniform float uIntensity;
  uniform float uPulseSpeed;
  uniform float uPulseWidth;

  varying vec2 vUv;

  void main() {
      // Centro del indicador (UV space)
      vec2 center = vec2(0.5, 0.5);
      
      // Distancia desde el centro
      float dist = distance(vUv, center);

      // Pulso animado
      float pulse = abs(sin(uTime * uPulseSpeed));

      // Genera un halo suavizado
      float halo = smoothstep(pulse, pulse - uPulseWidth, dist);

      // Inversión para tener el brillo en el centro
      float intensity = halo * uIntensity;

      vec3 color = uColor * intensity;

      float feather = 0.15;
      float circle = 0.5 - smoothstep(0.5 - feather, 0.5 + feather, dist);

      float finalIntensity = intensity * circle;
      vec3  finalColor = uColor * finalIntensity;

      gl_FragColor = vec4(finalColor, finalIntensity);
    }
```

1. Calcula la distancia `dist` en espacio UV desde el centro del sprite `vec2(0.5,0.5)`.

2. Calcula un pulso animado `pulse = abs(sin(uTime * uPulseSpeed))` que oscila entre 0 y 1.

3. Genera una máscara `halo` usando `smoothstep` para crear un borde suave alrededor del pulso.

4. Multiplica por `uIntensity` para obtener la `intensity` del color.

5. Aplica una máscara circular con feather para que el dibujo se limite a un círculo y no muestre el cuadrado del plano.

6. Salida final: `gl_FragColor = vec4(finalColor, finalIntensity)`.

### Uniforms

Originalmente se hicieron varios uniforms con intención de poder controlar múltiples parámetros, aunque finalmente únicamente se controla `uTime` desde el loop de animación

- `uTime` (float) default 0 - tiempo en segundos. Actualiza cada frame para animar el pulso: `fireballMaterial.uniforms.uTime.value = performance.now()/1000`.

- `uColor` (vec3) default `0xff9933` - color base del indicador.

- `uIntensity` (float) default `1` - multiplicador global del brillo. Afecta tanto color como alfa.

- `uPulseSpeed` (float) default `0.5` - velocidad del pulso.

- `uPulseWidth` (float) default `0.1` - grosor del halo / anchura de la transición del smoothstep.

## Detalles matemáticos y comportamiento visual

### Distancia radial
```glsl
vec2 center = vec2(0.5, 0.5);
float dist = distance(vUv, center);
```
- `dist` varía de `0.0` (centro) a `~0.707` (esquina del quad); el radio visual del círculo ideal es `0.5` en UV.

### Pulso
```glsl
float pulse = abs(sin(uTime * uPulseSpeed));
```
- `pulse` oscila suavemente entre 0 y 1.
- Se emplea para desplazar la transición del `smoothstep` y así mover el halo radialmente en el tiempo.

### Halo

```glsl
float halo = smoothstep(pulse, pulse - uPulseWidth, dist);
```
- `halo` será mayor donde `dist` esté dentro del rango `(pulse, pulse - uPulseWidth)` y produce una transición suave.

### Intensidad y color

```glsl
float intensity = halo * uIntensity;
vec3 color = uColor * intensity;
```

- `intensity` controla tanto la componente de color como el alfa (en tu implementación se usa `finalIntensity` como alfa).

### Máscara visual con feather

Evita que se vea el cuadrado del `THREE.PlaneGeometry` usado para el indicador.

```glsl
float feather = 0.15;
float circle = 0.5 - smoothstep(0.5 - feather, 0.5 + feather, dist);
```

- `circle` vale aproximadamente 0.5 dentro del radio visible y decae suavemente a 0 fuera del radio.
- `feather` controla la anchura del degradado del borde.

### Ajustes finales
```glsl
float finalIntensity = intensity * circle;
vec3 finalColor = uColor * finalIntensity;
```
- `finalIntensity` y `finalColor` se ajustan según la máscara visual.

## Créditos adicionales
- [Outer Wilds - Timber Hearth](https://youtu.be/SPa8bPqQfmo?si=mWU8BQ1_AWHjs6UY) - Música de fondo