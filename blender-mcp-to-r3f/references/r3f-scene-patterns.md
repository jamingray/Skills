# React Three Fiber Scene & Shader Patterns

## 1. Verified Package Stack & Local Draco Decoders

```json
{
  "dependencies": {
    "@react-three/drei": "^9.114.3",
    "@react-three/fiber": "^8.17.10",
    "@react-three/postprocessing": "^2.16.3",
    "gsap": "^3.12.5",
    "lucide-react": "^0.454.0",
    "n8ao": "^1.9.3",
    "postprocessing": "^6.36.3",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "three": "^0.169.0"
  }
}
```

Copy `node_modules/three/examples/jsm/libs/draco/gltf/*` to `public/draco/` and load models with `useGLTF('/models/scene.glb', '/draco/')` so decoding never depends on external CDNs.

## 2. GLTF Traversal: Mute Blender Lights, Override Glass, Boost Bloom

```tsx
gltf.scene.traverse((child) => {
  // CRITICAL: Blender KHR_lights_punctual exports Watts, which are ~100x too bright in Three.js
  if (child instanceof THREE.Light) {
    child.intensity = 0;
    child.visible = false;
    return;
  }

  if (!(child instanceof THREE.Mesh)) return;

  if (child.name === 'GLASS_RainWindow') {
    child.material = rainShaderMaterial;
    child.castShadow = false;
    child.receiveShadow = false;
    return;
  }

  if (child.name.startsWith('GLOW_') || child.name === 'ANIM_HologramRing') {
    const mats = Array.isArray(child.material) ? child.material : [child.material];
    mats.forEach((m) => {
      if (m instanceof THREE.MeshStandardMaterial) {
        m.toneMapped = false;
        m.emissiveIntensity = Math.max(m.emissiveIntensity || 1.0, 2.4);
      }
    });
    child.castShadow = false;
    child.receiveShadow = false;
  } else {
    const mats = Array.isArray(child.material) ? child.material : [child.material];
    mats.forEach((m) => {
      if (m instanceof THREE.MeshStandardMaterial && (m.alphaTest > 0 || m.transparent)) {
        // Preserve foliage/decal alpha cutouts without depth-sorting artifacts
        m.alphaTest = 0.4;
        m.side = THREE.DoubleSide;
        m.transparent = false;
      }
    });
    child.castShadow = true;
    child.receiveShadow = true;
  }
});
```

## 3. Selective Bloom, Contact Shadows, & Offline IBL

```tsx
<Canvas
  shadows
  dpr={[1, 2]}
  gl={{
    antialias: false,
    toneMapping: THREE.ACESFilmicToneMapping,
    toneMappingExposure: 1.08,
    powerPreference: 'high-performance',
  }}
>
  {/* Use procedural Lightformers so IBL works 100% offline */}
  <Environment resolution={256}>
    <Lightformer form="rect" intensity={1.8} color="#38bdf8" scale={[6, 4, 1]} position={[-5, 2, 0]} target={[0, 1, 0]} />
    <Lightformer form="circle" intensity={1.6} color="#fb923c" scale={3} position={[2, 4, 2]} target={[0, 0, 0]} />
  </Environment>

  <EffectComposer multisampling={4}>
    <N8AO aoRadius={0.45} intensity={1.8} distanceFalloff={0.8} halfRes />
    <Bloom mipmapBlur luminanceThreshold={1.1} intensity={0.6} radius={0.68} />
    <Vignette eskil={false} offset={0.22} darkness={0.55} />
  </EffectComposer>
</Canvas>
```

## 4. GSAP Camera Preset Transitions + OrbitControls

> **Note**: When computing `lookAt` quaternions for camera transitions, always use `new THREE.PerspectiveCamera()` (never `new THREE.Object3D()`, whose `lookAt` faces `+Z`, 180° reversed for cameras).

```tsx
useEffect(() => {
  const controls = controlsRef.current;
  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (isFirstMount.current || reducedMotion) {
    isFirstMount.current = false;
    camera.position.set(...preset.position);
    controls?.target.set(...preset.target);
    controls?.update();
    return;
  }
  gsap.killTweensOf(camera.position);
  gsap.to(camera.position, { x: preset.position[0], y: preset.position[1], z: preset.position[2], duration: 1.3, ease: 'power3.inOut' });
  if (controls) {
    gsap.killTweensOf(controls.target);
    gsap.to(controls.target, {
      x: preset.target[0], y: preset.target[1], z: preset.target[2],
      duration: 1.3, ease: 'power3.inOut',
      onUpdate: () => controls.update(),
    });
  }
}, [activePreset, camera]);
```

## 5. Dev Server Launch (Windows PowerShell)

Run Vite directly (`npx vite --host 127.0.0.1 --port 5173`) instead of `npm run dev -- --port 5173`, which can drop `--` and pass `5173` as the root path.
