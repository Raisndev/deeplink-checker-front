<script setup>
  import { ref } from 'vue'
import Button from './components/Button.vue'
import Input from './components/Input.vue'
  
  const activeTab = ref('ios')
  const url = ref('')
  
  const verifyLink = () => {
    console.log('Verificando:', url.value)
  }
  </script>
  
  <template>
      <main class="max-w-2xl mx-auto px-4 pt-8 pb-20">
        <header class="text-center mb-12">
      <h1 class="text-5xl font-extrabold tracking-tighter mb-4">Verify your deep links.</h1>
      <p class=" text-lg text-slate-500">Instant validation for iOS Universal Links and Android App Links.</p>
        </header>
  
        <div class="flex gap-3 space-y-3 mb-10">
          <Input v-model="url" placeholder="https://tuapp.com/path" class="flex-1" />
          <Button @click="verifyLink">Verify</Button>
        </div>
  
        <div class="md:hidden flex p-1 bg-slate-100 rounded-xl mb-6">
          <Button 
            @click="activeTab = 'ios'"
            variant="tab"
            :active="activeTab === 'ios'"
          >
            iOS
          </Button>
          <Button 
            @click="activeTab = 'android'"
            variant="tab"
            :active="activeTab === 'android'"
          >
            Android
          </Button>
        </div>
  
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          
          <section 
            v-show="activeTab === 'ios' || windowWidth > 768" 
            class="border border-slate-200 rounded-xl p-5"
            :class="{'block': activeTab === 'ios', 'hidden md:block': activeTab !== 'ios'}"
          >
            <div class="flex items-center gap-2 mb-6 font-semibold">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M17.05 20.28c-.96.95-2.06 1.72-3.3 1.72-1.18 0-1.61-.72-3-.72-1.39 0-1.89.7-3 .72-1.25.02-2.45-.88-3.41-1.83-2-2-3.32-5.12-3.32-8.03 0-4.73 2.87-7.23 5.58-7.23 1.39 0 2.5.88 3.3.88s1.91-.88 3.3-.88c2.14 0 4.1 1.13 5.16 2.82-4.22 1.83-3.53 7.51.67 9.27-.41 1.05-1.07 2.3-2 3.26zM13.2 2.6c.96-1.13 1.6-2.6 1.6-4.1-1.28.05-2.82.88-3.75 1.96-.83.95-1.57 2.45-1.57 3.89 1.44.11 2.8-.75 3.72-1.75z"/></svg>
              iOS Results
            </div>
            
            <div class="space-y-4">
              <div v-for="check in ['AASA File', 'App ID Match', 'Bundle ID']" :key="check" class="flex justify-between items-center py-2 border-b border-slate-50">
                <span class="text-sm text-slate-500">{{ check }}</span>
                <span class="text-xs font-bold px-2 py-1 bg-green-100 text-green-700 rounded uppercase">Pass</span>
              </div>
            </div>
          </section>
  
          <section 
            v-show="activeTab === 'android' || windowWidth > 768"
            class="border border-slate-200 rounded-xl p-5"
            :class="{'block': activeTab === 'android', 'hidden md:block': activeTab !== 'android'}"
          >
            <div class="flex items-center gap-2 mb-6 font-semibold">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M17.523 15.3414C18.4209 15.3414 19.1488 14.6135 19.1488 13.7156C19.1488 12.8177 18.4209 12.0898 17.523 12.0898C16.6251 12.0898 15.8972 12.8177 15.8972 13.7156C15.8972 14.6135 16.6251 15.3414 17.523 15.3414Z"/><path d="M6.47701 15.3414C7.37492 15.3414 8.10283 14.6135 8.10283 13.7156C8.10283 12.8177 7.37492 12.0898 6.47701 12.0898C5.5791 12.0898 4.85119 12.8177 4.85119 13.7156C4.85119 14.6135 5.5791 15.3414 6.47701 15.3414Z"/></svg>
              Android Results
            </div>
            
            <div class="space-y-4">
              <div v-for="check in ['Asset Links', 'Package Name', 'SHA256']" :key="check" class="flex justify-between items-center py-2 border-b border-slate-50">
                <span class="text-sm text-slate-500">{{ check }}</span>
                <span class="text-xs font-bold px-2 py-1 bg-amber-100 text-amber-700 rounded uppercase">Warning</span>
              </div>
            </div>
          </section>
        </div>
      </main>
  </template>