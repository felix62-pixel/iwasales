<script setup>
import { ref, computed } from 'vue'
import { initialProducts } from './data/products'

import ProductCatalog from './components/ProductCatalog.vue'
import CartView from './components/CartView.vue'

const products = ref(initialProducts.map((product) => ({ ...product })))

const cart = ref([])
const currentPage = ref('catalog')
const receipt = ref(null)

const cartCount = computed(() => cart.value.reduce((sum, item) => sum + item.quantity, 0))

const formatPrice = (price) => new Intl.NumberFormat('fr-FR').format(price) + ' FCFA'

function addToCart(productId) {
  const product = products.value.find((p) => p.id === productId)

  if (!product || product.stock <= 0) return

  const existing = cart.value.find((item) => item.id === productId)

  if (existing) {
    updateQuantity(productId, existing.quantity + 1)
    return
  }

  cart.value.push({
    ...product,
    quantity: 1,
  })
}

function updateQuantity(productId, quantity) {
  const item = cart.value.find((item) => item.id === productId)
  const product = products.value.find((p) => p.id === productId)

  if (!item || !product) return

  if (!Number.isInteger(quantity) || quantity < 1) return

  if (quantity > product.stock) {
    return
  }

  item.quantity = quantity
}

function removeFromCart(productId) {
  cart.value = cart.value.filter((item) => item.id !== productId)
}

function confirmSale() {
  if (!cart.value.length) return

  // Vérification finale des stocks
  const valid = cart.value.every((item) => {
    const product = products.value.find((p) => p.id === item.id)

    return product && item.quantity <= product.stock
  })

  if (!valid) {
    alert('Vérifiez les quantités et les stocks disponibles.')
    return
  }

  const saleItems = cart.value.map((item) => ({
    ...item,
  }))

  const total = saleItems.reduce((sum, item) => sum + item.price * item.quantity, 0)

  // Décrémentation des stocks après validation
  saleItems.forEach((item) => {
    const product = products.value.find((p) => p.id === item.id)
    product.stock -= item.quantity
  })

  receipt.value = {
    reference: 'IW-' + Date.now(),
    date: new Date().toLocaleString('fr-FR'),
    items: saleItems,
    total,
  }

  cart.value = []
  currentPage.value = 'receipt'
}

function startNewSale() {
  receipt.value = null
  currentPage.value = 'catalog'
}
</script>

<template>
  <div class="app-layout">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-icon">W</div>
        <h2>IWASALE</h2>
        <span>Sales Management</span>
      </div>

      <nav aria-label="Navigation principale">
        <button :class="{ active: currentPage === 'catalog' }" @click="currentPage = 'catalog'">
          🏪 Catalogue
        </button>

        <button :class="{ active: currentPage === 'cart' }" @click="currentPage = 'cart'">
          🛒 Mon panier
          <span class="cart-badge">{{ cartCount }}</span>
        </button>
      </nav>

      <div class="sidebar-footer">
        <span>Gestion simplifiée des ventes</span>
        <strong>IWASALE © 2026</strong>
      </div>
    </aside>

    <main class="main-content">
      <header class="topbar">
        <div>
          <span class="status-dot"></span>
          Espace vendeur
        </div>
        <span>Mon espace professionnel</span>
      </header>

      <ProductCatalog
        v-if="currentPage === 'catalog'"
        :products="products"
        @add="addToCart"
        @open-cart="currentPage = 'cart'"
      />

      <CartView
        v-else-if="currentPage === 'cart'"
        :cart="cart"
        :products="products"
        @update-quantity="updateQuantity"
        @remove="removeFromCart"
        @confirm="confirmSale"
        @back="currentPage = 'catalog'"
      />

      <section v-else-if="currentPage === 'receipt' && receipt" class="receipt-page">
        <div class="receipt-card">
          <div class="success-icon">✓</div>
          <p class="eyebrow">TRANSACTION VALIDÉE</p>
          <h1>Vente confirmée !</h1>
          <p>Votre vente a été enregistrée avec succès.</p>

          <div class="receipt-details">
            <p><strong>Référence :</strong> {{ receipt.reference }}</p>
            <p><strong>Date :</strong> {{ receipt.date }}</p>

            <div v-for="item in receipt.items" :key="item.id" class="receipt-line">
              <span>{{ item.name }} × {{ item.quantity }}</span>
              <strong>{{ formatPrice(item.price * item.quantity) }}</strong>
            </div>

            <div class="total-panel">
              <span>Total payé</span>
              <strong>{{ formatPrice(receipt.total) }}</strong>
            </div>
          </div>

          <button class="btn-confirm" @click="startNewSale">Nouvelle vente</button>
        </div>
      </section>
    </main>
  </div>
</template>
