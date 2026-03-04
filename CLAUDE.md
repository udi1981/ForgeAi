# CLAUDE.md — Forge Project Context

## What is Forge?
AI-powered app builder. User describes an app → AI generates complete HTML/CSS/JS → user downloads and runs locally.

## Architecture
Single file: `index.html` (~150KB)
- All CSS inline in `<style>`
- All JS inline in `<script>`
- No external dependencies (except API calls)

## Key State Object
```javascript
const S = {
  lang: 'en',        // Current language
  platform: 'web',   // 'web' | 'pwa'
  output: 'app',     // 'app' | 'landing' | 'dash' | 'store' | 'social'
  view: 'preview',   // 'preview' | 'code'
  ptab: 'tpl',       // 'tpl' | 'build' | 'ai'
  claudeKey: '',
  geminiKey: '',
  plan: 'free',
  credits: 50,
  code: '',          // Generated HTML
  preview: '',       // HTML shown in iframe
  history: [],
}
```

## Key Functions
- `doGenerate(prompt, style)` — main generation via Gemini API
- `render()` — re-renders all dynamic UI + calls applyTranslations()
- `applyTranslations()` — applies UI_STRINGS[S.lang] to all data-i18n elements
- `updateKeyBanner()` — shows/hides API key warning
- `buildPreview(desc, style)` — fallback static preview
- `renderAiStudio()` — AI Studio tab
- `renderTemplates()` — template grid with Nano Banana previews

## API Integration
- **Gemini**: `v1beta/models/MODEL:generateContent` — works from file://
- **Claude**: `v1/messages` — CORS blocked from file://, needs proxy

## Current Issues
- Gemini model name needs to be detected dynamically (Free tier has different available models)
- Claude API blocked by CORS when opened as file://
- Need: model selector in Settings, or auto-detect working model

## i18n System
- `UI_STRINGS` object with 8 languages
- `T(key)` function returns translated string
- `data-i18n="key"` on HTML elements
- `applyTranslations()` updates all tagged elements on language change

## Design System
- CSS custom properties: `--bg0..4`, `--t0..3`, `--accent`, `--br0..2`
- Dark mode default, light mode via `[data-theme="light"]`
- Font: Outfit + JetBrains Mono
