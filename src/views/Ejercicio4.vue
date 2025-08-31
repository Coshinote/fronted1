<template>
    <div class="container mt-5">
        <h1>Gestión de Libros</h1>

        <!-- Formulario para agregar nuevos libros -->
        <form @submit.prevent="addBook">
            <div class="mb-3">
                <label for="titleInput" class="form-label">Título del Libro:</label>
                <input type="text" id="titleInput" v-model.trim="newBook.title" class="form-control" required>
            </div>
            <div class="mb-3">
                <label for="authorInput" class="form-label">Autor del Libro:</label>
                <input type="text" id="authorInput" v-model.trim="newBook.author" class="form-control" required>
            </div>
            <button type="submit" class="btn btn-primary">Agregar Libro</button>
        </form>

        <!-- Lista de libros -->
        <div v-if="books.length > 0" class="mt-4">
            <h3>Lista de Libros:</h3>
            <ul class="list-group">
                <li class="list-group-item" v-for="(book, index) in books" :key="index">
                    <strong>{{ book.title }}</strong> - {{ book.author }}
                    <button @click="deleteBook(index)" class="btn btn-danger btn-sm float-end">Borrar</button>
                </li>
            </ul>
        </div>
        <p v-else>No hay libros en la lista.</p>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                books: [],
                newBook: {
                    title: '',
                    author: ''
                }
            };
        },
        methods: {
            addBook() {
                if (this.newBook.title && this.newBook.author) {
                    this.books.push({
                        title: this.newBook.title,
                        author: this.newBook.author
                    });
                    this.newBook.title = '';
                    this.newBook.author = '';
                } else {
                    alert('Por favor ingresa el título y el autor del libro.');
                }
            },
            deleteBook(index) {
                if (confirm('¿Estás seguro de borrar este libro?')) {
                    this.books.splice(index, 1);
                }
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
</style>
