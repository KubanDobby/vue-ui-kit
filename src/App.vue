<template>
  <div class="min-h-screen bg-[#3d3d5c] p-4 md:p-8">
    <!-- Header -->
    <div class="text-center mb-8">
      <h1 class="text-2xl md:text-4xl text-white mb-2 pixel-font" style="text-shadow: 4px 4px 0 #1a1a28;">
        GAME UI KIT
      </h1>
      <p class="text-gray-400 text-xs md:text-sm pixel-font">Vue + Pixel Art Interface Elements</p>
    </div>

    <div class="max-w-7xl mx-auto space-y-8">
      
      <!-- Buttons Section -->
      <PixelPanel title="BUTTONS" headerColor="red">
        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
          <div class="flex flex-col items-center gap-2">
            <PixelButton variant="green" @click="logClick('PLAY')">PLAY</PixelButton>
            <span class="text-[10px] text-gray-500">Green</span>
          </div>
          <div class="flex flex-col items-center gap-2">
            <PixelButton variant="red" @click="logClick('BACK')">BACK</PixelButton>
            <span class="text-[10px] text-gray-500">Red</span>
          </div>
          <div class="flex flex-col items-center gap-2">
            <PixelButton variant="yellow" @click="logClick('SHOP')">SHOP</PixelButton>
            <span class="text-[10px] text-gray-500">Yellow</span>
          </div>
          <div class="flex flex-col items-center gap-2">
            <PixelButton variant="blue" @click="logClick('START')">START</PixelButton>
            <span class="text-[10px] text-gray-500">Blue</span>
          </div>
          <div class="flex flex-col items-center gap-2">
            <PixelButton variant="purple" @click="logClick('PAUSE')">PAUSE</PixelButton>
            <span class="text-[10px] text-gray-500">Purple</span>
          </div>
          <div class="flex flex-col items-center gap-2">
            <PixelButton variant="gray" @click="logClick('SETTINGS')">SETTINGS</PixelButton>
            <span class="text-[10px] text-gray-500">Gray</span>
          </div>
        </div>
        
        <div class="mt-6 flex flex-wrap justify-center gap-4">
          <PixelButton variant="green" size="sm">SMALL</PixelButton>
          <PixelButton variant="yellow" size="md">MEDIUM</PixelButton>
          <PixelButton variant="red" size="lg">LARGE</PixelButton>
        </div>
      </PixelPanel>

      <!-- HUD & Stats Section -->
      <div class="grid md:grid-cols-2 gap-6">
        <PixelPanel title="HUD / WIDGETS" headerColor="blue">
          <div class="space-y-4">
            <div class="flex flex-wrap gap-2">
              <PixelHUD :stats="[{icon: 'coin', value: 2950}]" />
              <PixelHUD :stats="[{icon: 'diamond', value: 65}]" />
              <PixelHUD :stats="[{icon: 'heart', value: 5, max: 5}]" />
            </div>
            
            <div class="flex items-center gap-4">
              <PixelLevelBadge :level="8" />
              <PixelStarRating :rating="3" />
            </div>
            
            <div class="flex flex-wrap gap-2">
              <div class="pixel-badge">+1000</div>
              <div class="pixel-badge" style="background: #4ade80;">OFFER!</div>
              <div class="pixel-badge" style="background: #f87171;">NEW</div>
            </div>
          </div>
        </PixelPanel>

        <PixelPanel title="ICONS" headerColor="yellow">
          <div class="grid grid-cols-5 gap-3">
            <div v-for="icon in icons" :key="icon.type" class="flex flex-col items-center gap-1">
              <PixelIcon :type="icon.type" />
              <span class="text-[8px] text-gray-500">{{ icon.label }}</span>
            </div>
          </div>
        </PixelPanel>
      </div>

      <!-- Progress Bars -->
      <PixelPanel title="PROGRESS BARS" headerColor="green">
        <div class="space-y-4">
          <PixelProgress 
            v-model="health" 
            :max="100" 
            variant="green" 
            label="Health" 
            showValue 
          />
          <PixelProgress 
            v-model="energy" 
            :max="100" 
            variant="red" 
            label="Energy" 
            showValue 
          />
          <PixelProgress 
            v-model="experience" 
            :max="100" 
            variant="yellow" 
            label="Experience" 
            showValue 
          />
          <PixelProgress 
            v-model="mana" 
            :max="100" 
            variant="blue" 
            label="Mana" 
            showValue 
          />
        </div>
      </PixelPanel>

      <!-- Tabs & Controls -->
      <div class="grid md:grid-cols-2 gap-6">
        <PixelPanel title="TABS" headerColor="purple">
          <PixelTabs 
            :tabs="tabs" 
            v-model="activeTab"
            @change="logTabChange"
          />
          <div class="mt-4 p-4 bg-gray-100 border-2 border-gray-300">
            <p class="text-xs text-gray-600">Active tab: {{ activeTab }}</p>
          </div>
        </PixelPanel>

        <PixelPanel title="CONTROLS" headerColor="yellow">
          <div class="space-y-4">
            <PixelSlider 
              v-model="volume"
              label="Volume"
              showValue
            />
            <div class="flex gap-4">
              <PixelCheckbox 
                v-model="soundOn"
                label="Sound ON"
              />
              <PixelCheckbox 
                v-model="vibration"
                label="Vibration"
              />
            </div>
          </div>
        </PixelPanel>
      </div>

      <!-- Game Overview Panel -->
      <PixelPanel title="GAME OVERVIEW" headerColor="red" class="relative">
        <button 
          class="absolute top-2 right-2 w-6 h-6 bg-red-500 border-2 border-gray-800 text-white text-xs flex items-center justify-center hover:bg-red-600 cursor-pointer"
          @click="logClick('Close')"
        >
          ×
        </button>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <div v-for="stat in gameStats" :key="stat.label" class="text-center">
            <div :class="['w-12 h-12 mx-auto mb-2 rounded-full flex items-center justify-center border-3 border-gray-800', stat.bgClass]">
              <PixelIcon :type="stat.icon" size="sm" />
            </div>
            <p class="text-xs font-bold text-gray-700">{{ stat.label }}</p>
            <p :class="['text-lg font-bold', stat.textClass]">{{ stat.value }}</p>
          </div>
        </div>
        <div class="mt-4 flex justify-center gap-4">
          <PixelButton variant="yellow">+ 1500</PixelButton>
          <PixelButton variant="green">NEXT</PixelButton>
        </div>
      </PixelPanel>

      <!-- Textures -->
      <PixelPanel title="TEXTURES" headerColor="blue">
        <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
          <div v-for="texture in textures" :key="texture.type">
            <PixelTexture :type="texture.type" height="80px" class="rounded" />
            <p class="text-center text-[10px] text-gray-500 mt-1">{{ texture.label }}</p>
          </div>
        </div>
      </PixelPanel>

      <!-- D-Pad Controller -->
      <PixelPanel title="CONTROLLER" headerColor="green">
        <div class="flex justify-center">
          <PixelDPad 
            @up="logDirection('Up')"
            @down="logDirection('Down')"
            @left="logDirection('Left')"
            @right="logDirection('Right')"
          />
        </div>
      </PixelPanel>

      <!-- Offer Popup Example -->
      <PixelPanel title="OFFER!" headerColor="yellow">
        <div class="text-center">
          <div class="flex justify-center items-center gap-2 mb-4">
            <PixelIcon type="coin" size="lg" />
            <span class="text-2xl font-bold text-yellow-600">+1000</span>
          </div>
          <p class="text-xs text-gray-600 mb-4">One time offer!</p>
          <div class="flex justify-center gap-4">
            <PixelButton variant="red" size="sm">CANCEL</PixelButton>
            <PixelButton variant="green" size="sm">OK</PixelButton>
          </div>
        </div>
      </PixelPanel>

    </div>

    <!-- Footer -->
    <div class="text-center mt-12 pb-8">
      <p class="text-gray-500 text-xs pixel-font">Game UI Kit - Vue + Pixel Art Style</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import {
  PixelButton,
  PixelPanel,
  PixelProgress,
  PixelIcon,
  PixelTabs,
  PixelSlider,
  PixelCheckbox,
  PixelHUD,
  PixelStarRating,
  PixelLevelBadge,
  PixelTexture,
  PixelDPad
} from './components/pixel'

// Reactive data
const health = ref(75)
const energy = ref(45)
const experience = ref(90)
const mana = ref(60)
const volume = ref(50)
const soundOn = ref(true)
const vibration = ref(false)
const activeTab = ref('missions')

const tabs = [
  { id: 'missions', label: 'MISSIONS' },
  { id: 'items', label: 'ITEMS' },
  { id: 'map', label: 'MAP' },
  { id: 'shop', label: 'SHOP' }
]

const icons = [
  { type: 'coin', label: 'Coin' },
  { type: 'heart', label: 'Heart' },
  { type: 'star', label: 'Star' },
  { type: 'diamond', label: 'Diamond' },
  { type: 'gem', label: 'Gem' },
  { type: 'chest', label: 'Chest' },
  { type: 'key', label: 'Key' },
  { type: 'potion', label: 'Potion' },
  { type: 'sword', label: 'Sword' },
  { type: 'shield', label: 'Shield' }
]

const gameStats = [
  { icon: 'coin', label: 'SCORE', value: '12,900', bgClass: 'bg-amber-600', textClass: 'text-yellow-600' },
  { icon: 'diamond', label: 'TIME', value: '02:15', bgClass: 'bg-blue-500', textClass: 'text-blue-600' },
  { icon: 'star', label: 'STARS', value: '3/3', bgClass: 'bg-green-500', textClass: 'text-green-600' },
  { icon: 'gem', label: 'LEVEL', value: '8', bgClass: 'bg-purple-500', textClass: 'text-purple-600' }
]

const textures = [
  { type: 'stone', label: 'Stone' },
  { type: 'brick', label: 'Brick' },
  { type: 'grass', label: 'Grass' },
  { type: 'cloud', label: 'Sky' }
]

// Methods
const logClick = (name) => {
  console.log(`Clicked: ${name}`)
}

const logTabChange = (tabId) => {
  console.log(`Tab changed to: ${tabId}`)
}

const logDirection = (dir) => {
  console.log(`D-Pad: ${dir}`)
}
</script>
