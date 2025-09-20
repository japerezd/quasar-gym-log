<template>
  <q-page padding>
    <!-- Ejercicio: Standing Calf Raise -->
    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Standing Calf Raise</div>
        <q-badge color="teal">Single calf</q-badge>
        <q-badge class="q-ml-sm">10-14 reps</q-badge>
      </q-card-section>

      <q-separator />

      <!-- Tabla Warm-up -->
      <q-card-section>
        <div class="text-subtitle1">Warm-up</div>
        <q-table :rows="warmupRows" :columns="columns" hide-pagination flat />
      </q-card-section>
    </q-card>

    <!-- Ejercicio: Stiff-Legged Deadlift -->
    <q-card>
      <q-card-section>
        <div class="text-h6">Stiff-Legged Deadlift</div>
        <q-badge>5-7 reps</q-badge>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup lang="ts">
const columns = [
  { name: 'set', label: 'Set', field: 'set' },
  { name: 'kg', label: 'kg', field: 'kg' },
  { name: 'reps', label: 'Reps', field: 'reps' },
];

const warmupRows = [
  { set: 'PR', kg: '35 kg', reps: '12 reps' },
  { set: '1', kg: '', reps: '' },
  { set: '2', kg: '35 kg', reps: '10 reps' },
  { set: '3', kg: '30 kg', reps: '11 reps' },
];
</script>
