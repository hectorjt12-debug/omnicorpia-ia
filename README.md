# Estructura mínima para desplegar en Vercel
omnicorp-ia/
├── apps/
│ └── web-app/
│ ├── pages/
│ │ └── index.js
│ └── public/
│ └── logo.png
├── package.json
└── vercel.json

## Archivos base

### `package.json`
```json
{
  "name": "omnicorp-ia",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  }
}
{
vercel.json
  "version": 2,
  "builds": [
    {
      "src": "apps/web-app/pages/index.js",
      "use": "@vercel/next"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/apps/web-app/pages/index.js"
    }
  ]
}
apps/web-app/pages/index.js
apps/web-app/pages/index.js
import Head from 'next/head'

export default function Home() {
  return (
    <div>
      <Head>
        <title>OmniCorp IA</title>
      </Head>
      <h1>La gloria no es una meta; la gloria es nuestro estándar.</h1>
    </div>
  )
}
apps/web-app/public/logo.png
