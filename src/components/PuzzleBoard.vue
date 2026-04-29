<template class = "template">
  <div class="grid">
    <div 
      v-for="(tile, index) in tiles" 
      :key="index"
      class="tile"
      :class="{ empty: tile === null }"
      :style="tileStyle(tile)"
      @click="moveTile(index)"
    >
    <span v-if="tile !== null" class="number">
      {{ tile }}
    </span>

   </div> 
  </div>
  
  

  <p>Moves: {{ moves }}</p>

  <button class="btn" @click="shuffle">Restart</button>

 <p>Level: {{ level + 1 }} / {{ images.length }}</p>

<div v-if="won" class="win">
  <h2>👍🎉 Puzzle Completed!</h2>
  <p>Moves: {{ moves }}</p>
  <p>{{ facts[level] }}</p>

  <button class="btw" @click="nextLevel">
    Next Level
  </button>
</div>
</template>

<script>
export default {
  data() {
  return {
    tiles: [],
    moves: 0,
    won: false,
    level: 0,

    images: [
      '/images/Musinga.jpg',
      '/images/gicanda.jpg',
      '/images/Mutara-III-RUDAHIGWA.jpg',
      '/images/agathe-uwilingiyimana.jpeg',
      '/images/Queen-Bakayishonga.jpg',
      '/images/Mutudzi.jpg',
      '/images/Culture  Cattle.jpg',
      '/images/fight tradition.jpg',
      'public/images/kings-house.jpg',
      '/images/download.jpg'
    ],

    facts: [
      "King Rwabugiri expanded Rwanda.",
      "Queen Rosalie Gicanda the wife of Mutara iii Rudahigwa",
      "Mutara III was the last king of Rwanda.",
      "Traditional leadership shaped unity.",
      "Culture was passed through generations.",
      "Heroes defended the kingdom.",
      "The cattle symbolizes wealth and status.",
      "The fight tradition promotes bravery.",
      "The king's house was a cultural center.",
      "The traditional dance celebrates heritage."
    ]
  }
},

  methods: {

    tileStyle(tile) {
  if (tile === null) {
    return { background: 'transparent' }
  }

  return {
    backgroundImage: `url('${this.images[this.level]}')`,
    backgroundSize: '300px 300px',
    backgroundPosition: this.getPosition(tile)
  }
},

getPosition(tile) {
  const pos = tile - 1
  const x = (pos % 3) * 100
  const y = Math.floor(pos / 3) * 100
  return `-${x}px -${y}px`
},

   shuffle() {
  this.tiles = [1,2,3,4,5,6,7,8,null]
  this.moves = 0
  this.won = false

  for (let i = 0; i < 100; i++) {
    let empty = this.tiles.indexOf(null)
    let neighbors = this.getNeighbors(empty)
    let rand = neighbors[Math.floor(Math.random() * neighbors.length)]
    this.swap(empty, rand)
  }
},

    moveTile(index) {
      let empty = this.tiles.indexOf(null)
      let neighbors = this.getNeighbors(empty)

      if (neighbors.includes(index)) {
        this.swap(index, empty)
        this.moves++
        this.checkWin()
      }
    },

    swap(i, j) {
      [this.tiles[i], this.tiles[j]] = [this.tiles[j], this.tiles[i]]
    },

    getNeighbors(i) {
      let n = []
      let r = Math.floor(i / 3)
      let c = i % 3

      if (r > 0) n.push(i - 3)
      if (r < 2) n.push(i + 3)
      if (c > 0) n.push(i - 1)
      if (c < 2) n.push(i + 1)

      return n
    },

    checkWin() {
  const correct = [1,2,3,4,5,6,7,8,null]

  if (JSON.stringify(this.tiles) === JSON.stringify(correct)) {
    this.won = true
  }
},
nextLevel() {
  this.level++

  if (this.level >= this.images.length) {
    this.level = 0 // restart or end game
  }

  this.won = false
  this.moves = 0
  this.tiles = []

  this.$nextTick(() => {
    this.shuffle()
  })
}
  }
,

  mounted() {
    this.shuffle()
  }
}
</script>

<style>
.template {
    background: black;
}
body {
  font-family: 'Arial', sans-serif;
  background: #0a0f49;
  color: white;
  text-align: center;
  padding: 20px;
}
.grid {
  width: 300px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 5px;
  margin: auto;
}
.number {
font-size: 14px;
font-weight: bold;
  width: 25px;
  height: 25px;
  transform: translate(-100%, -100%);
  color: white;
  background: rgba(0, 0, 0, 0.7);
  padding: 2px;
  border-radius: 50%;
}
.tile {
  height: 100px;
  background: #1449c6;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 24px;
  cursor: pointer;
}

.empty {
  background: transparent;
}
p{
  font-size: 18px;
  margin-buttom: 30px;
 }
 .btn {
  background: #0563ef;
  border-radius: 10px;
  padding: 10px 20px;
  font-size: 16px;
}
.btw {
  background: #28a745;
  border-radius: 10px;
  padding: 10px 20px;
  font-size: 13px;
}
</style>