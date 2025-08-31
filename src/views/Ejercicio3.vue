<template>
    <div class="container mt-5">
        <h1>Detalles del Producto</h1>

        <div class="card">
            <div class="card-body">
                <h5 class="card-title">{{ product.name }}</h5>
                <p class="card-text">{{ product.description }}</p>

                <button @click="toggleDetails" class="btn btn-primary">{{ isExpanded ? 'Ocultar Detalles' : 'Mostrar Detalles' }}</button>
                <br><br>
                <div v-show="isExpanded">
                    <p><strong>Precio:</strong> ${{ product.price }}</p>
                    <p><strong>Disponibilidad:</strong> {{ product.available ? 'Disponible' : 'No Disponible' }}</p>
                    <p><strong>Categoría:</strong> {{ product.category }}</p>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                product: {
                    name: 'Smartphone',
                    description: 'Un teléfono inteligente con funciones avanzadas.',
                    price: 499.99,
                    available: true,
                    category: 'Electrónica'
                },
                isExpanded: false
            };
        },
        methods: {
            toggleDetails() {
                this.isExpanded = !this.isExpanded;
            }
        }
    };
</script>

<style>
    /* Estilos globales (opcional) */
    .container {
        max-width: 600px;
        margin: 0 auto;
    }
    .card {
        margin-top: 20px;
    }
</style>
