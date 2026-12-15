<template>
    <div>
      <span>{{ tarefa.id }} - {{ tarefa.titulo }}</span>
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

<style>

</style>