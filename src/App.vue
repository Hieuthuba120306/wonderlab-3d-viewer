<script setup>
import { computed, ref } from 'vue'
import ProductViewer3D from './components/ProductViewer3D.vue'

// Trang thử nghiệm: chọn model để kiểm tra viewer.
// File GLB đặt trong public/models/ (xem hướng dẫn), đường dẫn bắt đầu bằng /models/
const samples = [
  { label: 'Tháp khối gỗ (23 MB)', src: '/models/wooden_block_tower.glb', name: 'Tháp khối gỗ' },
  { label: 'Marble run (38 MB)', src: '/models/marble-run.glb', name: 'Marble run' },
  { label: 'Không có GLB (thử ẩn nút 3D)', src: '', name: 'Sản phẩm không có 3D' },
  { label: 'File lỗi / sai đường dẫn (thử trạng thái lỗi)', src: '/models/khong-ton-tai.glb', name: 'File lỗi' },
]

const selected = ref(0)
const current = computed(() => samples[selected.value])
const log = ref('Chưa có sự kiện nào')

function onLoad(src) {
  log.value = `✅ load: ${src}`
}
function onError(info) {
  log.value = `❌ error: ${info.src}`
}
</script>

<template>
  <main class="demo">
    <h2>Thử nghiệm ProductViewer3D</h2>

    <label class="demo__select">
      Chọn trường hợp thử:
      <select v-model="selected">
        <option v-for="(s, i) in samples" :key="s.src || i" :value="i">{{ s.label }}</option>
      </select>
    </label>

    <ProductViewer3D
      :model-src="current.src"
      :product-name="current.name"
      @load="onLoad"
      @error="onError"
    />

    <p class="demo__log">{{ log }}</p>
  </main>
</template>

<style scoped>
.demo {
  max-width: 700px;
  margin: 24px auto;
  padding: 0 16px;
  text-align: center;
}

.demo__select {
  display: inline-flex;
  gap: 8px;
  align-items: center;
  margin-bottom: 16px;
}

.demo__log {
  margin-top: 16px;
  font-size: 13px;
  color: #5f6b76;
}
</style>
