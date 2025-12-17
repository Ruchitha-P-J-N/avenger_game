<template lang="pug">
    v-app
      v-container.fill-height.pa-4
        v-row
          v-col(cols="12" md="6")
            v-card.elevation-4.pa-3
              v-card-title Avengers Candy Crush — Demo
              v-card-text
                GameBoard
          v-col(cols="12" md="6")
            v-card.elevation-4.pa-3
              v-card-title Score & Controls
              v-card-text
                .controls
                  v-btn(@click="reset") Reset
                  v-btn(@click="shuffleBoard") Shuffle
                p Score: {{ score }}
    </template>
    
    <script lang="ts">
    import { defineComponent, ref } from 'vue'
    import GameBoard from './components/GameBoard.vue'
    
    export default defineComponent({
      name: 'App',
      components: { GameBoard },
      setup() {
        const score = ref(0)
    
        const reset = () => {
          window.dispatchEvent(new CustomEvent('game-reset'))
          score.value = 0
        }
    
        const shuffleBoard = () => {
          window.dispatchEvent(new CustomEvent('game-shuffle'))
        }
    
        window.addEventListener('score-update', (e: any) => {
          if (e.detail?.delta) score.value += e.detail.delta
        })
    
        return { score, reset, shuffleBoard }
      }
    })
    </script>
    
    <style lang="scss" scoped>
    .controls {
      display: flex;
      gap: 12px;
      align-items: center;
    }
    </style>
    