<template>
  <div class="sidebar-wrapper">
    <aside class="sidebar" :class="{ collapsed: !isSidebarOpen }">
      <!-- Toggle button -->
      <div class="sidebar-toggle" @click="toggleSidebar">
        <i class="fas" :class="isSidebarOpen ? 'fa-angle-left' : 'fa-angle-right'"></i>
      </div>

      <div class="sidebar-logo d-flex align-items-center justify-content-center py-3"
        :class="{ 'd-none ': !isSidebarOpen }">
        <img src="../assets/logo.png" alt="Logo" />
      </div>
      <nav class="sidebar-nav p-3" :class="{ 'p-0  mt-5 ': !isSidebarOpen }">
        <div v-for="item in navItems" :key="item.id" class="nav-parent">
          <div class="nav-parent-item d-flex align-items-center py-2 px-3 rounded"
            :class="{ 'active': item.isActive || item.children.some(c => c.isActive), 'my-2 ': !isSidebarOpen }"
            @click="toggleParent(item)">
            <i :class="item.icon"></i>
            <span v-if="isSidebarOpen" class="ms-2">{{ item.name }}</span>
            <i v-if="isSidebarOpen && item.children.length > 0" class="fas fa-chevron-down ms-auto transition-all"
              :class="{ 'rotate-180': item.isExpanded }"></i>
          </div>

          <div class="sub-nav mt-1" v-show="item.isExpanded && isSidebarOpen">
            <a v-for="child in item.children" :key="child.id" href="#"
              class="sub-nav-item d-block py-2 px-4 rounded text-decoration-none" :class="{ 'active': child.isActive }"
              @click.prevent="setActiveChild(item, child)">
              {{ child.name }}
            </a>
          </div>
        </div>
      </nav>
    </aside>

    <div class="main-content flex-grow-1 p-3">
      <slot></slot>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const navItems = ref([
  {
    id: 1,
    name: 'Dashboard',
    icon: 'fas fa-tachometer-alt',
    isExpanded: false,
    isActive: false,
    children: [
      { id: 11, name: 'Overview', isActive: false },
      { id: 12, name: 'Analytics', isActive: false },
      { id: 13, name: 'Reports', isActive: false }
    ]
  },
  {
    id: 2,
    name: 'Warehouse',
    icon: 'fas fa-warehouse',
    isExpanded: true,
    isActive: true,
    children: [
      { id: 21, name: 'Warehouse Transfers', isActive: true },
      { id: 22, name: 'Inventory', isActive: false },
      { id: 23, name: 'Locations', isActive: false },
      { id: 24, name: 'Stock Levels', isActive: false }
    ]
  },
  {
    id: 3,
    name: 'Shipping',
    icon: 'fas fa-shipping-fast',
    isExpanded: false,
    isActive: false,
    children: [
      { id: 31, name: 'Shipments', isActive: false },
      { id: 32, name: 'Carriers', isActive: false },
      { id: 33, name: 'Tracking', isActive: false }
    ]
  },
  {
    id: 4,
    name: 'Products',
    icon: 'fas fa-boxes',
    isExpanded: false,
    isActive: false,
    children: [
      { id: 41, name: 'Product List', isActive: false },
      { id: 42, name: 'Categories', isActive: false },
      { id: 43, name: 'Suppliers', isActive: false }
    ]
  },
  {
    id: 5,
    name: 'Settings',
    icon: 'fas fa-cogs',
    isExpanded: false,
    isActive: false,
    children: [
      { id: 51, name: 'General', isActive: false },
      { id: 52, name: 'Users', isActive: false },
      { id: 53, name: 'Permissions', isActive: false }
    ]
  }
])

const isSidebarOpen = ref(true)

const toggleSidebar = () => {
  isSidebarOpen.value = !isSidebarOpen.value
}

const toggleParent = (item) => {
  navItems.value.forEach(navItem => {
    if (navItem.id !== item.id) navItem.isExpanded = false
  })
  item.isExpanded = !item.isExpanded
}

const setActiveChild = (parent, child) => {
  navItems.value.forEach(navItem => {
    navItem.isActive = false
    navItem.children.forEach(c => (c.isActive = false))
  })
  child.isActive = true
  parent.isActive = true
  parent.isExpanded = true
}

onMounted(() => {
  const warehouseItem = navItems.value.find(item => item.name === 'Warehouse')
  if (warehouseItem) {
    warehouseItem.isExpanded = true
    warehouseItem.isActive = true
    const transfersChild = warehouseItem.children.find(
      child => child.name === 'Warehouse Transfers'
    )
    if (transfersChild) transfersChild.isActive = true
  }
})
</script>

<style scoped>

.sidebar-logo {
  height: 80px;
 
  text-align: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.sidebar-logo img {
  max-height: 80px;

  width: auto;
}

.sidebar-wrapper {
  display: flex;
  height: 100vh;
  position: relative;
}

.sidebar {
  width: 280px;

  transition: width 0.3s ease;
  /* overflow: hidden; */
  position: relative;
}

.sidebar.collapsed {
  width: 60px;
}


.sidebar-toggle {
  cursor: pointer;
  background-color: var(--bs-primary);
  border-radius: 50%;
  width: 30px;
  height: 30px;
  font-size: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;

  position: absolute;
  top: 20px;

  right: -45px;
 

  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
  transition: all 0.3s ease;
  z-index: 1000;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-top: 20px;
}

.nav-parent-item {
  cursor: pointer;
  display: flex;
  align-items: center;

  gap: 10px;
  padding: 10px;
  transition: all 0.3s ease;
}


.nav-parent-item:hover {
  color: var(--bs-primary);
}

.nav-parent-item.active {
  color: var(--bs-primary);
}

.nav-parent-item i {
  min-width: 20px;
  text-align: center;
}

/* Chevron rotation */
.transition-all {
  transition: all 0.3s ease;
}

.rotate-180 {
  transform: rotate(180deg);
}

.sub-nav {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.sub-nav-item {
  color: inherit;
  font-size: 0.9rem;
  position: relative;
  margin-left: 30px;
  padding-left: 1.2rem;
  transition: all 0.3s ease;
}

.sub-nav-item::before {
  content: "•";
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  color: currentColor;
  font-size: 1rem;
}

.sub-nav-item:hover {
  color: var(--bs-primary);
}

.sub-nav-item.active {
  color: var(--bs-primary);
  font-weight: 500;
}

/* Hide text and sub-nav when collapsed */
.sidebar.collapsed .nav-parent-item span,
.sidebar.collapsed .sub-nav {
  display: none;
}

/* Main content */
.main-content {
  flex-grow: 1;
  padding: 1rem;
}
</style>
