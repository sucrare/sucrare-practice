<script setup lang="ts">
import { ref } from 'vue'

interface Item {
    name: string
    price: number
    id: number
}

const items = ref<Item[]>([
    { name: 'たまご', price: 100, id: 1},
    { name: 'りんご', price: 160, id: 2}
])
const newItemName = ref('')
const newItemPrice = ref(0)

let nextId = 3

const addItem = () => {
    
    items.value.push({ name: newItemName.value, price: newItemPrice.value, id: nextId++})
}

const deleteItem= (id: number) => {
    items.value = items.value.filter((item) => item.id !== id)
}
</script>

<template>
  <div>
    <div>ItemList</div>
    <ul>
        <li v-for="item in items" :key = "item.id" :class="{ over500: item.price >= 500}">
            <div>名前: {{  item.name  }}</div>
            <div>{{ item.price }}円</div>
            <button @click="deleteItem(item.id)">削除</button>
        </li>
    </ul>
    <div>
        <label>
            名前
            <input v-model="newItemName" type="text" />
        </label>
        <label>
            価格
            <input v-model="newItemPrice" type="number" />
        </label>
        <button @click="addItem">追加</button>
    </div>
  </div>
</template>

<style>
.over500{
    color: red;
}
</style>