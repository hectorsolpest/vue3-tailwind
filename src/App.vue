<template>
  <div class="min-h-screen bg-gradient-to-br from-gray-900 via-blue-900 to-gray-900">
    <!-- Navigation -->
    <nav class="relative z-50 border-b border-gray-800">
      <div class="container mx-auto px-6 py-4">
        <div class="flex items-center justify-between">
          <!-- Logo -->
          <div class="flex items-center space-x-3">
            <div>
              <span class="text-2xl font-bold bg-gradient-to-r from-green-400 to-blue-500 bg-clip-text text-transparent">
                TaiVue
              </span>
              <span class="text-xs text-green-400 font-mono bg-green-400/10 px-2 py-1 rounded ml-2">v1.0</span>
            </div>
          </div>

          <!-- Navigation Links -->
          <div class="hidden md:flex items-center space-x-8">
            <a href="#features" class="text-gray-300 hover:text-green-400 transition-colors duration-300">Características</a>
            <a href="#tech" class="text-gray-300 hover:text-green-400 transition-colors duration-300">Tecnologías</a>
            <a href="#usage" class="text-gray-300 hover:text-green-400 transition-colors duration-300">Cómo Usar</a>
            <a href="https://github.com/hectorsolpest/vue3-tailwind" target="_blank" class="text-gray-300 hover:text-green-400 transition-colors duration-300 flex items-center">
              <span class="mr-1">📁</span>
              GitHub
            </a>
          </div>

          <!-- CTA Button -->
          <a href="https://github.com/hectorsolpest/vue3-tailwind/generate" target="_blank" class="bg-gradient-to-r from-green-500 to-blue-600 hover:from-green-600 hover:to-blue-700 text-white px-6 py-2 rounded-lg font-semibold transition-all duration-300 transform hover:scale-105 shadow-lg hover:shadow-green-500/25 flex items-center">
            <span class="mr-2">🚀</span>
            Usar Template
          </a>
        </div>
      </div>
    </nav>

    <!-- Hero Section -->
    <section class="relative pt-20 pb-32 overflow-hidden">
      <!-- Background Elements -->
      <div class="absolute top-0 left-0 w-full h-full overflow-hidden">
        <div class="absolute top-20 left-10 w-72 h-72 bg-green-500 rounded-full mix-blend-soft-light filter blur-3xl opacity-20 animate-pulse"></div>
        <div class="absolute bottom-20 right-10 w-96 h-96 bg-blue-500 rounded-full mix-blend-soft-light filter blur-3xl opacity-20 animate-pulse delay-1000"></div>
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-64 h-64 bg-cyan-500 rounded-full mix-blend-soft-light filter blur-3xl opacity-30 animate-pulse delay-500"></div>
      </div>

      <div class="container mx-auto px-6 relative z-10">
        <div class="text-center max-w-4xl mx-auto">
          <!-- Badge -->
          <div class="inline-flex items-center px-4 py-2 rounded-full bg-gray-800/50 border border-green-500/30 mb-8">
            <span class="w-2 h-2 bg-green-400 rounded-full mr-2 animate-ping"></span>
            <span class="text-green-400 text-sm font-mono">Todo listo para comenzar</span>
          </div>

          <!-- Main Heading -->
          <h1 class="text-5xl lg:text-7xl font-bold text-white mb-6 leading-tight">
            Vue 3
            <span class="bg-gradient-to-r from-green-400 to-blue-500 bg-clip-text text-transparent">
              Tailwindcss
            </span>
          </h1>

          <p class="text-xl text-gray-300 mb-8 leading-relaxed max-w-2xl mx-auto">
            Template público con Vue 3, Vite, Tailwind CSS y todo configurado.
            Perfecto para comenzar tus proyectos personales sin configuración inicial.
          </p>

          <!-- CTA Buttons -->
          <div class="flex flex-col sm:flex-row justify-center gap-4 mb-12">
            <a href="https://github.com/hectorsolpest/vue3-tailwind" target="_blank" class="bg-gradient-to-r from-green-500 to-blue-600 hover:from-green-600 hover:to-blue-700 text-white px-8 py-4 rounded-xl font-semibold text-lg transition-all duration-300 transform hover:scale-105 shadow-2xl hover:shadow-green-500/25 flex items-center justify-center">
              <span class="mr-2">📁</span>
              Ver en GitHub
            </a>
            <a href="#usage" class="border border-green-500/50 text-green-400 hover:bg-green-500/10 px-8 py-4 rounded-xl font-semibold text-lg transition-all duration-300 transform hover:scale-105 flex items-center justify-center">
              <span class="mr-2">📚</span>
              Documentación
            </a>
          </div>

          <!-- Quick Stats -->
          <div class="grid grid-cols-2 md:grid-cols-3 gap-8 max-w-2xl mx-auto">
            <div class="text-center p-4 rounded-lg bg-gray-800/30 backdrop-blur-sm border border-gray-700/50">
              <div class="text-2xl font-bold text-white mb-1">Vue 3</div>
              <div class="text-green-400 text-sm font-mono">Composition API</div>
            </div>
            <div class="text-center p-4 rounded-lg bg-gray-800/30 backdrop-blur-sm border border-gray-700/50">
              <div class="text-2xl font-bold text-white mb-1">Vite</div>
              <div class="text-green-400 text-sm font-mono">Build Tool</div>
            </div>
            <div class="text-center p-4 rounded-lg bg-gray-800/30 backdrop-blur-sm border border-gray-700/50">
              <div class="text-2xl font-bold text-white mb-1">Tailwind</div>
              <div class="text-green-400 text-sm font-mono">CSS Framework</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="py-20 bg-gray-800/20">
      <div class="container mx-auto px-6">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold text-white mb-4">✨ Características Incluidas</h2>
          <p class="text-xl text-gray-300 max-w-2xl mx-auto">Todo lo que necesitas para empezar a desarrollar inmediatamente</p>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div class="group p-6 rounded-2xl bg-gray-800/30 backdrop-blur-sm border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-105">
            <div class="text-3xl mb-4">⚡</div>
            <h3 class="text-xl font-bold text-white mb-2">Vite Configurado</h3>
            <p class="text-gray-300 leading-relaxed">Desarrollo ultra rápido con HMR y build optimizado listo para producción.</p>
          </div>
          <div class="group p-6 rounded-2xl bg-gray-800/30 backdrop-blur-sm border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-105">
            <div class="text-3xl mb-4">🎨</div>
            <h3 class="text-xl font-bold text-white mb-2">Tailwind CSS 3</h3>
            <p class="text-gray-300 leading-relaxed">Utilidades CSS completamente configuradas con colores personalizados.</p>
          </div>
          <div class="group p-6 rounded-2xl bg-gray-800/30 backdrop-blur-sm border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-105">
            <div class="text-3xl mb-4">🔧</div>
            <h3 class="text-xl font-bold text-white mb-2">ESLint + Prettier</h3>
            <p class="text-gray-300 leading-relaxed">Configuración de code quality y formateo automático.</p>
          </div>
          <div class="group p-6 rounded-2xl bg-gray-800/30 backdrop-blur-sm border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-105">
            <div class="text-3xl mb-4">📱</div>
            <h3 class="text-xl font-bold text-white mb-2">Responsive Ready</h3>
            <p class="text-gray-300 leading-relaxed">Diseño mobile-first con componentes responsive listos.</p>
          </div>
          <div class="group p-6 rounded-2xl bg-gray-800/30 backdrop-blur-sm border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-105">
            <div class="text-3xl mb-4">🎯</div>
            <h3 class="text-xl font-bold text-white mb-2">Vue Router</h3>
            <p class="text-gray-300 leading-relaxed">Configuración de rutas básica con lazy loading.</p>
          </div>
          <div class="group p-6 rounded-2xl bg-gray-800/30 backdrop-blur-sm border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-105">
            <div class="text-3xl mb-4">🚀</div>
            <h3 class="text-xl font-bold text-white mb-2">Deploy Ready</h3>
            <p class="text-gray-300 leading-relaxed">Configurado para deploy en Vercel, Netlify o GitHub Pages.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Tech Stack Section -->
    <section id="tech" class="py-20">
      <div class="container mx-auto px-6">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold text-white mb-4">🛠 Stack Tecnológico</h2>
          <p class="text-xl text-gray-300">Tecnologías modernas y bien integradas</p>
        </div>

        <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-6 max-w-4xl mx-auto">
          <div class="text-center group">
            <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-110">
              <div class="text-4xl mb-3">⚡</div>
              <div class="text-white font-semibold text-sm">Vue 3</div>
            </div>
          </div>
          <div class="text-center group">
            <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-110">
              <div class="text-4xl mb-3">🔥</div>
              <div class="text-white font-semibold text-sm">Vite</div>
            </div>
          </div>
          <div class="text-center group">
            <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-110">
              <div class="text-4xl mb-3">🎨</div>
              <div class="text-white font-semibold text-sm">Tailwind</div>
            </div>
          </div>
          <div class="text-center group">
            <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-110">
              <div class="text-4xl mb-3">🔍</div>
              <div class="text-white font-semibold text-sm">ESLint</div>
            </div>
          </div>
          <div class="text-center group">
            <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700/50 hover:border-green-500/30 transition-all duration-300 transform hover:scale-110">
              <div class="text-4xl mb-3">💅</div>
              <div class="text-white font-semibold text-sm">Prettier</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Usage Section -->
    <section id="usage" class="py-20 bg-gray-800/20">
      <div class="container mx-auto px-6">
        <div class="text-center mb-16">
          <h2 class="text-4xl font-bold text-white mb-4">🚀 Comenzar en 60 Segundos</h2>
          <p class="text-xl text-gray-300">Usa este template en pocos pasos</p>
        </div>

        <div class="max-w-3xl mx-auto">
          <!-- Code Example -->
          <div class="bg-gray-900 rounded-2xl p-6 border border-gray-700 shadow-2xl">
            <div class="flex items-center justify-between mb-4">
              <div class="flex space-x-2">
                <div class="w-3 h-3 bg-red-500 rounded-full"></div>
                <div class="w-3 h-3 bg-yellow-500 rounded-full"></div>
                <div class="w-3 h-3 bg-green-500 rounded-full"></div>
              </div>
              <span class="text-gray-400 text-sm font-mono">terminal</span>
            </div>
            <pre class="text-green-400 font-mono text-sm overflow-x-auto"><code># 1. Usar el template
npx degit hectorsolpest/vue3-tailwind my-project

# 2. Instalar dependencias
cd my-project
npm install

# 3. Ejecutar en desarrollo
npm run dev

# ¡Listo! 🎉</code></pre>
          </div>

          <div class="grid md:grid-cols-3 gap-6 mt-8">
            <div class="text-center p-6 rounded-xl bg-gray-800/30 border border-gray-700/50">
              <div class="text-3xl mb-4">1️⃣</div>
              <h3 class="text-xl font-bold text-white mb-2">Clona el Template</h3>
              <p class="text-gray-300">Usa degit o el botón "Use this template" de GitHub</p>
            </div>
            <div class="text-center p-6 rounded-xl bg-gray-800/30 border border-gray-700/50">
              <div class="text-3xl mb-4">2️⃣</div>
              <h3 class="text-xl font-bold text-white mb-2">Instala Dependencias</h3>
              <p class="text-gray-300">Ejecuta npm install y todo estará listo</p>
            </div>
            <div class="text-center p-6 rounded-xl bg-gray-800/30 border border-gray-700/50">
              <div class="text-3xl mb-4">3️⃣</div>
              <h3 class="text-xl font-bold text-white mb-2">Desarrolla</h3>
              <p class="text-gray-300">Comienza a construir tu aplicación inmediatamente</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-gray-800 py-12">
      <div class="container mx-auto px-6">
        <div class="flex flex-col md:flex-row justify-between items-center">
          <div class="flex items-center space-x-6">
            <a href="https://github.com/hectorsolpest/vue3-tailwind" target="_blank" class="text-gray-400 hover:text-green-400 transition-colors">
              <span class="text-xl">Ver en github 📁</span>
            </a>
            <p class="text-xl text-gray-400 hover:text-green-400 transition-colors">
              Hecho 💚 y Vue 😎
            </p>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
// No se necesitan imports de iconos
</script>

<style scoped>
/* Estilos personalizados adicionales */
.glow {
  box-shadow: 0 0 50px -12px rgb(34 197 94 / 0.25);
}

/* Animaciones personalizadas */
@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
}

.float {
  animation: float 3s ease-in-out infinite;
}

/* Mejora la legibilidad del código */
pre {
  background: #1a202c !important;
  border-radius: 0.5rem;
  padding: 1.5rem;
}

code {
  font-family: 'Fira Code', monospace;
  line-height: 1.5;
}
</style>
