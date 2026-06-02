<template>
  <!-- TODO [CRITÉRIO 11 e 12]:
  Monte o formulário de cadastro com os campos:
  - clienteNome (text)
  - servico (text)
  - data (date)
  - hora (time)
  - barbeiro (text)
  Use v-model em cada campo para fazer o binding com os dados reativos.
  O botão de envio deve chamar a função "cadastrarAgendamento"
  https://getbootstrap.com/docs/5.3/forms/overview/#overview
  https://vuejs.org/guide/essentials/forms.html#basic-usage
  -->
  <div class="container">
    <form @submit.prevent="cadastrarAgendamento">
    <div class="mb-3">
      <label class="form-label">Nome do Cliente</label>
      <input type="text" class="form-control" id="nome" v-model="info.clienteNome" required>
    </div>
    <div class="mb-3">
      <label class="form-label">Serviço</label>
      <input type="text" class="form-control" id="servico" v-model="info.servico">
    </div>
    <div class="mb-3">
      <label for="exampleInputEmail1" class="form-label">Data</label>
      <input type="date" class="form-control" id="data" v-model="info.data" required>
    </div>
    <div class="mb-3">
      <label class="form-label">Hora</label>
      <input type="time" class="form-control" id="hora" v-model="info.hora" required>
    </div>
    <div class="mb-3">
      <label class="form-label">Barbeiro</label>
      <input type="text" class="form-control" id="barbeiro" v-model="info.barbeiro">
    </div>
    <div class="d-flex gap-2">
      <button type="submit" class="btn btn-primary">Submit</button>

      <RouterLink :to="`/`" class="btn btn-outline-secondary">
            Cancelar
      </RouterLink>
    </div>
    
  </form>
  </div>
  
</template>

<script setup lang="ts">
import Agendamento from '@/interfaces/Agendamento';
import { criarAgendamento } from '@/services/agendamentoService';
import {ref} from 'vue'; 
import { useRouter } from 'vue-router'

const router = useRouter();

// Importar criarAgendamento do agendamentoService
// TODO [CRITÉRIO 3 e 11]:
// Crie um objeto reativo (ref) com os campos do formulário de cadastro
const info = ref({} as Agendamento)


// TODO [CRITÉRIO 10]:
// Implemente a função "cadastrarAgendamento".
// Ela deve:
// 1. Chamar criarAgendamento() passando os dados do formulário
// 2. Adicionar o agendamento retornado pela API à lista local
// 3. Limpar os campos do formulário após o envio
// 4. Redirecionar para a lista de agendamentos
async function cadastrarAgendamento() {
  // Implemente aqui
  await criarAgendamento({
    clienteNome: info.value.clienteNome,
    servico: info.value.servico,
    data: info.value.data,
    hora: info.value.hora,
    barbeiro: info.value.barbeiro,
    status: 'pendente'
  })
  info.value = ({} as Agendamento)
  router.push('/')
}
</script>