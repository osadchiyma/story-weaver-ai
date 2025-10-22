# Story Weaver AI - Полная Инструкция по Сборке

## 📋 Описание Проекта

**Story Weaver AI** - интерактивный генератор историй с иллюстрациями на базе искусственного интеллекта.

### Ключевые Возможности:
- ✨ Генерация персонализированных историй с помощью Gemini 2.5 Flash
- 🎨 Автоматическая генерация иллюстраций для каждой сцены
- 🌍 Полная локализация (русский, английский, французский, испанский, китайский)
- 🎭 Выбор стиля повествования и визуализации
- 📱 Progressive Web App (PWA) - работает как мобильное приложение
- 💎 Freemium модель с Premium функциями

---

## 🚀 Быстрый Старт

### Предварительные Требования

```bash
# Установите Node.js (версия 18 или выше)
node --version  # должна быть >= 18

# Установите npm (обычно идет с Node.js)
npm --version
```

### Шаг 1: Клонирование Репозитория

```bash
git clone https://github.com/osadchiyma/story-weaver-ai.git
cd story-weaver-ai
```

### Шаг 2: Установка Зависимостей

```bash
npm install
```

### Шаг 3: Настройка API Ключей

Создайте файл `.env` в корне проекта:

```env
VITE_GEMINI_API_KEY=ваш_api_ключ_gemini
VITE_IMAGE_API_KEY=ваш_api_ключ_для_изображений
```

**Получение API ключей:**
- **Gemini API**: https://makersuite.google.com/app/apikey
- **Image Generation**: используйте Stable Diffusion API или аналог

### Шаг 4: Запуск в Режиме Разработки

```bash
npm run dev
```

Приложение будет доступно по адресу: `http://localhost:5173`

### Шаг 5: Сборка для Продакшн

```bash
npm run build
```

Готовые файлы будут в папке `dist/`

---

## 📁 Структура Проекта

```
story-weaver-ai/
├── public/
│   ├── manifest.json          # PWA манифест
│   ├── sw.js                   # Service Worker
│   └── icons/                  # Иконки приложения
├── src/
│   ├── components/
│   │   ├── App.tsx            # Главный компонент
│   │   ├── LanguageSelection.tsx
│   │   ├── StorySetup.tsx
│   │   ├── StoryView.tsx
│   │   ├── Header.tsx
│   │   └── PremiumModal.tsx
│   ├── services/
│   │   └── geminiService.ts   # Интеграция с Gemini API
│   ├── utils/
│   │   └── translations.ts    # Все переводы
│   ├── types.ts               # TypeScript типы
│   ├── main.tsx
│   └── index.css
├── package.json
├── tsconfig.json
├── vite.config.ts
└── .env
```

---

## 🛠 Файлы Конфигурации

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### tsconfig.node.json

```json
{
  "compilerOptions": {
    "composite": true,
    "skipLibCheck": true,
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true
  },
  "include": ["vite.config.ts"]
}
```

### vite.config.ts

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { VitePWA } from 'vite-plugin-pwa'

export default defineConfig({
  plugins: [
    react(),
    VitePWA({
      registerType: 'autoUpdate',
      includeAssets: ['favicon.ico', 'apple-touch-icon.png', 'mask-icon.svg'],
      manifest: {
        name: 'Story Weaver AI',
        short_name: 'StoryWeaver',
        description: 'AI-powered interactive story generator',
        theme_color: '#6366f1',
        background_color: '#0f172a',
        display: 'standalone',
        scope: '/',
        start_url: '/',
        icons: [
          {
            src: 'icon-192.png',
            sizes: '192x192',
            type: 'image/png'
          },
          {
            src: 'icon-512.png',
            sizes: '512x512',
            type: 'image/png'
          }
        ]
      }
    })
  ]
})
```

---

## 📱 Создание Мобильного Приложения

### Для Android (с помощью TWA - Trusted Web Activity)

#### Шаг 1: Разместите PWA на HTTPS домене

```bash
# Соберите проект
npm run build

# Загрузите dist/ на свой сервер с HTTPS
# Например: https://storyweaver.example.com
```

#### Шаг 2: Установите Bubblewrap

```bash
npm install -g @bubblewrap/cli
```

#### Шаг 3: Инициализация TWA проекта

```bash
bubblewrap init --manifest https://storyweaver.example.com/manifest.json
```

#### Шаг 4: Сборка APK/AAB

```bash
bubblewrap build
```

#### Шаг 5: Публикация в Google Play

1. Создайте аккаунт разработчика Google Play ($25 один раз)
2. Загрузите `.aab` файл через Play Console
3. Заполните описание, скриншоты, иконки
4. Отправьте на ревью

---

## 🎨 Основные Компоненты

### 1. App.tsx (Главный Компонент)

```typescript
import { useState } from 'react'
import LanguageSelection from './components/LanguageSelection'
import StorySetup from './components/StorySetup'
import StoryView from './components/StoryView'

function App() {
  const [language, setLanguage] = useState<string | null>(null)
  const [storyConfig, setStoryConfig] = useState<any>(null)
  
  if (!language) {
    return <LanguageSelection onSelect={setLanguage} />
  }
  
  if (!storyConfig) {
    return <StorySetup language={language} onStart={setStoryConfig} />
  }
  
  return <StoryView config={storyConfig} language={language} />
}

export default App
```

### 2. translations.ts (Локализация)

```typescript
export const translations = {
  ru: {
    welcome: 'Добро пожаловать в Story Weaver AI',
    selectLanguage: 'Выберите язык',
    start: 'Начать',
    // ... остальные переводы
  },
  en: {
    welcome: 'Welcome to Story Weaver AI',
    selectLanguage: 'Select Language',
    start: 'Start',
    // ... other translations
  },
  // fr, es, zh...
}
```

### 3. geminiService.ts (API Интеграция)

```typescript
import { GoogleGenerativeAI } from '@google/generative-ai'

const genAI = new GoogleGenerativeAI(import.meta.env.VITE_GEMINI_API_KEY)

export async function generateStory(prompt: string): Promise<string> {
  const model = genAI.getGenerativeModel({ model: 'gemini-2.5-flash' })
  const result = await model.generateContent(prompt)
  return result.response.text()
}

export async function generateImage(description: string): Promise<string> {
  // Интеграция с Image Generation API
  // Возвращает URL изображения
  const response = await fetch('YOUR_IMAGE_API_ENDPOINT', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ prompt: description })
  })
  const data = await response.json()
  return data.imageUrl
}
```

---

## 💎 Premium Функции

### Интеграция Stripe для Подписки

```bash
npm install @stripe/stripe-js
```

```typescript
import { loadStripe } from '@stripe/stripe-js'

const stripePromise = loadStripe('YOUR_PUBLISHABLE_KEY')

export async function createCheckoutSession() {
  const response = await fetch('/api/create-checkout-session', {
    method: 'POST',
  })
  const session = await response.json()
  
  const stripe = await stripePromise
  await stripe?.redirectToCheckout({ sessionId: session.id })
}
```

---

## 🔒 Безопасность

### Защита API Ключей

**НИКОГДА** не коммитьте `.env` файл в Git!

Добавьте в `.gitignore`:

```gitignore
.env
.env.local
.env.production
```

Используйте переменные окружения на сервере.

---

## 🐛 Отладка

### Проблема: PWA не устанавливается

**Решение:**
- Убедитесь, что сайт работает по HTTPS
- Проверьте `manifest.json` и `sw.js`
- Используйте Chrome DevTools → Application → Manifest

### Проблема: API ключи не работают

**Решение:**
- Проверьте правильность ключей в `.env`
- Убедитесь, что переменные начинаются с `VITE_`
- Перезапустите dev-сервер после изменения `.env`

---

## 📦 Деплой

### Vercel (Рекомендуется)

```bash
npm install -g vercel
vercel
```

### Netlify

```bash
npm install -g netlify-cli
netlify deploy --prod
```

### Firebase Hosting

```bash
npm install -g firebase-tools
firebase init hosting
firebase deploy
```

---

## 🤝 Вклад в Проект

1. Fork репозитория
2. Создайте ветку: `git checkout -b feature/amazing-feature`
3. Commit изменений: `git commit -m 'Add amazing feature'`
4. Push в ветку: `git push origin feature/amazing-feature`
5. Откройте Pull Request

---

## 📄 Лицензия

MIT License

---

## 📞 Поддержка

Если возникли вопросы:
- GitHub Issues: https://github.com/osadchiyma/story-weaver-ai/issues
- Email: support@example.com

---

## 🎯 Roadmap

- [ ] Добавить больше языков
- [ ] Интеграция с голосовым вводом
- [ ] Экспорт историй в PDF/EPUB
- [ ] Социальный шаринг историй
- [ ] iOS версия через PWA
- [ ] Desktop приложение (Electron)

---

**Создано с ❤️ для любителей интерактивных историй**
