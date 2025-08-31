<template>
    <div class="container mt-5">
        <h1>Recomendaciones según la Temperatura</h1>

        <form @submit.prevent="getRecommendation" class="mt-3">
            <div class="mb-3">
                <label for="temperatureInput" class="form-label">Ingresa la temperatura (°C):</label>
                <input type="number" id="temperatureInput" v-model.number="temperature" class="form-control" required>
            </div>
            <button type="submit" class="btn btn-primary">Obtener Recomendación</button>
        </form>
        <br>
        <div v-if="temperature !== null" :class="recommendationClass" role="alert">
            <h3>Recomendación:</h3>
            <p>{{ recommendation }}</p>
        </div>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                temperature: null,
                recommendation: ''
            };
        },
        computed: {
            recommendationClass() {
                if (this.temperature >= 30) {
                    return 'alert alert-warning';
                } else if (this.temperature >= 20) {
                    return 'alert alert-info';
                } else if (this.temperature >= 10) {
                    return 'alert alert-success';
                } else {
                    return 'alert alert-primary';
                }
            }
        },
        methods: {
            getRecommendation() {
                if (this.temperature === null || isNaN(this.temperature)) {
                    this.recommendation = 'Por favor ingresa una temperatura válida.';
                } else {
                    if (this.temperature >= 30) {
                        this.recommendation = 'Hace calor. ¡Disfruta de un día en la playa!';
                    } else if (this.temperature >= 20) {
                        this.recommendation = 'Temperatura agradable. Ideal para un paseo al aire libre.';
                    } else if (this.temperature >= 10) {
                        this.recommendation = 'Día fresco. Perfecto para un picnic en el parque.';
                    } else {
                        this.recommendation = 'Hace frío. Qué tal una tarde de películas en casa.';
                    }
                }
            }
        }
    };
</script>

<style scoped>
    /* Estilos específicos del componente */
    .container {
        max-width: 500px;
        margin: 0 auto;
    }

    .form-label {
        font-weight: bold;
    }

    .btn-primary {
        margin-top: 10px;
    }
</style>
