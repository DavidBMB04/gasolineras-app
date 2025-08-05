<template>
  <div class="gasolinera-app">
    <h1>Gasolineras Cercanas y Baratas</h1>
    <p>Esta aplicación busca las gasolineras más cercanas y más baratas a tu ubicación, con la opción de filtrar los resultados.</p>

    <div class="filtros-seccion">
      <h2>Filtrar Resultados</h2>
      <div class="form-group">
        <label for="carburante">Tipo de Carburante:</label>
        <select id="carburante" v-model="filtroCarburante">
          <option value="">Todos</option>
          <option v-for="carburante in tiposCarburante" :key="carburante" :value="carburante">
            {{ carburante }}
          </option>
        </select>
      </div>
      <div class="form-group">
        <label for="rotulo">Filtrar por Marca:</label>
        <input type="text" id="rotulo" v-model="filtroRotulo" placeholder="Ej: Repsol, BP...">
      </div>
    </div>
    
    <div v-if="gasolinerasFiltradas.length > 0" class="resultados-seccion">
      <h2>Resultados de la Búsqueda ({{ gasolinerasFiltradas.length }})</h2>
      <div class="lista-resultados">
        <div v-for="gasolinera in gasolinerasFiltradas" :key="gasolinera['IDEESS']" class="tarjeta-gasolinera">
          <h3>{{ gasolinera['Rótulo'] }}</h3>
          <p><strong>Dirección:</strong> {{ gasolinera['Dirección'] }}, {{ gasolinera['Localidad'] }}</p>
          <p v-if="gasolinera['Precio Gasolina 95 E5'] > 0"><strong>Precio Gasolina 95 E5:</strong> {{ gasolinera['Precio Gasolina 95 E5'] }} €</p>
          <p v-if="gasolinera['Precio Gasolina 98 E5'] > 0"><strong>Precio Gasolina 98 E5:</strong> {{ gasolinera['Precio Gasolina 98 E5'] }} €</p>
          <p v-if="gasolinera['Precio Gasóleo A'] > 0"><strong>Precio Gasóleo A:</strong> {{ gasolinera['Precio Gasóleo A'] }} €</p>
          <p><strong>Horario:</strong> {{ gasolinera['Horario'] }}</p>
        </div>
      </div>
    </div>
    
    <div v-else>
      <p>No se encontraron gasolineras con los filtros aplicados.</p>
    </div>
  </div>
</template>

<script>
import { onMounted, ref, computed } from 'vue';
import axios from 'axios';

export default {
  setup() {
    const lat = ref(null);
    const lon = ref(null);
    const gasolineras = ref([]);
    const filtroCarburante = ref('');
    const filtroRotulo = ref('');

    // Para obtener todos los tipos de carburante únicos de la lista
    const tiposCarburante = computed(() => {
      const tipos = new Set();
      gasolineras.value.forEach(gasolinera => {
        if (gasolinera['Precio Gasolina 95 E5'] && parseFloat(gasolinera['Precio Gasolina 95 E5'].replace(',', '.')) > 0) tipos.add('Precio Gasolina 95 E5');
        if (gasolinera['Precio Gasolina 98 E5'] && parseFloat(gasolinera['Precio Gasolina 98 E5'].replace(',', '.')) > 0) tipos.add('Precio Gasolina 98 E5');
        if (gasolinera['Precio Gasóleo A'] && parseFloat(gasolinera['Precio Gasóleo A'].replace(',', '.')) > 0) tipos.add('Precio Gasóleo A');
      });
      return Array.from(tipos).sort();
    });

    // Filtra las gasolineras basándose en los filtros del usuario
    const gasolinerasFiltradas = computed(() => {
      let listaFiltrada = gasolineras.value;

      if (filtroRotulo.value) {
        listaFiltrada = listaFiltrada.filter(g =>
          g['Rótulo'].toLowerCase().includes(filtroRotulo.value.toLowerCase())
        );
      }

      if (filtroCarburante.value) {
        listaFiltrada = listaFiltrada.filter(g =>
          parseFloat(g[filtroCarburante.value].replace(',', '.')) > 0
        );
      }
      return listaFiltrada;
    });

    const fetchData = async () => {
      const apiUrl = `https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/EstacionesTerrestres/`;
      try {
        const response = await axios.get(apiUrl);
        gasolineras.value = response.data.ListaEESSPrecio;
      } catch (error) {
        console.error('Error al obtener los datos de la API:', error);
      }
    };

    onMounted(() => {
      if ("geolocation" in navigator) {
        navigator.geolocation.getCurrentPosition(position => {
          lat.value = position.coords.latitude;
          lon.value = position.coords.longitude;
          fetchData();
        });
      } else {
        fetchData();
      }
    });

    return {
      filtroCarburante,
      filtroRotulo,
      tiposCarburante,
      gasolinerasFiltradas
    };
  }
}
</script>

<style>
.gasolinera-app {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 60px;
}
.filtros-seccion {
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  width: 80%;
  max-width: 600px;
  background-color: #f0f0f0;
}
.form-group {
  margin-bottom: 15px;
}
.form-group label {
  margin-right: 10px;
  font-weight: bold;
}
.resultados-seccion {
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
  width: 80%;
  max-width: 600px;
}
.lista-resultados {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.tarjeta-gasolinera {
  background-color: #f9f9f9;
  padding: 15px;
  border-radius: 5px;
  text-align: left;
}
</style>