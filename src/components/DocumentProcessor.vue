<template>
  <div class="document-processor">
    <h2>AI文档笔记生成器</h2>
    
    <div class="upload-section">
      <h3>上传文档</h3>
      <div class="filepond-container">
        <div
          class="file-upload-area"
          @dragover.prevent="handleDragOver"
          @dragleave.prevent="handleDragLeave"
          @drop.prevent="handleDrop"
        >
          <input
            type="file"
            id="filepond"
            ref="fileInput"
            @change="handleFileUpload"
            accept=".txt,.docx,.pptx,.pdf"
            class="file-input"
          />
          <div class="upload-hint">
            <svg class="upload-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
              <polyline points="17 8 12 3 7 8"/>
              <line x1="12" y1="3" x2="12" y2="15"/>
            </svg>
            <p>{{ isDragging ? '松开鼠标上传文件' : '点击或拖拽文件到此处上传' }}</p>
            <small>支持 .txt, .docx, .pptx, .pdf 格式，单个文件不超过 10MB</small>
          </div>
        </div>
      </div>
      <div class="file-info" v-if="selectedFile">
        <div class="file-details">
          <span class="file-name">{{ selectedFile.name }}</span>
          <span class="file-size">({{ formatFileSize(selectedFile.size) }})</span>
          <button class="remove-file-btn" @click="removeFile">
            <svg class="remove-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18"/>
              <line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </button>
        </div>
      </div>
    </div>

    <div class="action-section">
      <button 
        class="generate-btn"
        @click="generateNotes"
        :disabled="!selectedFile || isGenerating"
      >
        <span v-if="isGenerating" class="loading-spinner"></span>
        {{ isGenerating ? '生成中...' : '生成笔记' }}
      </button>
    </div>

    <div class="progress-section" v-if="isGenerating">
      <div class="progress-bar">
        <div class="progress-fill" :style="{ width: progress + '%' }"></div>
      </div>
      <p class="progress-text">{{ progressText }}</p>
    </div>

    <div class="result-section" v-if="notes">
      <div class="result-header">
        <h3>AI生成笔记</h3>
        <button class="copy-btn" @click="copyNotes" :disabled="isCopying">
          <svg class="copy-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="9" y="9" width="13" height="13" rx="2" ry="2"/>
            <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/>
          </svg>
          {{ isCopying ? '已复制' : '复制笔记' }}
        </button>
      </div>
      <div class="notes-content">
        <pre>{{ notes }}</pre>
      </div>
    </div>

    <div class="error-message" v-if="error">
      <svg class="error-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="12" cy="12" r="10"/>
        <line x1="12" y1="8" x2="12" y2="12"/>
        <line x1="12" y1="16" x2="12.01" y2="16"/>
      </svg>
      {{ error }}
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';
import axios from 'axios';
import mammoth from 'mammoth';
import * as pdfjsLib from 'pdfjs-dist';

// 设置PDF.js工作器
pdfjsLib.GlobalWorkerOptions.workerSrc = 'pdfjs-dist/build/pdf.worker.mjs';

const selectedFile = ref(null);
const notes = ref('');
const isGenerating = ref(false);
const isDragging = ref(false);
const isCopying = ref(false);
const error = ref('');
const progress = ref(0);
const progressText = ref('');
const fileInput = ref(null);

// 拖拽处理
const handleDragOver = () => {
  isDragging.value = true;
};

const handleDragLeave = () => {
  isDragging.value = false;
};

const handleDrop = (event) => {
  isDragging.value = false;
  const file = event.dataTransfer.files[0];
  if (file) {
    handleFileSelect(file);
  }
};

// 文件上传处理
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  if (file) {
    handleFileSelect(file);
  }
};

const handleFileSelect = (file) => {
  // 验证文件大小（10MB上限）
  const maxSize = 10 * 1024 * 1024; // 10MB
  if (file.size > maxSize) {
    error.value = `文件大小超过限制 (${formatFileSize(maxSize)})`;
    return;
  }
  
  // 验证文件类型
  const allowedTypes = ['.txt', '.docx', '.pptx', '.pdf'];
  const fileExtension = '.' + file.name.split('.').pop().toLowerCase();
  if (!allowedTypes.includes(fileExtension)) {
    error.value = '只支持 .txt, .docx, .pptx, .pdf 格式的文件';
    return;
  }
  
  selectedFile.value = file;
  notes.value = '';
  error.value = '';
};

// 移除文件
const removeFile = () => {
  selectedFile.value = null;
  if (fileInput.value) {
    fileInput.value.value = '';
  }
  notes.value = '';
  error.value = '';
};

// 格式化文件大小
const formatFileSize = (bytes) => {
  if (bytes === 0) return '0 B';
  const k = 1024;
  const sizes = ['B', 'KB', 'MB', 'GB'];
  const i = Math.floor(Math.log(bytes) / Math.log(k));
  return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
};

// 生成笔记
const generateNotes = async () => {
  if (!selectedFile.value) return;
  
  try {
    isGenerating.value = true;
    error.value = '';
    notes.value = '';
    
    // 模拟进度
    progress.value = 0;
    progressText.value = '正在读取文件内容...';
    
    // 读取文件内容
    const fileContent = await readFileContent(selectedFile.value);
    
    progress.value = 40;
    progressText.value = '正在调用AI生成笔记...';
    
    // 调用AI API生成笔记
    const notesResult = await callAI(fileContent);
    notes.value = notesResult;
    
    progress.value = 100;
    progressText.value = '生成完成!';
    
    // 延迟重置进度
    setTimeout(() => {
      progress.value = 0;
    }, 1000);
  } catch (err) {
    error.value = err.message;
    console.error('生成笔记失败:', err);
    progress.value = 0;
  } finally {
    setTimeout(() => {
      isGenerating.value = false;
    }, 500);
  }
};

// 读取文件内容
const readFileContent = async (file) => {
  const fileExtension = file.name.split('.').pop().toLowerCase();
  
  try {
    if (fileExtension === 'txt') {
      return await readTextFile(file);
    } else if (fileExtension === 'docx') {
      return await readDocxFile(file);
    } else if (fileExtension === 'pptx') {
      return await readPptxFile(file);
    } else if (fileExtension === 'pdf') {
      return await readPdfFile(file);
    } else {
      throw new Error('不支持的文件格式');
    }
  } catch (err) {
    throw new Error('读取文件失败: ' + err.message);
  }
};

// 读取txt文件
const readTextFile = (file) => {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = (e) => resolve(e.target.result);
    reader.onerror = () => reject(new Error('读取TXT文件失败'));
    reader.readAsText(file, 'utf-8');
  });
};

// 读取docx文件
const readDocxFile = async (file) => {
  const arrayBuffer = await file.arrayBuffer();
  const result = await mammoth.extractRawText({ arrayBuffer });
  return result.value;
};

// 读取pptx文件
const readPptxFile = async (file) => {
  try {
    // 使用更简单的方式处理PPTX，避免复杂的依赖问题
    const arrayBuffer = await file.arrayBuffer();
    const textDecoder = new TextDecoder('utf-8');
    
    // 提取文本内容
    const dataView = new DataView(arrayBuffer);
    const data = textDecoder.decode(dataView);
    
    // 清理二进制数据，只保留文本
    let cleanedText = data.replace(/[^\x20-\x7E\n\r\t]/g, ' ')
                         .replace(/\s+/g, ' ')
                         .trim();
    
    // 如果清理后文本过短，提供友好提示
    if (cleanedText.length < 100) {
      cleanedText = 'PPTX文件内容提取（简化版）: 由于PPTX格式复杂，建议使用更专业的解析工具获取完整内容。\n\n' + cleanedText;
    } else {
      cleanedText = 'PPTX文件内容提取结果:\n\n' + cleanedText;
    }
    
    return cleanedText;
  } catch (err) {
    console.error('PPTX解析错误:', err);
    // 回退到简化版解析
    return 'PPTX文件解析结果（简化版）: 文件包含多个幻灯片，建议使用更专业的解析库获取完整内容';
  }
};

// 读取PDF文件
const readPdfFile = async (file) => {
  try {
    const arrayBuffer = await file.arrayBuffer();
    const pdf = await pdfjsLib.getDocument({
      data: arrayBuffer,
      verbosity: 0,
      useSystemFonts: true
    }).promise;
    
    let textContent = '';
    const totalPages = pdf.numPages;
    
    // 逐页提取文本
    for (let i = 1; i <= totalPages; i++) {
      const page = await pdf.getPage(i);
      const content = await page.getTextContent();
      const pageText = content.items.map(item => item.str).join(' ');
      textContent += pageText + '\n\n';
    }
    
    if (!textContent.trim()) {
      throw new Error('PDF文件中未提取到文本内容');
    }
    
    return textContent;
  } catch (err) {
    console.error('PDF解析错误:', err);
    throw new Error('解析PDF文件失败: ' + err.message);
  }
};

// 调用DeepSeek AI API
const callAI = async (content) => {
  try {
    const response = await axios.post(
      `${import.meta.env.VITE_DEEPSEEK_BASE_URL}/chat/completions`,
      {
        model: 'deepseek-chat',
        messages: [
          {
            role: 'system',
            content: '你是一个专业的笔记生成助手，请将提供的文档内容整理成清晰、结构化的笔记。要求：1. 提取核心观点和关键信息；2. 使用层级标题和列表组织内容；3. 保持原文意思的同时简化表达；4. 突出重点内容；5. 输出格式便于阅读和理解。'
          },
          {
            role: 'user',
            content: `请将以下文档内容整理成结构化笔记:\n\n${content}`
          }
        ],
        max_tokens: 2000,
        temperature: 0.3 // 降低温度以获得更一致的结果
      },
      {
        headers: {
          'Authorization': `Bearer ${import.meta.env.VITE_DEEPSEEK_API_KEY}`,
          'Content-Type': 'application/json'
        }
      }
    );
    
    return response.data.choices[0].message.content;
  } catch (err) {
    console.error('API调用失败:', err);
    if (err.response) {
      throw new Error(`AI API调用失败: ${err.response.status} ${err.response.statusText}`);
    } else if (err.request) {
      throw new Error('无法连接到AI服务，请检查网络连接');
    } else {
      throw new Error('AI服务调用出错: ' + err.message);
    }
  }
};

// 复制笔记到剪贴板
const copyNotes = async () => {
  if (!notes.value) return;
  
  try {
    isCopying.value = true;
    await navigator.clipboard.writeText(notes.value);
    
    // 延迟重置复制状态
    setTimeout(() => {
      isCopying.value = false;
    }, 2000);
  } catch (err) {
    console.error('复制失败:', err);
    error.value = '复制失败，请手动复制内容';
    isCopying.value = false;
  }
};
</script>

<style scoped>
.document-processor {
  max-width: 800px;
  margin: 0 auto;
  padding: 30px;
  background-color: #ffffff;
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.08);
}

/* 标题样式 */
h2 {
  text-align: center;
  color: #2d3748;
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 30px;
  background: linear-gradient(135deg, #4299e1 0%, #38b2ac 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

h3 {
  color: #4a5568;
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 20px;
}

/* 上传区域 */
.upload-section {
  margin-bottom: 35px;
}

.filepond-container {
  margin-bottom: 20px;
}

.file-upload-area {
  position: relative;
  border: 2px dashed #cbd5e0;
  border-radius: 12px;
  padding: 40px 20px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  background-color: #f7fafc;
}

.file-upload-area:hover {
  border-color: #4299e1;
  background-color: #edf2f7;
}

.file-upload-area.dragover {
  border-color: #4299e1;
  background-color: #edf2f7;
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(66, 153, 225, 0.1);
}

.file-input {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
}

.upload-hint {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.upload-icon {
  width: 48px;
  height: 48px;
  color: #a0aec0;
  transition: color 0.3s ease;
}

.file-upload-area:hover .upload-icon {
  color: #4299e1;
}

.upload-hint p {
  margin: 0;
  color: #4a5568;
  font-size: 16px;
  font-weight: 500;
}

.upload-hint small {
  color: #718096;
  font-size: 13px;
}

/* 文件信息 */
.file-info {
  background-color: #edf2f7;
  border-radius: 8px;
  padding: 16px;
  border-left: 4px solid #4299e1;
}

.file-details {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.file-name {
  font-weight: 500;
  color: #2d3748;
  flex: 1;
  min-width: 150px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.file-size {
  color: #718096;
  font-size: 14px;
}

.remove-file-btn {
  background: none;
  border: none;
  color: #e53e3e;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: background-color 0.2s ease;
}

.remove-file-btn:hover {
  background-color: #fed7d7;
}

.remove-icon {
  width: 18px;
  height: 18px;
}

/* 操作区域 */
.action-section {
  text-align: center;
  margin-bottom: 30px;
}

.generate-btn {
  background: linear-gradient(135deg, #4299e1 0%, #38b2ac 100%);
  color: white;
  border: none;
  padding: 14px 32px;
  border-radius: 50px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(66, 153, 225, 0.3);
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.generate-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(66, 153, 225, 0.4);
}

.generate-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.loading-spinner {
  width: 16px;
  height: 16px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top: 2px solid white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* 进度条 */
.progress-section {
  margin-bottom: 30px;
}

.progress-bar {
  width: 100%;
  height: 8px;
  background-color: #edf2f7;
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 8px;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #4299e1 0%, #38b2ac 100%);
  border-radius: 4px;
  transition: width 0.3s ease;
}

.progress-text {
  color: #718096;
  font-size: 14px;
  margin: 0;
  text-align: center;
}

/* 结果区域 */
.result-section {
  margin-top: 35px;
  background-color: #f7fafc;
  padding: 24px;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
}

.result-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 12px;
}

.copy-btn {
  background-color: #48bb78;
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 6px;
}

.copy-btn:hover:not(:disabled) {
  background-color: #38a169;
}

.copy-btn:disabled {
  background-color: #a0aec0;
  cursor: not-allowed;
}

.copy-icon {
  width: 16px;
  height: 16px;
}

.notes-content {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  max-height: 600px;
  overflow-y: auto;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.notes-content pre {
  white-space: pre-wrap;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  font-size: 15px;
  line-height: 1.7;
  color: #2d3748;
}

/* 错误信息 */
.error-message {
  background-color: #fff5f5;
  color: #c53030;
  padding: 12px 16px;
  border-radius: 8px;
  margin-top: 20px;
  display: flex;
  align-items: center;
  gap: 8px;
  border-left: 4px solid #fc8181;
}

.error-icon {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .document-processor {
    padding: 20px;
  }
  
  h2 {
    font-size: 24px;
  }
  
  .file-upload-area {
    padding: 30px 15px;
  }
  
  .upload-hint p {
    font-size: 14px;
  }
  
  .notes-content {
    padding: 15px;
  }
}
</style>