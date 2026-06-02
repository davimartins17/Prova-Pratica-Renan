<template>
  <div class="container">
    
    
    <!-- TODO [CRITÉRIO 4]:
    Use v-if para exibir as informações do agendamento apenas quando ele
    tiver sido carregado (ou seja, quando a variável não for null).
    Exiba todos os campos: clienteNome, servico, data, hora, barbeiro e status.
    Adicione um botão "Voltar" que leva de volta para a rota '/'.
    -->
    <div v-if="agendamento !== null" class="col-12">
      <div class="d-flex justify-content-between align-items-center mb-4">
        <h2>Detalhes do Agendamento {{ agendamento.id }}</h2>
        <RouterLink to="/" class="btn btn-outline-secondary">
          Voltar
        </RouterLink>
      </div>
      <div class="card">
        <div class="card-header bg-dark text-white">
          📋 Dados do Agendamento
        </div>
        <div class="card-body">
          <h1 class="card-title">Nome do Cliente: {{ agendamento.clienteNome }}</h1>
          <p>Serviço: {{agendamento.servico }}</p>
          <p class="d-flex align-items-center gap-2">Data do Serviço {{ agendamento.data }}</p>
          <p class="d-flex align-items-center gap-2">Hora do Serviço {{ agendamento.hora }}</p>
          <p class="d-flex align-items-center gap-2">Barbeiro {{ agendamento.barbeiro }}</p>
          <span v-if="(agendamento.status) === 'confirmado' " class="badge text-bg-success">Confirmado</span>
          <span v-if="(agendamento.status) === 'pendente' " class="badge text-bg-warning">Pendente</span>
          <span v-if="(agendamento.status) === 'cancelado' " class="badge text-bg-danger">Cancelado</span>
        </div>
      </div>
    </div>
    <div v-else>
      <div
      class="d-flex flex-column align-items-center justify-content-center text-center py-5"
      style="min-height: 80vh;"
      >
      <i class="bi bi-vinyl display-1 text-warning mb-3"></i>
      <h1 class="display-1 fw-bold text-dark">404</h1>
      <h3 class="text-muted mb-3">Esse Agendamento não existe!</h3>
      <p class="text-muted mb-4">
        A página que você tentou acessar não foi encontrada.<br />
        Verifique o endereço ou volte para o site.
      </p>
      
      <div class="d-flex gap-3 flex-wrap justify-content-center">
        <RouterLink to="/" class="btn btn-warning btn-lg fw-bold px-4">
          <i class="bi bi-house me-2"></i>Voltar para Home
        </RouterLink>
      </div>
      
    </div>
  </div>
</div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import type Agendamento from '../interfaces/Agendamento'
import { buscarAgendamentoPorId } from '../services/agendamentoService'

const route = useRoute()
const router = useRouter()

// TODO [CRITÉRIO 3]:
// Crie uma variável reativa (ref) para armazenar o agendamento carregado.
// O tipo deve ser "Agendamento"
const agendamento = ref({} as Agendamento)
// TODO [CRITÉRIO 3, 7 e 9]:
// Use onMounted para buscar o agendamento pelo ID da rota.
// O ID está disponível em: route.params.id
// Lembre-se de converter o ID para number (as number) antes de usar.
async function buscarAgendamento() {
  const id = route.params.id as string;
  
  const resp = await buscarAgendamentoPorId(id)
  agendamento.value = resp
}

onMounted(buscarAgendamento)
</script>