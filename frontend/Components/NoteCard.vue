<template>
  <div class="bg-gradient-to-r from-sky-100 to-blue-100 p-4 rounded-xl shadow-md transition-transform hover:scale-[1.01]">
    <div class="flex justify-between items-start">
      <div>
        <h2 class="font-semibold text-lg text-gray-800 mb-2">{{ localNote.title }}</h2>

        <p class="text-sm text-gray-700">
          🟢 เวลาเข้า: {{ formatDate(note.created_at) }}
        </p>

        <p class="text-sm text-gray-700" v-if="localNote.checkout">
          🔴 เวลาออก: {{ (localNote.checkout) }}
        </p>

        <p v-else class="text-sm text-yellow-600 italic">ยังไม่ลงเวลาออก</p>
      </div>

      <div class="text-right">
        <button
          @click="markCheckout"
          class="bg-red-500 hover:bg-red-600 text-white text-sm px-3 py-1 rounded mb-1"
          title="ลงเวลาออก"
          v-if="!localNote.checkout"
        >
          ลงเวลาออก
        </button>

        <p v-if="showConfirmation" class="text-green-600 text-sm">✅ ลงเวลาออกแล้ว</p>

        <button
          @click="$emit('delete', localNote.id)"
          class="text-red-500 text-sm hover:text-red-700 hover:underline transition mt-1 block"
          title="ลบรายการนี้"
        >
          ลบ
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const props = defineProps({ note: Object })
const emit = defineEmits(['delete', 'checkout'])

const localNote = reactive({ ...props.note })
const showConfirmation = ref(false)

function formatDate(dateStr) {
  const d = new Date(dateStr)
  return (
    d.getFullYear() + '-' +
    String(d.getMonth() + 1).padStart(2, '0') + '-' +
    String(d.getDate()).padStart(2, '0') + ' ' +
    String(d.getHours()).padStart(2, '0') + ':' +
    String(d.getMinutes()).padStart(2, '0') + ':' +
    String(d.getSeconds()).padStart(2, '0')
  )
}

function markCheckout() {
   const now = new Date()
  const formatted = formatDate(now)
  localNote.checkout = formatted

  emit('checkout', {
    id: localNote.id,
    checkout: now.toISOString() // ✅ ส่ง timestamp ให้ backend
  })

  showConfirmation.value = true
  setTimeout(() => {
    showConfirmation.value = false
  }, 3000)
}

</script>
