<template lang="pug">
    .board-wrapper
      .board-header
        p.grid-size Grid: {{ rows }} x {{ cols }}
        p.moves Moves: {{ moves }}
      .board(:style="{ width: cols * tileSize + 'px' }")
        .cell(v-for="tile in flatTiles" :key="tile.uid" :class="['cell', { 'is-selected': isSelected(tile.uid) }]" @click="onTileClick(tile)")
          .tile(:style="{ height: tileSize + 'px' }")
            .emoji {{ tile.icon }}
      .hint
        small Click two adjacent tiles to swap. Match 3+ to crush.
    </template>
    
    <script lang="ts">
    import { defineComponent, reactive, computed, toRefs } from 'vue'
    
    type TileType = 'iron' | 'thor' | 'hulk' | 'cap' | 'nat' | 'hawk'
    
    interface Tile {
      uid: string
      type: TileType
      icon: string
    }
    
    function uid() {
      return Math.random().toString(36).slice(2, 9)
    }
    
    const TILE_TYPES: Record<TileType, string> = {
      iron: '🤖',
      thor: '⚡',
      hulk: '💪',
      cap: '🛡️',
      nat: '🕷️',
      hawk: '🏹'
    }
    
    export default defineComponent({
      name: 'GameBoard',
      setup() {
        const rows = 8
        const cols = 8
        const tileSize = 64
    
        const state = reactive({
          grid: [] as Tile[][],
          selected: null as null | { r: number; c: number; uid: string },
          moves: 0
        })
    
        const randomType = () => {
          const keys = Object.keys(TILE_TYPES) as TileType[]
          return keys[Math.floor(Math.random() * keys.length)]
        }
    
        const makeTile = (): Tile => {
          const t = randomType()
          return { uid: uid(), type: t, icon: TILE_TYPES[t] }
        }
    
        const initGrid = () => {
          state.grid = Array.from({ length: rows }, () => Array.from({ length: cols }, () => makeTile()))
          resolveMatchesAndRefill(true)
        }
    
        const flatTiles = computed(() => state.grid.flat())
    
        const isSelected = (uidStr: string) => state.selected?.uid === uidStr
    
        const swap = (r1: number, c1: number, r2: number, c2: number) => {
          const g = state.grid
          const a = g[r1][c1]
          g[r1][c1] = g[r2][c2]
          g[r2][c2] = a
        }
    
        const isAdjacent = (a: { r: number; c: number }, b: { r: number; c: number }) => {
          const dr = Math.abs(a.r - b.r)
          const dc = Math.abs(a.c - b.c)
          return (dr === 1 && dc === 0) || (dr === 0 && dc === 1)
        }
    
        const findMatches = () => {
          const crush = new Set<string>()
          for (let r = 0; r < rows; r++) {
            let runType: TileType | null = null
            let runStart = 0
            for (let c = 0; c <= cols; c++) {
              const tile = state.grid[r][c]
              const ttype = tile ? tile.type : null
              if (ttype === runType) continue
              const runLen = c - runStart
              if (runType && runLen >= 3) for (let k = runStart; k < c; k++) crush.add(`${r},${k}`)
              runType = ttype
              runStart = c
            }
          }
    
          for (let c = 0; c < cols; c++) {
            let runType: TileType | null = null
            let runStart = 0
            for (let r = 0; r <= rows; r++) {
              const tile = state.grid[r] ? state.grid[r][c] : null
              const ttype = tile ? tile.type : null
              if (ttype === runType) continue
              const runLen = r - runStart
              if (runType && runLen >= 3) for (let k = runStart; k < r; k++) crush.add(`${k},${c}`)
              runType = ttype
              runStart = r
            }
          }
    
          return Array.from(crush).map(x => x.split(',').map(Number)) as number[][]
        }
    
        const resolveMatchesAndRefill = (initial = false) => {
          const matches = findMatches()
          if (matches.length === 0) return false
          const delta = matches.length * 10
          if (!initial) {
            window.dispatchEvent(new CustomEvent('score-update', { detail: { delta } }))
            state.moves += 1
          }
          for (const [r, c] of matches) state.grid[r][c] = null as any
          for (let c = 0; c < cols; c++) {
            const column: Tile[] = []
            for (let r = rows - 1; r >= 0; r--) {
              const t = state.grid[r][c]
              if (t) column.push(t)
            }
            while (column.length < rows) column.push(makeTile())
            for (let r = rows - 1, i = 0; r >= 0; r--, i++) state.grid[r][c] = column[i]
          }
          resolveMatchesAndRefill(false)
          return true
        }
    
        const onTileClick = (tile: Tile) => {
          let pos: { r: number; c: number } | null = null
          for (let r = 0; r < rows; r++) for (let c = 0; c < cols; c++) if (state.grid[r][c].uid === tile.uid) pos = { r, c }
          if (!pos) return
          if (!state.selected) {
            state.selected = { ...pos, uid: tile.uid }
            return
          }
          const sel = { r: state.selected.r, c: state.selected.c }
          if (sel.r === pos.r && sel.c === pos.c) {
            state.selected = null
            return
          }
          if (!isAdjacent(sel, pos)) {
            state.selected = { ...pos, uid: tile.uid }
            return
          }
          swap(sel.r, sel.c, pos.r, pos.c)
          const created = findMatches()
          if (created.length === 0) swap(sel.r, sel.c, pos.r, pos.c)
          else resolveMatchesAndRefill()
          state.selected = null
        }
    
        window.addEventListener('game-reset', () => initGrid())
        window.addEventListener('game-shuffle', () => {
          initGrid()
          state.moves = 0
        })
    
        initGrid()
    
        return { rows, cols, tileSize, flatTiles, onTileClick, isSelected, moves: toRefs(state).moves }
      }
    })
    </script>
    
    <style lang="scss" scoped>
    .board-wrapper {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .board-header {
      display: flex;
      justify-content: space-between;
    }
    .board {
      display: grid;
      grid-template-columns: repeat(auto-fill, 64px);
      gap: 6px;
      background: linear-gradient(180deg, #111 0%, #262626 100%);
      padding: 6px;
      border-radius: 8px;
    }
    .cell {
      width: 64px;
      height: 64px;
      border-radius: 8px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(255,255,255,0.03);
      cursor: pointer;
      transition: transform .12s ease, box-shadow .12s ease;
    }
    .cell.is-selected {
      transform: scale(1.04);
      box-shadow: 0 6px 14px rgba(0,0,0,0.6);
    }
    .tile {
      display:flex;
      align-items:center;
      justify-content:center;
      font-size: 28px;
    }
    .hint {
      color: rgba(255,255,255,0.7);
    }
    </style>
    