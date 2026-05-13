<script setup>
import BaseModal from '@/components/Teams/BaseModal.vue'
import { ref } from 'vue'
import { useTeamStore } from '@/stores/TeamStore'

let team = useTeamStore()
let showModal = ref(false)
</script>

<template>
  <button
    class="bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded disabled:bg-gray-400"
    :disabled="!team.spotsReaming"
    @click="showModal = true"
  >
    Add Member ({{ team.spotsReaming }} Spots Left)
  </button>

  <teleport to="body">
    <BaseModal :show="showModal" @close="showModal = false">
      <template #default>
        <p>Need to add a new member to your team?</p>

        <form class="mt-6">
          <div class="flex">
            <input type="email" placeholder="Email Address..." class="flex-1" />
            <button>Add</button>
          </div>
        </form>
      </template>
    </BaseModal>
  </teleport>
</template>

<style scoped></style>
