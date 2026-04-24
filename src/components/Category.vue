<template>
  <div>
    <h1>Appwrite Documents</h1>
   
    <div v-if="loading">Loading categories...</div>
    <div v-else-if="errorMessage" style="color: red;">
      {{ errorMessage }}
    </div>

    <ul v-else>
      <li v-for="item in documents" :key="item.$id">{{ item.name }}</li>
    </ul>
  </div>
</template>

<script>
import { ref, onMounted } from 'vue'
import { databases } from '@/lib/appwrite';

export default {
  name: 'AppwriteData',
  setup() {
    const documents = ref([])
    const loading = ref(true)
    const errorMessage = ref('')

    const fetchDocuments = async () => {
      try {
        loading.value = true
        errorMessage.value = ''
        
        // Fetch from Database ID and Collection ID
        const response = await databases.listDocuments('69eb1169000ff9b56311', 'category')
        documents.value = response.documents
      } catch (error) {
        console.error('Error fetching documents:', error)
        errorMessage.value = error.message || 'Failed to fetch documents. Are you logged in?'
      } finally {
        loading.value = false
      }
    }

    onMounted(() => {
      fetchDocuments()
    })

    return {
      documents,
      loading,
      errorMessage
    }
  }
}
</script>