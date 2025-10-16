<template>
<div>
    <p>These are products: {{products[0]}}, {{products[1]}}, {{products[2]}}, {{products[3]}}, {{products[4]}}</p>
</div>
</template>

<script>
import Products from './Products.vue';

export default {
    name: "Home",
        data() {
            return {
                products: ["Sofa", "Table", "Dining", "Chair", "Bed"]
            }
    },
    methods: {
    displayProducts() {
    console.log(this.products);
    }
    }
}
</script>


<style scooped>
</style>ll