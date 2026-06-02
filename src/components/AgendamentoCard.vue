<template>
  <!-- TODO [CRITÉRIO 4 e 12]:
  Monte o card do agendamento usando Bootstrap.
  Exiba: clienteNome, servico, data, hora e barbeiro.
  Use v-if para exibir o badge de status com cores diferentes:
  - confirmado → badge verde (bg-success)
  - pendente   → badge amarelo (bg-warning)
  - cancelado  → badge vermelho (bg-danger)
  Adicione um botão "Ver detalhes" que navega para /agendamento/:id
  https://getbootstrap.com/docs/5.3/components/card/#titles-text-and-links
  https://router.vuejs.org/guide/#App-vue
  -->
  <div class="card">
    <div class="card-body">
      <h5 class="card-title">{{agendamento.clienteNome}}</h5>
      <h6 class="card-subtittle mb-2 text-body-secondary"> {{ agendamento.servico }}</h6>
      <p class="card-text">{{agendamento.data}} às {{ agendamento.hora }}</p>
      <p class="card-text">{{ agendamento.barbeiro }}</p>
      <span v-if="(agendamento.status) === 'confirmado' " class="badge text-bg-success">Confirmado</span>
      <span v-if="(agendamento.status) === 'pendente' " class="badge text-bg-warning">Pendente</span>
      <span v-if="(agendamento.status) === 'cancelado' " class="badge text-bg-danger">Cancelado</span>
      <br>

      <RouterLink :to="`/agendamento/${agendamento.id}`" class="mt-2 btn btn-dark">Ver Detalhes</RouterLink>
      
    </div>
  </div>
  
</template>

<script setup lang="ts">
import type Agendamento from '../interfaces/Agendamento'
import { useRouter } from 'vue-router'
import { type PropType } from 'vue';


// TODO [CRITÉRIO 5]:
// Declare a prop "agendamento" do tipo Agendamento.
// Ela será passada pelo componente pai (HomeView) para este componente.
defineProps({
  agendamento: {
    type: Object as PropType<Agendamento>,
      required: true
    }
  })
  
  
  const router = useRouter()
  
  // TODO [CRITÉRIO 6 e 7]:
  // Implemente a função "verDetalhes" que navega para a rota /agendamento/:id
  // usando o id do agendamento recebido via prop.
  function verDetalhes() {
    // Implemente aqui
  }
</script>