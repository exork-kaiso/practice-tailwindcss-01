# practice-tailwindcss-01

[Get started with Tailwind CSS](https://tailwindcss.com/docs/installation/using-vite)

```
npm init

npm create vite@latest my-project

cd my-project

npm install

npm install tailwindcss @tailwindcss/vite

touch vite.config.js
```

```vite.config.js
const { defineConfig } = require('vite')
const tailwindcss = require('@tailwindcss/vite')

module.exports = defineConfig({
  plugins: [
    tailwindcss(),
  ],
})
```

```style.css
@import "tailwindcss";
```

```index.html
<link href="/src/style.css" rel="stylesheet">
```

```main.js
<h1 class="text-3xl font-bold underline">
  Hello world!
</h1>
```