<script setup>
import { ref } from 'vue'

const questions = [
  {texte:"Quelle est ton équipe de foot préférée ?", choix:["PSG", "Bordeaux", "Marseille", "Dijon"], bonne: 0},
  {texte:"Où as tu rencontré Maman ?", choix:["A la piscine", "Dans un parc", "Au centre équestre", "Dans la rue"], bonne: 2},
  {texte:"Qu'est ce qui t'a fait craquer chez Maman ?", choix:["Suivant ->"], bonne: 0},
  {texte:"Quand est ce que ton premier fiston est né ?", choix:["30/04/2005", "23/08/2005", "28/07/2006", "28/07/2005"], bonne: 3},
  {texte:"Quel est son film d'animation préféré ?", choix:["Bambi", "Cars", "Blanche Neige", "Ratatouille"], bonne: 1},
  {texte:"Quand est ce que ton deuxième fiston est né ?", choix:["12/01/2013", "09/09/2010", "23/11/2008", "17/07/2007"], bonne: 1},
  {texte:"Quel est son jeu vidéo préféré ?", choix:["FIFA 27", "Fortnite", "GTA VI", "Grand Turismo"], bonne: 1},
  {texte:"Penses-tu être un bon PAPA ?", choix:["OUI", "Bien sûr", "Absolument", "Oui je suis le meilleur papa au monde"], bonne: 3}
]

const index = ref(0)
const score = ref(0)
const index2 = ref(0)

function reponse(i){
  if(i === questions[index.value].bonne){
    score.value ++
  }
  index.value ++
}
</script>

<template>
  <div id="quiz">
    <div v-if="index2 <= 0">
      <p>Coucou papa bienvenue dans ce mini quiz pour te rappeler les choses que tu as faites jusqu'à maintenant</p>
      <p>Profite de ce mini jeu 🥰</p>
      <button
        id="bouton"
        @click="index2 += 1"
      >
        Suite
      </button>
    </div>
    <Transition name="fondu" mode="out-in">
      <div v-if="index < questions.length && index2 > 0" :key="index">
        <h1 id="texte">{{ questions[index].texte }}</h1>
        <div id="choix">
          <button
            v-for="(choix, i) in questions[index].choix"
            :key="choix"
            @click="reponse(i)"
            id="bouton"
          >
            {{ choix }}
          </button>
        </div>
      </div>
      <div v-else-if="index2 > 0" key="fin">
        <h2>Merci d'avoir joué</h2>
        <p>Maintenant juste une petite vidéo pour finir</p>
        <p>Encore joyeux anniversaire mon papa ❤️</p>
        <iframe
          src="https://www.youtube.com/embed/dR7JWnURLKQ"
          title="Video pour mon papa"
          allowfullscreen
        ></iframe>
      </div>
    </Transition>
    <p id="score">Score : {{ score }} / {{ questions.length }}</p>
  </div>
</template>

<style scoped>
#quiz{
  min-height: 100vh;
  min-height: 100dvh;
  width: 100%;
  box-sizing: border-box;
  padding: clamp(12px, 4vw, 20px);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(90deg, #0042aa, #3a88fe, #65a0ff);
  background-size: 300% 100%;
  animation: bouge 6s ease-in-out infinite alternate;
}
#quiz > div{
  width: 100%;
  max-width: 700px;
}
#texte{
  text-decoration: underline;
  color: white;
  font-weight: bold;
  font-size: clamp(1.4rem, 5vw, 2.5rem);
  overflow-wrap: break-word;
}
h2{
  font-size: clamp(1.5rem, 6vw, 2.2rem);
}
.fondu-enter-active,
.fondu-leave-active{
  transition: opacity 0.5s ease;
}
.fondu-enter-from,
.fondu-leave-to {
  opacity: 0;
}
#choix{
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}
#bouton{
  padding: 12px;
  border-radius: 12px;
  border: none;
  font-weight: bold;
  font-size: clamp(1rem, 4vw, 1.25rem);
  color: white;
  background-color: black;
  transition: 0.5s;
  overflow-wrap: break-word;
}
#bouton:only-child{
  grid-column: 1/-1;
  justify-self: center;
}
#bouton:hover{
  cursor: pointer;
  background-color: rgb(56, 56, 56);
  transform: scale(1.05);
  transition: 0.5s;
}
#score{
  font-size: clamp(1rem, 4vw, 1.25rem);
  font-weight: bold;
  font-style: italic;
  color: white;
}
p{
  font-size: clamp(1.1rem, 5vw, 1.9rem);
  font-weight: bold;
}
iframe{
  width: 100%;
  max-width: 600px;
  aspect-ratio: 9 / 16;
  border: none;
  border-radius: 12px;
}

@keyframes bouge{
  0%{
    background-position: 0% 50%;
  }
  100%{
    background-position: 100% 50%;
  }
}

@media (max-width: 600px){
  #choix{
    grid-template-columns: 1fr;
  }
  #bouton:hover{
    transform: none;
  }
}
</style>