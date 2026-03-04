<script setup>
import {ref, computed} from 'vue';
const modoOscuro= ref(false)
const cambioTema= ()=>{
  modoOscuro.value = !modoOscuro.value;
   document.body.classList.toggle('night-mode', modoOscuro.value);
}

const pocionSeleccionada= ref(null)
const pociones= ref([
  {id: 1, nombre: 'Poción de curación', tipo:'healing', icon: '💊'},
  {id: 2, nombre: 'Veneno Mortal', tipo:'poison', icon: '💀'},
  {id: 3, nombre: 'Elixir de Energía', tipo:'energy', icon:'🔋'}
]);
const seleccionarPocion = (id) => {
  pocionSeleccionada.value = id
}

const colorLiquido = ref('#6366f1');
const tamanoCaldero = ref(100);
const intensidadFuego= ref();
const tamanoLetra= ref();

const boxStyles= computed(()=>{
  const glowSize= intensidadFuego.value * 10
  return {
    width: `${tamanoCaldero.value}px`,
    height: `${tamanoCaldero.value}px`,
    fontSize: `${tamanoLetra.value}px`,
    backgroundColor: colorLiquido.value,
    boxShadow: `0 0 ${glowSize}px ${colorLiquido.value}`,
    transition: 'all 0.4s ease'
  }
});
</script>

<template>
  <div class="lab-container" :class="{'night-mode': modoOscuro}">
    <header>
      <h1>El Alquimista de Vue 🧪</h1>
    </header>
    <section>
      <h2>🌓 Control de iluminación</h2>
      <button class="btn btn-primary" @click="cambioTema">
        Presiona el botón para: {{ modoOscuro ? 'Encender luces 💡' : 'Apagar luces' }}
      </button>
    </section>
    <section>
      <h2>Inventario de Pociones</h2>
      <div class="potion-grid">
        <div v-for="pocion in pociones":key="pocion.id" class="potion-item" :class="[`potion-${pocion.tipo}`,{ 'is-selected': pocion.id === pocionSeleccionada }]"
          @click="seleccionarPocion(pocion.id)">
          <div style="font-size: 2rem;">
            {{ pocion.icon }}
          </div>
          <h4>{{ pocion.nombre }}</h4>
          <small>Tipo: {{ pocion.tipo }}</small>
        </div>
      </div>
    </section>
    <section>
      <h2>El Caldero Maestro</h2>
      <div class="cauldron-box ">
          <div class="controls-group">
            <div class="control-group">
              <label>Color del Líquido: {{colorLiquido }}</label>
              <input type="color" v-model="colorLiquido">
            </div>
            <div class="control-group">
              <label>Tamaño del Caldero: {{ tamanoCaldero }}px</label>
              <input type="range" v-model="tamanoCaldero" min="100" max="300">
            </div>
            <div class="control-group">
              <label>Intensidad del Fuego: {{intensidadFuego }}</label>
              <input type="range" v-model="intensidadFuego" min="0" max="10">
            </div>
            <div class="control-group">
            <label>Tamaño Letra: {{tamanoLetra }}px</label>
            <input type="range" v-model="tamanoLetra" min="16" max="30">
          </div>
          </div>
          <div class="cauldron-preview" :style="boxStyles">Caldero</div>
      </div>
    </section>
  </div>
</template>

<style scoped>

</style>
