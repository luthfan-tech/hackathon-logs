# 04 — One Who Codes 2026 - A Portfolio Challenge: lutfan-portfolio

## Event Details

- **Event:** One Who Codes 2026 - A Portfolio Challenge
- **Organizer:** Acadable (via Unstop)
- **Participant:** Lutfan Mohammed Asif — Dr. T. Thimmaiah Institute of Technology (DTTIT), Karnataka
- **Project Repository:** [https://github.com/luthfan-tech/lutfan-portfolio](https://github.com/luthfan-tech/lutfan-portfolio)
- **Live Links (from project README):** [https://lutfan.isonewho.codes/a/unstop](https://lutfan.isonewho.codes/a/unstop) • [https://lutfan-portfolio.vercel.app](https://lutfan-portfolio.vercel.app)

---

## What Was Built

**lutfan-portfolio** is an interactive 3D spatial developer portfolio built with Next.js, Three.js, React Three Fiber, and GSAP, with a 2D fallback layer when WebGL is unavailable.

- **3D Scene & Procedural Models (`src/components/hero/`, `src/components/computer/`):** Procedural voxel hero typography (`VoxelTypography.tsx`), interactive retro CRT computer model (`Computer.tsx`, `ComputerScene.tsx`), floating tech artifacts, and WebGL error boundary + 2D fallbacks (`Hero2DFallback.tsx`, `Computer2DFallback.tsx`).
- **Interactive Shell & Portfolio Views (`src/components/`):** Editorial archive, work showcase, about section, ambient/foley Web Audio controls (`AmbientPlayer.tsx`, `Foley.tsx`), custom cursor (`CustomCursor.tsx`), and an interactive retro CRT terminal shell (`RetroCrtInteractiveShell.tsx`).

---

## Tech Stack

- **Framework:** Next.js 14, React 18, TypeScript
- **3D & Animation:** Three.js (`^0.169.0`), `@react-three/fiber`, `@react-three/drei`, GSAP (`@gsap/react`)
- **State & Styling:** Zustand, Tailwind CSS

---

## Notes & Limitations

- Uses WebGL/Three.js scenes for the primary experience, falling back to `Hero2DFallback` and `Computer2DFallback` when WebGL is disabled or unavailable.

---

## Certificate

- **Type:** Certificate of Participation (Unstop / Acadable — One Who Codes 2026 - A Portfolio Challenge)
- `TODO: Add certificate image or PDF link if storing certificates in this repo.`
