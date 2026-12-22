<script setup>
import { ref, computed } from 'vue'

const words = [
  { topic: 'Техника', word: 'КОМПЬЮТЕР' },
  { topic: 'Техника', word: 'ТЕЛЕФОН' },
  { topic: 'Техника', word: 'ТЕЛЕВИЗОР' },
  { topic: 'Техника', word: 'ХОЛОДИЛЬНИК' },
  { topic: 'Техника', word: 'НАУШНИКИ' },
  { topic: 'Техника', word: 'ПРИНТЕР' },
  { topic: 'Техника', word: 'МИКРОВОЛНОВКА' },
  { topic: 'Техника', word: 'ПЫЛЕСОС' },
  { topic: 'Техника', word: 'КАМЕРА' },

  { topic: 'Природа', word: 'ВОДОПАД' },
  { topic: 'Природа', word: 'ГОРА' },
  { topic: 'Природа', word: 'ОЗЕРО' },
  { topic: 'Природа', word: 'ЛЕС' },
  { topic: 'Природа', word: 'ПУСТЫНЯ' },
  { topic: 'Природа', word: 'ВОЛНА' },
  { topic: 'Природа', word: 'ГРОЗА' },
  { topic: 'Природа', word: 'ТАЙГА' },
  { topic: 'Природа', word: 'БУЕРАК' },

  { topic: 'Космос', word: 'СПУТНИК' },
  { topic: 'Космос', word: 'КОМЕТА' },
  { topic: 'Космос', word: 'ПЛАНЕТА' },
  { topic: 'Космос', word: 'РАКЕТА' },
  { topic: 'Космос', word: 'ТЕЛЕСКОП' },
  { topic: 'Космос', word: 'ОРБИТА' },
  { topic: 'Космос', word: 'ЛУНОХОД' },
  { topic: 'Космос', word: 'ЗВЕЗДА' },
  { topic: 'Космос', word: 'МЕРИДИАН' },

  { topic: 'Еда', word: 'БЛИНЫ' },
  { topic: 'Еда', word: 'ПЕЛЬМЕНИ' },
  { topic: 'Еда', word: 'ПИРОГ' },
  { topic: 'Еда', word: 'СУП' },
  { topic: 'Еда', word: 'КАША' },
  { topic: 'Еда', word: 'ОВОЩИ' },
  { topic: 'Еда', word: 'СЫРНИКИ' },
  { topic: 'Еда', word: 'КАРТОШКА' },
  { topic: 'Еда', word: 'ШАШЛЫК' },
  { topic: 'Еда', word: 'ВАРЕНИКИ' },

  { topic: 'Животные', word: 'БЕЛКА' },
  { topic: 'Животные', word: 'ЛИСА' },
  { topic: 'Животные', word: 'ТИГР' },
  { topic: 'Животные', word: 'ВОЛК' },
  { topic: 'Животные', word: 'СЛОН' },
  { topic: 'Животные', word: 'ДРОЗД' },
  { topic: 'Животные', word: 'ЛЕОПАРД' },
  { topic: 'Животные', word: 'РОСОМАХА' },
  { topic: 'Животные', word: 'ЕНОТ' },

  { topic: 'Города', word: 'ВОЛГОГРАД' },
  { topic: 'Города', word: 'КАЗАНЬ' },
  { topic: 'Города', word: 'МОСКВА' },
  { topic: 'Города', word: 'СОЧИ' },
  { topic: 'Города', word: 'ТУЛА' },
  { topic: 'Города', word: 'УФА' },
  { topic: 'Города', word: 'РЯЗАНЬ' },
  { topic: 'Города', word: 'САМАРА' },
  { topic: 'Города', word: 'ПЕРМЬ' },
  { topic: 'Города', word: 'ТВЕРЬ' },

  { topic: 'Спорт', word: 'ХОККЕЙ' },
  { topic: 'Спорт', word: 'ФУТБОЛ' },
  { topic: 'Спорт', word: 'БОКС' },
  { topic: 'Спорт', word: 'ЛЫЖИ' },
  { topic: 'Спорт', word: 'БИАТЛОН' },

  { topic: 'Музыка', word: 'ГИТАРА' },
  { topic: 'Музыка', word: 'ФОРТЕПИАНО' },
  { topic: 'Музыка', word: 'СКРИПКА' },
  { topic: 'Музыка', word: 'БУБНОВКА' },
  { topic: 'Музыка', word: 'РОЯЛЬ' },
  { topic: 'Музыка', word: 'ФЛЕЙТА' },
  { topic: 'Музыка', word: 'БУБНИК' },
  { topic: 'Музыка', word: 'ОПЕРА' },

  { topic: 'Погода', word: 'МОРОЗ' },
  { topic: 'Погода', word: 'ТЕПЛО' },
  { topic: 'Погода', word: 'ГРАД' },
  { topic: 'Погода', word: 'ТУМАН' },
  { topic: 'Погода', word: 'ДОЖДЬ' },
  { topic: 'Погода', word: 'ВЬЮГА' },
  { topic: 'Погода', word: 'ЗАМОРОЗКИ' },
  { topic: 'Погода', word: 'РОСА' },
  { topic: 'Погода', word: 'ЗАСУХА' },

  { topic: 'Профессии', word: 'ПОВАР' },
  { topic: 'Профессии', word: 'ВРАЧ' },
  { topic: 'Профессии', word: 'УЧИТЕЛЬ' },
  { topic: 'Профессии', word: 'ПОЖАРНЫЙ' },
  { topic: 'Профессии', word: 'ПОЛИЦЕЙСКИЙ' },
  { topic: 'Профессии', word: 'СТРОИТЕЛЬ' },
  { topic: 'Профессии', word: 'ПОЧТАЛЬОН' },
  { topic: 'Профессии', word: 'ВОДИТЕЛЬ' },
  { topic: 'Профессии', word: 'АГРОНОМ' },
  { topic: 'Профессии', word: 'ШВЕЯ' }
]

const sectors = [100, 200, 300, 500, 700, 900, 1000, 1500, 2000, 'ПРИЗ']

const letters = ['А','Б','В','Г','Д','Е','Ё','Ж','З','И','Й','К','Л','М','Н','О','П','Р','С','Т','У','Ф','Х','Ц','Ч','Ш','Щ','Ъ','Ы','Ь','Э','Ю','Я']

const word = ref('')
const topic = ref('')
const guessed = ref([])
const score = ref(0)
const mistakes = ref(0)
const spun = ref(false)
const currentPoints = ref(0)
const gameOver = ref(false)
const isPrize = ref(false)
const catPhoto = ref('')    
const cats = ['/cats/cat1.jpg', '/cats/cat2.jpg', '/cats/cat3.jpg', '/cats/cat4.jpg', '/cats/cat5.jpg', '/cats/cat6.jpg', '/cats/cat7.jpg', '/cats/cat8.jpg', '/cats/cat9.jpg', '/cats/cat10.jpg', '/cats/cat11.jpg']
const warning = ref('')

const cells = computed(() => {
  let arr = []
  for (let i = 0; i < word.value.length; i++) {
    if (guessed.value.includes(word.value[i])) {
      arr.push(word.value[i])
    } else {
      arr.push('')
    }
  }
  return arr
})

const win = computed(() => {
  for (let i = 0; i < word.value.length; i++) {
    if (!guessed.value.includes(word.value[i])) {
      return false
    }
  }
  return true
})

const message = computed(() => {
  if (win.value) {
    return 'Победа! Ваш счёт: ' + score.value + ' очков'
  }
  if (gameOver.value) {
    return 'Вы проиграли. Загаданное слово: ' + word.value
  }
  if (spun.value && isPrize.value) {
    return 'Вам выпал сектор «Приз», держите котика!'
  }
  if (spun.value) {
    return 'Выпало ' + currentPoints.value + ' очков. Называйте букву!'
  }
  return 'Крутите барабан!'
})

function startGame() {
  let i = Math.floor(Math.random() * words.length)
  word.value = words[i].word
  topic.value = words[i].topic
  guessed.value = []
  score.value = 0
  mistakes.value = 0
  spun.value = false
  currentPoints.value = 0
  gameOver.value = false
  isPrize.value = false
  catPhoto.value = ''
  warning.value = ''
}

function spin() {
  let sector = sectors[Math.floor(Math.random() * sectors.length)]
  if (sector === 'ПРИЗ') {
    isPrize.value = true
    currentPoints.value = 0
    catPhoto.value = cats[Math.floor(Math.random() * cats.length)]
  } else {
    isPrize.value = false
    currentPoints.value = sector
  }
  spun.value = true
}

function pickLetter(letter) {
  if (!spun.value) {
    warning.value = 'Сначала крутите барабан!'
    return
  }
  if (guessed.value.includes(letter)) {
    return
  }
  warning.value = ''
  guessed.value.push(letter)
  spun.value = false

  // считаем, сколько раз буква встречается в слове
  let count = 0
  for (let i = 0; i < word.value.length; i++) {
    if (word.value[i] === letter) {
      count++
    }
  }

  if (count > 0) {
    score.value += currentPoints.value * count
  } else {
    mistakes.value++
    if (mistakes.value >= 3) {
      gameOver.value = true
    }
  }
}

startGame()
</script>


<template>
  <div class="game">
    <h1>Поле чудес</h1>

    <div class="board">
      <div class="topic">Тема: {{ topic }}</div>
      <div class="cells">
        <span class="cell" v-for="(c, i) in cells" :key="i">{{ c }}</span>
      </div>
    </div>

    <div class="info">
      <span>Очки: {{ score }}</span>
      <span>Ошибки: {{ mistakes }} из 3</span>
    </div>

    <div class="drum">
      <button class="drum-btn" @click="spin" :disabled="spun || win || gameOver">
        Крутить барабан
      </button>
    </div>

    <div class="keyboard">
      <button
        class="key"
        v-for="l in letters"
        :key="l"
        :disabled="guessed.includes(l) || win || gameOver"
        @click="pickLetter(l)"
      >{{ l }}</button>
    </div>

    <p class="message">{{ message }}</p>
    <div class="prize" v-if="isPrize && spun">
      <img :src="catPhoto" class="prize-img" alt="Приз — котик">
    </div>

    <p class="warning" v-if="warning">{{ warning }}</p>


    <button class="restart" v-if="win || gameOver" @click="startGame">
      Новая игра
    </button>
  </div>
</template>
