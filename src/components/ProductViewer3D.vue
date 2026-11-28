<script setup>
import { computed, ref, watch } from 'vue'

/**
 * ProductViewer3D — trình xem sản phẩm 2D / 3D 360° cho WONDERLAB.
 *
 * Props:
 *  - modelSrc    : đường dẫn file .glb (để trống/null => sản phẩm không có 3D, ẩn nút 3D)
 *  - productName : tên sản phẩm (dùng cho alt / aria-label)
 *  - imageSrc    : ảnh 2D của sản phẩm
 *  - posterSrc   : ảnh chờ hiển thị khi model đang tải (không bắt buộc)
 *
 * Events:
 *  - load  : model 3D đã tải xong
 *  - error : model 3D lỗi (component tự hiện thông báo + cho quay lại ảnh 2D)
 */
const props = defineProps({
  modelSrc: { type: String, default: '' },
  productName: { type: String, default: 'Sản phẩm WONDERLAB' },
  imageSrc: { type: String, default: '' },
  posterSrc: { type: String, default: '' },
})
const emit = defineEmits(['load', 'error'])

// Góc nhìn mặc định: theta phi bán-kính. Dùng chung cho thuộc tính và nút Reset.
const DEFAULT_ORBIT = '0deg 75deg 105%'

const is3D = ref(false)
const status = ref('idle') // idle | loading | ready | error
const progress = ref(0) // 0 - 100
const autoRotate = ref(true)
const errorMessage = ref('')
const retryKey = ref(0) // đổi giá trị để tạo lại <model-viewer> khi "Thử lại"
const viewer = ref(null) // tham chiếu tới thẻ <model-viewer>

const hasModel = computed(() => Boolean(props.modelSrc))
const image2D = computed(() => props.imageSrc || props.posterSrc)

async function show3D() {
  if (!hasModel.value) return
  errorMessage.value = ''
  progress.value = 0
  status.value = 'loading'
  is3D.value = true
  try {
    // Chỉ tải thư viện Model-Viewer (khá nặng) khi người dùng bấm xem 3D lần đầu
    await import('@google/model-viewer')
  } catch (e) {
    console.error('Không tải được thư viện model-viewer', e)
    fail('Không tải được thư viện hiển thị 3D.')
  }
}

function show2D() {
  is3D.value = false
  status.value = 'idle'
  errorMessage.value = ''
}

function fail(message) {
  status.value = 'error'
  errorMessage.value = message
  emit('error', { src: props.modelSrc, message })
}

function onProgress(event) {
  if (status.value !== 'loading') return
  const total = event?.detail?.totalProgress ?? 0
  progress.value = Math.round(total * 100)
}

function onLoad() {
  status.value = 'ready'
  progress.value = 100
  emit('load', props.modelSrc)
}

function onError(event) {
  console.error('model-viewer error:', event?.detail)
  fail('Không tải được mô hình 3D. File có thể bị lỗi hoặc sai đường dẫn.')
}

function retry() {
  errorMessage.value = ''
  progress.value = 0
  status.value = 'loading'
  retryKey.value += 1
}

function resetView() {
  const el = viewer.value
  if (!el) return
  el.cameraOrbit = DEFAULT_ORBIT
  el.cameraTarget = 'auto auto auto'
  el.fieldOfView = 'auto'
  // Nếu phiên bản model-viewer của bạn không có hàm này, bỏ dòng dưới, camera sẽ tự trượt về
  if (typeof el.jumpCameraToGoal === 'function') el.jumpCameraToGoal()
}

function toggleAutoRotate() {
  autoRotate.value = !autoRotate.value
}

// Khi đổi sang sản phẩm khác (modelSrc thay đổi) thì không giữ model cũ
watch(
  () => props.modelSrc,
  () => {
    if (!is3D.value) return
    if (hasModel.value) {
      errorMessage.value = ''
      progress.value = 0
      status.value = 'loading'
    } else {
      show2D()
    }
  },
)
</script>

<template>
  <section class="viewer" :aria-label="`Xem sản phẩm ${productName}`">
    <!-- Chỉ hiện nút chuyển khi sản phẩm có file GLB -->
    <div v-if="hasModel" class="viewer__toggle" role="group" aria-label="Chế độ xem">
      <button type="button" :class="{ active: !is3D }" :aria-pressed="!is3D" @click="show2D">
        📷 Xem ảnh 2D
      </button>
      <button type="button" :class="{ active: is3D }" :aria-pressed="is3D" @click="show3D">
        ✨ Xem 3D 360°
      </button>
    </div>

    <div class="viewer__stage">
      <!-- Chế độ 2D -->
      <img
        v-if="!is3D && image2D"
        class="viewer__image"
        :src="image2D"
        :alt="`Ảnh sản phẩm ${productName}`"
      />
      <div v-else-if="!is3D" class="viewer__placeholder">Chưa có ảnh sản phẩm</div>

      <!-- Chế độ 3D -->
      <template v-else>
        <model-viewer
          ref="viewer"
          :key="`${modelSrc}-${retryKey}`"
          :src="modelSrc"
          :alt="`Mô hình 3D ${productName}`"
          :poster.attr="posterSrc || null"
          camera-controls
          touch-action="pan-y"
          :auto-rotate.attr="autoRotate ? '' : null"
          :camera-orbit.attr="DEFAULT_ORBIT"
          min-camera-orbit="auto auto 50%"
          max-camera-orbit="auto auto 200%"
          shadow-intensity="1"
          environment-image="neutral"
          class="viewer__model"
          @progress="onProgress"
          @load="onLoad"
          @error="onError"
        ></model-viewer>

        <!-- Đang tải -->
        <div v-if="status === 'loading'" class="viewer__overlay" role="status" aria-live="polite">
          <p>Đang tải mô hình 3D… {{ progress }}%</p>
          <div class="viewer__bar"><span :style="{ width: progress + '%' }"></span></div>
          <small>File 3D khá nặng, bạn vui lòng chờ một chút.</small>
        </div>

        <!-- Lỗi -->
        <div v-else-if="status === 'error'" class="viewer__overlay viewer__overlay--error" role="alert">
          <p>⚠️ {{ errorMessage }}</p>
          <div class="viewer__actions">
            <button type="button" @click="retry">Thử lại</button>
            <button type="button" class="primary" @click="show2D">Quay lại ảnh 2D</button>
          </div>
        </div>
      </template>
    </div>

    <!-- Thanh điều khiển chỉ hiện khi model đã tải xong -->
    <div v-if="is3D && status === 'ready'" class="viewer__toolbar">
      <button type="button" @click="resetView">↺ Đặt lại góc nhìn</button>
      <button type="button" :aria-pressed="autoRotate" @click="toggleAutoRotate">
        ⟳ Tự xoay: {{ autoRotate ? 'Bật' : 'Tắt' }}
      </button>
    </div>

    <p v-if="is3D && status === 'ready'" class="viewer__hint">
      Kéo chuột (hoặc vuốt) để xoay 360°, lăn chuột (hoặc chụm hai ngón) để phóng to/thu nhỏ.
    </p>
  </section>
</template>

<style scoped>
.viewer {
  width: 100%;
  max-width: 640px;
  margin: 0 auto;
  font-family: 'Be Vietnam Pro', 'Segoe UI', Tahoma, sans-serif;
  color: #263238;
}

.viewer__toggle,
.viewer__toolbar,
.viewer__actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
}

.viewer__toggle {
  margin-bottom: 12px;
}

.viewer__toolbar {
  margin-top: 12px;
}

button {
  padding: 9px 16px;
  font: inherit;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  color: #2457a7;
  background: #fff;
  border: 2px solid #2457a7;
  border-radius: 10px;
  transition: background 0.2s, color 0.2s;
}

button:hover {
  background: #eef3fb;
}

button.active,
button.primary {
  color: #fff;
  background: #2457a7;
}

button:focus-visible {
  outline: 3px solid #ffc857;
  outline-offset: 2px;
}

.viewer__stage {
  position: relative;
  width: 100%;
  aspect-ratio: 1 / 1;
  max-height: 520px;
  overflow: hidden;
  background: #fffdf7;
  border: 1px solid #dce3ea;
  border-radius: 16px;
}

.viewer__image {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.viewer__model {
  width: 100%;
  height: 100%;
  background: #f4f6f8;
  --poster-color: transparent;
}

.viewer__placeholder {
  display: grid;
  place-items: center;
  height: 100%;
  color: #5f6b76;
}

.viewer__overlay {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 20px;
  text-align: center;
  background: rgba(255, 253, 247, 0.88);
}

.viewer__overlay p {
  margin: 0;
  font-weight: 600;
}

.viewer__overlay small {
  color: #5f6b76;
}

.viewer__bar {
  width: min(280px, 80%);
  height: 8px;
  overflow: hidden;
  background: #dce3ea;
  border-radius: 99px;
}

.viewer__bar span {
  display: block;
  height: 100%;
  background: #2457a7;
  transition: width 0.2s;
}

.viewer__overlay--error {
  background: rgba(255, 253, 247, 0.96);
}

.viewer__hint {
  margin: 10px 0 0;
  font-size: 13px;
  text-align: center;
  color: #5f6b76;
}

@media (max-width: 480px) {
  .viewer__stage {
    aspect-ratio: 4 / 5;
  }
}
</style>
