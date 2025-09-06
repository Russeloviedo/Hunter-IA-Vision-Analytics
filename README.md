## Vision Analytics (MVP)

Frontend de plataforma de analítica de video con IA (solo UI, datos mock).

Stack: Next.js (App Router) + TypeScript + Tailwind + shadcn/ui + Zustand + React Query (preparado) + recharts + lucide-react + hls.js. Formato con ESLint + Prettier.

### Scripts iniciales (para recrear)
```bash
npx create-next-app@latest vision-analytics --ts --eslint --tailwind --app --use-npm
cd vision-analytics
npx shadcn@latest init -y
npx shadcn@latest add button card input select tabs dialog dropdown-menu switch slider badge table
npm i zustand @tanstack/react-query recharts lucide-react hls.js clsx sonner
npm i -D @types/hls.js prettier
```

### Ejecutar
```bash
npm install
npm run dev
```
App en `http://localhost:3000`.

### Rutas y features
- `/` Dashboard con KPIs y 2 gráficas (recharts).
- `/cameras` grid de 8–12 cámaras mock.
- `/cameras/[id]` tabs Live/ROIs/Analytics. Live con `VideoPlayer` HLS, ROIs con `ROIEditor` (persistencia en store), Analytics con tarjetas mock.
- `/events` tabla con filtros (tipo, severidad, cámara) y panel lateral de detalles.
- `/alerts` feed simulado con toasts.
- `/settings` formularios y toggles (UI).
- `/login` UI básica.

### Directorios clave
- `app/(main)` layout con `Sidebar` y `Topbar`.
- `components`: `CameraCard`, `VideoPlayer`, `ROIEditor`, `MiniTimeline`, `EventTable`, `EventDetailsPanel`.
- `lib`: `types.ts`, `mock.ts`, `format.ts`.
- `stores`: Zustand (`useCameras`, `useEvents`, `useUI`).

### Notas
- TypeScript strict habilitado.
- Datos 100% mock (sin backend).
- Accesibilidad básica (foco visible, contraste, labels).
# Hunter-IA-Vision-Analytics
