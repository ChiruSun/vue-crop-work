<script setup></script>

<template>
  <div class="background">
    <div class="content-box" :class="{ increase: contentPlus }">
      <div class="pt-4 pb-4"><h1 class="title mb-0">裁剪圖片</h1></div>

      <Transition name="fade" mode="out-in">
        <div class="input-box" v-if="inputChangeCrop">
          <div
            class="upload-button"
            @click="triggerFileInput"
            @dragover.prevent="onDragOver"
            @dragleave.prevent="onDragLeave"
            @drop.prevent="onDrop"
            :class="{ 'drag-over': isDragOver }"
          >
            <i class="bi bi-card-image img-icon"></i>
            選擇或拖曳檔案到這裡
          </div>
          <!-- 隱藏 input -->
          <input type="file" ref="fileInput" hidden @change="handleFileChange" />
        </div>
        <div v-else class="d-flex px-5 justify-content-center">
          <div class="me-4">
            <button
              type="button"
              class="btn d-inline-flex align-items-center back-button"
              @click="backSelectImage"
            >
              <i class="bi bi-arrow-left fs-4 me-2"></i>回到檔案選擇畫面
            </button>
            <div class="cropper d-flex bg-dark mb-3">
              <cropper
                ref="cropperRef"
                @change="cropChange"
                :src="image"
                :resizeImage="{ touch: false, wheel: false }"
              />
            </div>
            <div class="d-flex align-items-center">
              <i class="bi bi-dash-lg fs-5 me-2 my-text-color"></i>
              <input
                type="range"
                class="form-range me-2"
                id="range"
                min="1"
                max="15"
                step="1"
                v-model="zoomValue"
                :style="{ '--progress': (100 / 14) * (zoomValue - 1) + '%' }"
              />
              <i class="bi bi-plus-lg fs-5 my-text-color"></i>
            </div>
          </div>
          <div>
            <p class="text-center my-text-color fs-4">裁剪結果</p>
            <div class="croped-img-box mb-3">
              <div v-if="cropedImg"><img :src="cropedImg" class="w-100" alt="cropedImg" /></div>
            </div>
            <div class="d-flex justify-content-end">
              <button type="button" class="btn my-btn" @click="downloadImage">圖片下載</button>
            </div>
          </div>
        </div>
      </Transition>
    </div>
  </div>
</template>
<script setup>
import { watch, ref } from 'vue'
import { Cropper } from 'vue-advanced-cropper'
import 'vue-advanced-cropper/dist/style.css'

//DOM
const fileInput = ref(null)
const cropperRef = ref(null)
const RangeRef = ref(null)

const image = ref('')
const cropedImg = ref('')
const isDragOver = ref(false)
const zoomValue = ref(1)
const contentPlus = ref(false)
const inputChangeCrop = ref(true)

let previousUrl = null // 用來釋放舊的 object URL
let cropedUrl = null
//滑桿防抖
let timer = null
let firstOld = null

// 點擊觸發 input
const triggerFileInput = () => {
  fileInput.value.click()
}

// input 選檔事件
const handleFileChange = (event) => {
  const file = event.target.files[0]
  goTocrop(file)
}

// 拖曳事件
const onDragOver = () => (isDragOver.value = true)
const onDragLeave = () => (isDragOver.value = false)
const onDrop = (event) => {
  isDragOver.value = false
  const droppedFiles = event.dataTransfer.files[0]
  goTocrop(droppedFiles)
}

//拖曳+點擊兩個行為均觸發剪裁
function goTocrop(file) {
  if (file) {
    if (previousUrl) {
      URL.revokeObjectURL(previousUrl)
    }
    //剪裁後的圖片清空
    cropedImg.value = null
    const objectUrl = URL.createObjectURL(file)
    image.value = objectUrl
    //轉場
    inputChangeCrop.value = false
    contentPlus.value = true
  } else {
    return
  }
}

//回到選擇圖片區域
function backSelectImage() {
  inputChangeCrop.value = true
  contentPlus.value = false
}

function cropChange({ coordinates, canvas }) {
  //轉成Blob
  canvas.toBlob((blob) => {
    if (cropedUrl) {
      URL.revokeObjectURL(cropedUrl)
    }
    cropedUrl = URL.createObjectURL(blob)
    cropedImg.value = cropedUrl
  })
}

const downloadImage = () => {
  const a = document.createElement('a')
  a.href = cropedImg.value
  a.download = 'crop.png' // 檔名
  a.click()
}

watch(
  () => image.value,
  () => {
    zoomValue.value = 1
  },
)

//縮放
watch(
  () => zoomValue.value,
  (newVal, oldVal) => {
    if (firstOld === null) {
      firstOld = oldVal
    }
    clearTimeout(timer)
    timer = setTimeout(() => {
      if (newVal == 1) {
        cropperRef.value?.reset()
        firstOld = null
        return
      }
      if (newVal > firstOld) {
        const gap = newVal - firstOld
        const factor = Math.round(1.1 ** gap * 1000) / 1000
        cropperRef.value?.zoom(factor)
        firstOld = null
        return
      }
      if (newVal < firstOld) {
        const gap = firstOld - newVal
        const factor = Math.round(0.909 ** gap * 1000) / 1000
        cropperRef.value?.zoom(factor)
        firstOld = null
        return
      }
    }, 100)
  },
)
</script>

<style scoped>
/* font */
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@100..900&display=swap');
/* icon */
@import url('https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css');
/* bootstrap */
@import url('https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css');

.background {
  --main-color: hsla(242, 58%, 73%, 1);
  position: absolute;
  inset: 0;
  display: flex;
  justify-content: center;
  align-items: center;

  background: linear-gradient(135deg, hsla(242, 58%, 73%, 1) 0%, hsla(157, 72%, 82%, 1) 100%);
}
.content-box {
  background-color: #fff;
  border-radius: 20px;
  width: 500px;
  height: 400px;
  box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.3);
  overflow: hidden;
  transition: all 0.5s ease-out;
}

.content-box.increase {
  width: 970px;
  height: 650px;
}

.title {
  font-family: 'Noto Sans TC', sans-serif;
  font-weight: bold;
  color: var(--main-color);
  text-align: center;
}

.input-box {
  display: flex;
  justify-content: center;
}

.upload-button {
  width: 400px;
  height: 260px;
  border: 2px dashed hsla(242, 58%, 73%, 1);
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  color: hsla(242, 58%, 73%, 1);
  font-size: 18px;
  user-select: none;
  transition: 0.3s;
}

.img-icon {
  font-size: 45px;
}

.cropper {
  width: 430px;
  height: 430px;
  border: 1px solid #ccc;
}

/* 圖片拖曳進來時拖曳框的樣式 */
.upload-button.drag-over {
  border-color: rgb(69, 67, 112);
  background-color: rgb(234, 234, 250);
}

/* 滑桿 */
input[type='range'] {
  /* height: 16px; */
  border-radius: 8px;
}

input[type='range']::-webkit-slider-runnable-track {
  height: 16px;
  background: linear-gradient(
    to right,
    rgb(190, 187, 255) var(--progress),
    #e8e8e8 var(--progress)
  );
}
input[type='range']::-webkit-slider-thumb {
  margin-top: -2px;
  height: 20px;
  width: 20px;
  background-color: rgb(124, 133, 196);
}

input[type='range']:focus::-webkit-slider-thumb {
  box-shadow:
    0 0 0 1px rgb(255, 255, 255),
    0 0 0 5px rgba(165, 164, 199, 0.5);
}

.back-button {
  color: var(--main-color);
}

.back-button:hover {
  color: rgb(116, 112, 164);
}

.croped-img-box {
  width: 430px;
  height: 430px;

  display: flex;
  justify-content: center;
}

.croped-img-box img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.my-btn {
  background-color: var(--main-color);
  color: #fff;
}

.my-btn:hover {
  background-color: rgb(129, 126, 200);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.fade-enter-to,
.fade-leave-from {
  opacity: 1;
}

.my-text-color {
  color: var(--main-color);
}
</style>
