<template>
  <q-layout view="hHh Lpr lFf">
    <q-header elevated class="bg-primary text-white">
      <q-toolbar>
        <q-toolbar-title> Workouts </q-toolbar-title>
        <q-space />
        <q-input
          dark
          dense
          standout
          v-model="search"
          input-class="text-right"
          placeholder="Buscar..."
        >
          <template v-slot:append>
            <q-icon name="search" />
          </template>
        </q-input>
      </q-toolbar>
    </q-header>

    <q-page-container>
      <q-page class="q-pa-md">
        <q-tabs
          v-model="tab"
          dense
          class="text-grey"
          active-color="primary"
          indicator-color="primary"
          align="left"
        >
          <q-tab name="workouts" label="Workouts" />
          <q-tab name="mine" label="Mine" />
          <q-tab name="programs" label="Programs" />
        </q-tabs>

        <q-separator />

        <q-tab-panels v-model="tab" animated>
          <q-tab-panel name="workouts">
            <div class="text-h6 q-mb-md">Workouts</div>

            <q-list bordered separator>
              <q-item v-ripple clickable>
                <q-item-section>
                  <q-item-label>Legs - Quad focus</q-item-label>
                </q-item-section>
                <q-item-section top side>
                  <div class="text-grey-8">
                    <q-btn size="12px" flat dense round icon="more_vert">
                      <q-menu>
                        <q-list>
                          <q-item clickable v-close-popup>
                            <q-item-section class="flex row">
                              <q-icon name="edit" />
                              Edit
                            </q-item-section>
                          </q-item>
                        </q-list>
                      </q-menu>
                    </q-btn>
                  </div>
                </q-item-section>
                <q-item-section top side>
                  <div class="text-grey-8">
                    <q-btn-dropdown size="12px" flat dense round dropdown-icon="more_vert">
                      <q-list>
                        <q-item clickable v-close-popup>
                          <q-item-section class="flex row">
                            <q-icon name="edit" />
                            Edit 2 asdjasdasd
                          </q-item-section>
                        </q-item>
                      </q-list>
                    </q-btn-dropdown>
                  </div>
                </q-item-section>
              </q-item>
            </q-list>
          </q-tab-panel>

          <q-tab-panel name="mine">
            <div class="text-h6 q-mb-md">Mis Rutinas</div>
            <p>Contenido de Mis Rutinas</p>
          </q-tab-panel>

          <q-tab-panel name="programs">
            <div class="text-h6 q-mb-md">Programas</div>
            <p>Contenido de Programas</p>
          </q-tab-panel>
        </q-tab-panels>
      </q-page>
    </q-page-container>
  </q-layout>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tab = ref('workouts');
const search = ref('');
</script>

<style>
/* Puedes añadir estilos personalizados aquí si lo necesitas */
</style>
