# profile
json


1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
⌄
⌄
⌄
⌄
⌄
{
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
jsx


1
2
3
4
5
6
7
8
9
10
11
12
⌄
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
apps/web-app/public/logo.pngEstructura mínima para desplegar en Vercel
