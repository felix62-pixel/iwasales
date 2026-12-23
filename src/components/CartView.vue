
<script setup>
import { computed } from "vue";

const props = defineProps({
  cart: { type: Array, required: true },
  products: { type: Array, required: true },
});

const emit = defineEmits([
  "update-quantity",
  "remove",
  "confirm",
  "back",
]);

const total = computed(() =>
  props.cart.reduce(
    (sum, item) => sum + item.price * item.quantity,
    0
  )
);

const formatPrice = (price) =>
  new Intl.NumberFormat("fr-FR").format(price) + " FCFA";
</script>

<template>
  <section class="cart-page">
    <div class="page-heading">
      <div>
        <p class="eyebrow">TRANSACTION EN COURS</p>
        <h1>Mon panier</h1>
        <p class="subtitle">
          {{ cart.length }} article(s) différent(s)
        </p>
      </div>

      <button class="btn-secondary" @click="emit('back')">
        ← Retour au catalogue
      </button>
    </div>

    <div v-if="cart.length" class="cart-container">
      <article
        v-for="item in cart"
        :key="item.id"
        class="cart-item"
      >
        <div class="cart-product">
          <span class="product-emoji">{{ item.emoji }}</span>
          <div>
            <h3>{{ item.name }}</h3>
            <p>{{ formatPrice(item.price) }} / unité</p>
            <small>Stock disponible : {{ item.stock }}</small>
          </div>
        </div>

        <div class="quantity-controls">
          <button
            :disabled="item.quantity <= 1"
            :aria-label="'Diminuer la quantité de ' + item.name"
            @click="emit('update-quantity', item.id, item.quantity - 1)"
          >
            −
          </button>

          <span>{{ item.quantity }}</span>

          <button
            :disabled="item.quantity >= item.stock"
            :aria-label="'Augmenter la quantité de ' + item.name"
            @click="emit('update-quantity', item.id, item.quantity + 1)"
          >
            +
          </button>
        </div>

        <div class="cart-line-total">
          <strong>{{ formatPrice(item.price * item.quantity) }}</strong>
          <button
            class="remove-button"
            @click="emit('remove', item.id)"
          >
            Supprimer
          </button>
        </div>

        <p
          v-if="item.quantity > item.stock"
          class="error-message"
        >
          Quantité supérieure au stock disponible.
        </p>
      </article>

      <div class="total-panel">
        <span>Total de la vente</span>
        <strong>{{ formatPrice(total) }}</strong>
      </div>

      <button
        class="btn-confirm"
        :disabled="cart.some(item => item.quantity > item.stock)"
        @click="emit('confirm')"
      >
        Confirmer la vente
      </button>
    </div>

    <div v-else class="empty-state">
      <div class="product-emoji">🛒</div>
      <h2>Votre panier est vide</h2>
      <p>Ajoutez des produits depuis le catalogue.</p>
      <button class="btn-primary" @click="emit('back')">
        Voir le catalogue
      </button>
    </div>
  </section>
</template>
