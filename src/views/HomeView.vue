<template>
  <div class="container">
    <h2 class="mb-4">📅 Agendamentos do Dia</h2>
    
    <!-- TODO
    Criar um router link para ir para tela de cadastro
    https://router.vuejs.org/guide/#App-vue
    -->
    <RouterLink to="/cadastro" class="mb-3 btn btn-dark">Cadastro</RouterLink>
    
    <!-- TODO [CRITÉRIO 4]:
    Use v-for para percorrer a lista de agendamentos e renderizar
    um componente AgendamentoCard para cada item.
    Não esqueça de passar o agendamento como prop e usar :key.
    https://vuejs.org/guide/essentials/list.html#v-for
    https://vuejs.org/guide/essentials/list.html#maintaining-state-with-key
    -->
    <div class="row g-5">
      <div v-for="agendamento in agendamentos" :key="agendamento.id"  class="col-12 col-sm-6 col-lg-3">
        <AgendamentoCard :agendamento="agendamento"/>
      </div>
    </div>
    
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import AgendamentoCard from '../components/AgendamentoCard.vue'
import type Agendamento from '../interfaces/Agendamento'
import { listarAgendamentos, criarAgendamento } from '../services/agendamentoService'

// TODO [CRITÉRIO 3]:
// Crie uma variável reativa (ref) para armazenar a lista de agendamentos.
const agendamentos = ref<Agendamento[]>([])

// TODO [CRITÉRIO 3 e 8]:
// Use onMounted para chamar a função que busca os agendamentos da API
// assim que a tela for carregada.
async function buscarAgendamentos() {
  const resposta = await listarAgendamentos()
  agendamentos.value = resposta
}

onMounted(buscarAgendamentos)
</script>