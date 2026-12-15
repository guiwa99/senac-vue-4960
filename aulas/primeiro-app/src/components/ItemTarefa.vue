<template>
    <div 
        :class="{ 
            'item-tarefa': true, 
            'item-tarefa-completado': tarefa.completado 
            }">
        <img 
        class="item-tarefa-imagem" 
        :src="tarefa.imgUrl" 
        alt="">

        <div>
            <h4>{{ tarefa.id }} - {{ tarefa.titulo }}</h4>
            <p>{{ tarefa.descricao }}</p>
        </div>
    </div>
</template>

<script>
export default {
    name: 'ItemTarefa',
    props: {
        tarefa: Object
    }
}
</script>

<style scoped>
h4 {
    text-align: left;
    margin: 0;
}

p {
    text-align: left;
}

.item-tarefa {
    display: flex;
    column-gap: 20px;
    width: 350px;
    height: 100px;
    padding: 10px;

    background-color: #32374b;
    color: #ffffff;
}

.item-tarefa-completado {
    border-right: 10px solid green;
}

.item-tarefa-imagem {
    height: 70px;
    width: 70px;
}
</style>