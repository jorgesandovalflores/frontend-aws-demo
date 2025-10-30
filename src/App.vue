<script setup lang="ts">
import { ref } from "vue";

interface Task {
    id: number;
    title: string;
    completed: boolean;
}

const tasks = ref<Task[]>([
    { id: 1, title: "Configurar AWS Amplify", completed: true },
    { id: 2, title: "Desplegar aplicación", completed: false },
    { id: 3, title: "Configurar CI/CD", completed: false },
]);

const newTaskTitle = ref("");

const addTask = () => {
    if (newTaskTitle.value.trim()) {
        tasks.value.push({
            id: Date.now(),
            title: newTaskTitle.value,
            completed: false,
        });
        newTaskTitle.value = "";
    }
};

const toggleTask = (id: number) => {
    const task = tasks.value.find((t) => t.id === id);
    if (task) task.completed = !task.completed;
};

const deleteTask = (id: number) => {
    tasks.value = tasks.value.filter((t) => t.id !== id);
};
</script>

<template>
    <div
        class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 py-12 px-4"
    >
        <div class="max-w-2xl mx-auto">
            <!-- Header -->
            <div class="text-center mb-8">
                <h1 class="text-4xl font-bold text-gray-800 mb-2">
                    🚀 Task Manager
                </h1>
                <p class="text-gray-600">Desplegado con AWS Amplify</p>
            </div>

            <!-- Add Task Form -->
            <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                <form @submit.prevent="addTask" class="flex gap-2">
                    <input
                        v-model="newTaskTitle"
                        type="text"
                        placeholder="Nueva tarea..."
                        class="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                    <button
                        type="submit"
                        class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors font-medium"
                    >
                        Agregar
                    </button>
                </form>
            </div>

            <!-- Tasks List -->
            <div class="space-y-3">
                <div
                    v-for="task in tasks"
                    :key="task.id"
                    class="bg-white rounded-lg shadow-md p-4 flex items-center gap-4 hover:shadow-lg transition-shadow"
                >
                    <input
                        type="checkbox"
                        :checked="task.completed"
                        @change="toggleTask(task.id)"
                        class="w-5 h-5 text-blue-600 rounded focus:ring-2 focus:ring-blue-500"
                    />
                    <span
                        :class="[
                            'flex-1 text-lg',
                            task.completed
                                ? 'line-through text-gray-400'
                                : 'text-gray-800',
                        ]"
                    >
                        {{ task.title }}
                    </span>
                    <button
                        @click="deleteTask(task.id)"
                        class="px-4 py-2 bg-red-500 text-white rounded-lg hover:bg-red-600 transition-colors text-sm font-medium"
                    >
                        Eliminar
                    </button>
                </div>
            </div>

            <!-- Empty State -->
            <div
                v-if="tasks.length === 0"
                class="bg-white rounded-lg shadow-md p-12 text-center"
            >
                <p class="text-gray-400 text-lg">
                    No hay tareas. ¡Agrega una nueva!
                </p>
            </div>

            <!-- Footer -->
            <div class="mt-8 text-center text-sm text-gray-600">
                <p>Construido con Vue 3 + TypeScript + Tailwind CSS</p>
                <p class="mt-1">Hospedado en AWS Amplify</p>
            </div>
        </div>
    </div>
</template>
