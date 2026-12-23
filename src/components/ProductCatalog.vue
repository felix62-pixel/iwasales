
<script setup>
import { ref, computed } from "vue";

const props = defineProps({
  products: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(["add", "open-cart"]);

const search = ref("");

const filteredProducts = computed(() => {
  return props.products.filter((product) =>
    product.name.toLowerCase().includes(search.value.toLowerCase())
  );
});

const formatPrice = (price) =>
  new Intl.NumberFormat("fr-FR").format(price) + " FCFA";
</script>

<template>
  <section class="catalog-page">
    <div class="page-heading">
      <div>
        <p class="eyebrow">GESTION COMMERCIALE</p>
        <h1>Catalogue de produits</h1>
        <p class="subtitle">Sélectionnez les articles à vendre.</p>
      </div>

      <button class="btn-primary" @click="emit('open-cart')">
        Voir le panier
      </button>
    </div>

    <div class="search-box">
      <span>⌕</span>
      <input
        v-model="search"
        type="search"
        placeholder="Rechercher un produit..."
        aria-label="Rechercher un produit"
      />
    </div>

    <div v-if="filteredProducts.length" class="product-grid">
      <article
        v-for="product in filteredProducts"
        :key="product.id"
        class="product-card"
      >
        <div class="product-emoji">{{ product.emoji }}</div>

        <span class="category">{{ product.category }}</span>
        <h3>{{ product.name }}</h3>

        <p class="product-price">
          {{ formatPrice(product.price) }}
        </p>

        <p
          class="stock"
          :class="{ 'out-of-stock': product.stock === 0 }"
        >
          Stock disponible : {{ product.stock }}
        </p>

        <button
          class="btn-add"
          :disabled="product.stock === 0"
          @click="emit('add', product.id)"
        >
          {{ product.stock > 0 ? "+ Ajouter au panier" : "Rupture de stock" }}
        </button>
      </article>
    </div>

    <p v-else class="empty-state">
      Aucun produit ne correspond à votre recherche.
    </p>
  </section>
</template>
