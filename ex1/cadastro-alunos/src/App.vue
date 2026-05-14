<template>
  <div class="container">

    <h1>Cadastro de Alunos</h1>

    <!-- Interpolação -->
    <p>Total de alunos: {{ alunos.length }}</p>

    <!-- Formulário sempre visível -->
    <div class="formulario">

      <h2>Cadastrar Aluno</h2>

      <!-- v-model -->
      <div>
        <label>Nome:</label>
        <input
          type="text"
          v-model="nome"
          placeholder="Digite o nome"
        />
      </div>

      <div>
        <label>Matrícula:</label>
        <input
          type="text"
          v-model="matricula"
          placeholder="Digite a matrícula"
        />
      </div>

      <div>
        <label>Curso:</label>
        <input
          type="text"
          v-model="curso"
          placeholder="Digite o curso"
        />
      </div>

      <div>
        <label>
          <input
            type="checkbox"
            v-model="ativo"
          />
          Aluno ativo
        </label>
      </div>

      <button @click="salvar">
        Salvar
      </button>

    </div>

    <!-- v-if -->
    <ul v-if="alunos.length > 0">

      <!-- v-for -->
      <li
        v-for="(aluno, index) in alunos"
        :key="aluno.id"
      >
        #{{ index + 1 }} —
        {{ aluno.nome }} |
        {{ aluno.matricula }} |
        {{ aluno.curso }} |
        {{ aluno.ativo ? 'Ativo' : 'Inativo' }}

        <button @click="excluir(aluno.id)">
          Excluir
        </button>
      </li>

    </ul>

    <!-- v-else -->
    <p v-else>
      Nenhum aluno cadastrado ainda.
    </p>

  </div>
</template>

<script setup>
import { ref } from 'vue'

// Lista de alunos
const alunos = ref([])

// Campos do formulário
const nome = ref('')
const matricula = ref('')
const curso = ref('')
const ativo = ref(true)

// CREATE
function salvar() {

  // Validação simples
  if (
    nome.value === '' ||
    matricula.value === '' ||
    curso.value === ''
  ) {
    alert('Preencha todos os campos!')
    return
  }

  // CREATE
  alunos.value.push({
    id: Date.now(),
    nome: nome.value,
    matricula: matricula.value,
    curso: curso.value,
    ativo: ativo.value
  })
}

// DELETE
function excluir(id) {

  alunos.value = alunos.value.filter(
    aluno => aluno.id !== id
  )
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background-color: #f2f2f2;
}

.container {
  width: 700px;
  margin: 30px auto;
  background: white;
  padding: 20px;
  border-radius: 10px;
}

h1 {
  margin-bottom: 10px;
}

.formulario {
  margin-top: 20px;
  margin-bottom: 20px;
  padding: 15px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

.formulario div {
  margin-bottom: 10px;
}

input[type="text"] {
  width: 100%;
  padding: 8px;
}

button {
  margin-right: 10px;
  padding: 8px 12px;
  cursor: pointer;
}

ul {
  margin-top: 20px;
  padding: 0;
}

li {
  list-style: none;
  margin-bottom: 10px;
  background: #f7f7f7;
  padding: 10px;
  border-radius: 5px;
}
</style>