<template>
  <div class="page-wrapper">
    <!-- 主卡片容器 -->
    <main class="main-card">
      
      <!-- 左侧内容区 -->
      <section class="left-section">
        <div class="text-content">
          <h1 class="title">Finish!</h1>
          <h2 class="subtitle">Upload Your Resume</h2>
          <p class="desc">
            Upload your resume, the platform will help you parse and optimize, you<br>
            can also skip this step
          </p>
        </div>

        <div class="illustration">
          <img src="../assets/cat.png" alt="illustration" class="illustration-img" />
        </div>
      </section>

      <!-- 右侧操作区 -->
      <section class="right-section">
        <!-- 内部白色小卡片 -->
        <div class="inner-card">
          <h3 class="upload-title">Upload file</h3>
          
          <!-- 上传虚线框 (改为 label 标签实现点击，并加入拖拽事件) -->
          <label 
            class="upload-area" 
            :class="{ 'is-dragover': isDragover }"
            @dragover.prevent="handleDragOver"
            @dragleave.prevent="handleDragLeave"
            @drop.prevent="handleDrop"
          >
            <!-- 隐藏的原生文件输入框 -->
            <input type="file" class="hidden-input" @change="handleFileChange" accept=".pdf,.doc,.docx" />
            
            <!-- 云朵图标 SVG -->
            <svg class="cloud-icon" viewBox="0 0 24 24" fill="none" stroke="#6b8afd" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M17.5 19H9a7 7 0 1 1 6.71-9h1.79a4.5 4.5 0 1 1 0 9Z"></path>
              <polyline points="12 15 15 12 12 9"></polyline>
              <line x1="15" y1="12" x2="9" y2="12"></line>
            </svg>

            <!-- 提示文字（有文件时显示文件名） -->
            <p class="upload-text" :class="{ 'has-file': fileName }">
              <template v-if="fileName">
                已选择文件：{{ fileName }}
              </template>
              <template v-else>
                Drag your resume file to this area, or click on the area to select<br>
                the appropriate file to upload
              </template>
            </p>
          </label>

          <!-- 按钮组 -->
          <div class="button-group">
            <button class="btn btn-last" @click="handleLastStep">Last step</button>
            <button class="btn btn-finish" @click="handleFinish">Finish</button>
          </div>

          <!-- 底部进度条 -->
          <div class="stepper">
            <div class="step active"></div>
            <div class="line"></div>
            <div class="step active"></div>
            <div class="line"></div>
            <div class="step"></div>
          </div>
        </div>
      </section>

    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// 状态变量
const fileName = ref('')
const isDragover = ref(false)

// 处理文件选择的通用逻辑
const processFile = (file) => {
  if (!file) return
  // 简单校验文件类型（可根据需要调整）
  const allowedTypes = ['application/pdf', 'application/msword', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document']
  if (!allowedTypes.includes(file.type)) {
    alert('请上传 PDF 或 Word 格式的简历文件！')
    return
  }
  fileName.value = file.name
}

// 点击选择文件
const handleFileChange = (event) => {
  const file = event.target.files[0]
  processFile(file)
}

// 拖拽进入
const handleDragOver = () => {
  isDragover.value = true
}

// 拖拽离开
const handleDragLeave = () => {
  isDragover.value = false
}

// 拖拽放下
const handleDrop = (event) => {
  isDragover.value = false
  const file = event.dataTransfer.files[0]
  processFile(file)
}

// 按钮点击事件
const handleLastStep = () => {
  alert('返回上一步（功能演示）')
}

const handleFinish = () => {
  if (!fileName.value) {
    alert('请先上传简历文件，或点击 Last step 跳过！')
    return
  }
  alert(`提交成功！你上传的文件是：${fileName.value}`)
}
</script>

<style scoped>
/* 全局背景与重置 */
.page-wrapper {
  min-height: 100vh;
  background-color: #b3b3b3;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 20px; /* 左右加点 padding 防止移动端贴边 */
  box-sizing: border-box;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

/* 主卡片 */
.main-card {
  background-color: #ffffff;
  width: 100%;
  max-width: 1100px;
  min-height: 600px;
  border-radius: 12px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  display: flex;
  overflow: hidden;
  padding: 60px;
  box-sizing: border-box;
}

/* --- 左侧区域 --- */
.left-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding-right: 40px;
  min-width: 0; /* 防止 flex 子项溢出 */
}

.illustration {
  margin-top: 40px;
  flex: 1;
  display: flex;
  align-items: flex-end;
}

/* 修复图片固定宽度导致移动端撑破的问题 */
.illustration-img {
  width: 100%;
  max-width: 763px;
  height: auto;
  max-height: 569px;
  object-fit: contain; 
}

.text-content .title {
  font-size: 32px;
  font-weight: 500;
  color: #333;
  margin: 0 0 10px 0;
}

.text-content .subtitle {
  font-size: 28px;
  font-weight: 500;
  color: #333;
  margin: 0 0 20px 0;
}

.text-content .desc {
  font-size: 14px;
  color: #999;
  line-height: 1.5;
}

/* --- 右侧区域 --- */
.right-section {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  min-width: 0;
}

/* 内部小卡片 */
.inner-card {
  width: 100%;
  max-width: 450px;
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  padding: 40px;
  box-sizing: border-box;
  border: 1px solid #f0f0f0;
}

.upload-title {
  text-align: center;
  font-size: 22px;
  color: #333;
  margin: 0 0 30px 0;
  font-weight: 500;
}

/* 上传虚线框（作为 label 点击触发） */
.upload-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  border: 2px dashed #d0d7e6;
  background-color: #f8fbff;
  border-radius: 12px;
  padding: 40px 20px;
  margin-bottom: 40px;
  cursor: pointer;
  transition: all 0.3s ease;
}

/* 拖拽悬浮时的交互状态 */
.upload-area.is-dragover {
  border-color: #4a6cff;
  background-color: #eef2ff;
}

/* 隐藏原生 input */
.hidden-input {
  display: none;
}

.cloud-icon {
  width: 48px;
  height: 48px;
  margin-bottom: 15px;
}

.upload-text {
  font-size: 12px;
  color: #999;
  line-height: 1.6;
  margin: 0;
  transition: color 0.3s;
}

/* 有文件时文字高亮 */
.upload-text.has-file {
  color: #4a6cff;
  font-weight: 500;
  word-break: break-all;
}

/* 按钮组 */
.button-group {
  display: flex;
  justify-content: space-between;
  gap: 20px;
  margin-bottom: 40px;
}

.btn {
  flex: 1;
  padding: 12px 0;
  border-radius: 8px;
  border: none;
  font-size: 16px;
  cursor: pointer;
  color: #fff;
  transition: all 0.2s ease;
}

/* Hover 与 Active 状态交互 */
.btn:hover {
  filter: brightness(1.1);
  box-shadow: 0 4px 12px rgba(74, 108, 255, 0.3);
}

.btn:active {
  transform: scale(0.96);
  box-shadow: none;
}

.btn-last {
  background-color: #8ba4ff;
}

.btn-finish {
  background-color: #4a6cff;
}

/* 底部进度条 */
.stepper {
  display: flex;
  align-items: center;
  justify-content: center;
}

.step {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background-color: #fff;
  border: 2px solid #4a6cff;
  box-sizing: border-box;
}

.step.active {
  background-color: #4a6cff;
}

.line {
  width: 40px;
  height: 2px;
  background-color: #4a6cff;
  margin: 0 10px;
}

/* 响应式支持 (左右变上下) */
@media (max-width: 900px) {
  .main-card {
    flex-direction: column;
    padding: 30px 20px;
  }
  .left-section {
    padding-right: 0;
    margin-bottom: 40px;
  }
  .illustration {
    margin-top: 20px;
    justify-content: center;
  }
  .illustration-img {
    max-width: 80%; /* 移动端调整图片比例 */
  }
  .text-content {
    text-align: center;
  }
}
</style>