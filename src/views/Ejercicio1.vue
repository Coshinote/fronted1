<template>
    <div class="container mt-5">
        <h1>Evaluación de Puntuación</h1>

        <div v-if="score >= 0" :class="alertClass" role="alert">
            {{ message }}
        </div>

        <form @submit.prevent="evaluateScore" class="mt-3">
            <div class="mb-3">
                <label for="inputScore" class="form-label">Ingresa tu puntuación:</label>
                <input type="number" id="inputScore" v-model.number="score" class="form-control" required min="0" max="100">
            </div>
            <button type="submit" class="btn btn-primary">Evaluar</button>
        </form>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                score: null,
                message: ''
            };
        },
        computed: {
            alertClass() {
                if (this.score >= 90) {
                    return 'alert alert-success';
                } else if (this.score >= 70) {
                    return 'alert alert-info';
                } else if (this.score >= 50) {
                    return 'alert alert-warning';
                } else {
                    return 'alert alert-danger';
                }
            }
        },
        methods: {
            evaluateScore() {
                if (this.score === null || isNaN(this.score) || this.score < 0 || this.score > 100) {
                    this.message = 'Por favor ingresa una puntuación válida (entre 0 y 100).';
                } else {
                    if (this.score >= 90) {
                        this.message = `¡Excelente! Tu puntuación es ${this.score}. Has obtenido una calificación A.`;
                    } else if (this.score >= 70) {
                        this.message = `¡Bien hecho! Tu puntuación es ${this.score}. Has obtenido una calificación B.`;
                    } else if (this.score >= 50) {
                        this.message = `Tu puntuación es ${this.score}. Necesitas mejorar para obtener una calificación C.`;
                    } else {
                        this.message = `Tu puntuación es ${this.score}. Has obtenido una calificación F. Debes esforzarte más.`;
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
