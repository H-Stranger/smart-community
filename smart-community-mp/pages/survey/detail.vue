<template>
  <view class="detail-container">
    <!-- 问卷头部 -->
    <view class="survey-header">
      <text class="survey-title">{{ surveyTitle }}</text>
      <text class="survey-desc">感谢您参与本次社区问卷调查，您的宝贵意见将帮助我们改善社区服务。</text>
      <view class="survey-meta">
        <text class="meta-text">预计用时：3-5分钟</text>
        <text class="meta-points">完成可获 +20 积分</text>
      </view>
    </view>

    <!-- 题目列表 -->
    <view class="questions-list">
      <view
        v-for="(q, index) in questions"
        :key="q.id"
        class="question-card"
      >
        <view class="question-header">
          <text class="question-index">{{ index + 1 }}</text>
          <text class="question-required" v-if="q.required">*</text>
          <text class="question-title">{{ q.title }}</text>
        </view>

        <!-- 满意度打分（李克特量表） -->
        <view v-if="q.type === 'rating'" class="rating-wrap">
          <view class="rating-labels">
            <text class="rating-label-text">非常不满意</text>
            <text class="rating-label-text">非常满意</text>
          </view>
          <view class="rating-stars">
            <view
              v-for="n in 5"
              :key="n"
              :class="['star-item', answers[q.id] >= n ? 'star-active' : '']"
              @click="setAnswer(q.id, n)"
            >
              <text class="star-text">{{ answers[q.id] >= n ? '★' : '☆' }}</text>
              <text class="star-label">{{ ratingLabels[n-1] }}</text>
            </view>
          </view>
        </view>

        <!-- 单选题 -->
        <view v-else-if="q.type === 'radio'" class="options-wrap">
          <view
            v-for="opt in q.options"
            :key="opt.value"
            :class="['option-item', answers[q.id] === opt.value ? 'option-selected' : '']"
            @click="setAnswer(q.id, opt.value)"
          >
            <view class="option-radio">
              <view v-if="answers[q.id] === opt.value" class="option-radio-dot"></view>
            </view>
            <text class="option-text">{{ opt.label }}</text>
          </view>
        </view>

        <!-- 多选题 -->
        <view v-else-if="q.type === 'checkbox'" class="options-wrap">
          <view
            v-for="opt in q.options"
            :key="opt.value"
            :class="['option-item', isChecked(q.id, opt.value) ? 'option-selected' : '']"
            @click="toggleCheckbox(q.id, opt.value)"
          >
            <view class="option-checkbox">
              <text v-if="isChecked(q.id, opt.value)" class="checkbox-check">✓</text>
            </view>
            <text class="option-text">{{ opt.label }}</text>
          </view>
        </view>

        <!-- 文字输入 -->
        <view v-else-if="q.type === 'text'" class="text-wrap">
          <textarea
            class="text-input"
            :placeholder="q.placeholder || '请输入您的意见或建议...'"
            :value="answers[q.id] || ''"
            maxlength="500"
            @input="(e) => setAnswer(q.id, e.detail.value)"
          />
          <text class="text-count">{{ (answers[q.id] || '').length }}/500</text>
        </view>

        <!-- 图片上传 -->
        <view v-else-if="q.type === 'image'" class="image-wrap">
          <view
            v-for="(img, imgIdx) in (answers[q.id] || [])"
            :key="imgIdx"
            class="image-preview-item"
          >
            <image :src="img" mode="aspectFill" class="preview-img" />
            <view class="img-del" @click="removeImage(q.id, imgIdx)">×</view>
          </view>
          <view
            v-if="(answers[q.id] || []).length < 3"
            class="image-add-btn"
            @click="addImage(q.id)"
          >
            <text class="image-add-icon">+</text>
            <text class="image-add-text">上传图片</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 提交按钮 -->
    <view class="submit-area">
      <button
        class="submit-btn"
        :loading="submitting"
        :disabled="submitting"
        @click="handleSubmit"
      >
        提交问卷
      </button>
    </view>
  </view>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'

const surveyTitle = ref('问卷填写')
const submitting = ref(false)

const ratingLabels = ['很差', '较差', '一般', '较好', '很好']

const questions = ref([
  {
    id: 'q1',
    type: 'rating',
    title: '您对本小区整体物业服务的满意程度如何？',
    required: true
  },
  {
    id: 'q2',
    type: 'radio',
    title: '您认为物业响应速度如何？',
    required: true,
    options: [
      { value: 'fast', label: '非常及时（30分钟内响应）' },
      { value: 'normal', label: '较为及时（1小时内响应）' },
      { value: 'slow', label: '响应较慢（超过1小时）' },
      { value: 'veryslow', label: '非常慢（超过24小时或无响应）' }
    ]
  },
  {
    id: 'q3',
    type: 'checkbox',
    title: '您认为小区目前最需要改善的方面是（可多选）？',
    required: true,
    options: [
      { value: 'parking', label: '停车管理' },
      { value: 'cleaning', label: '环境卫生' },
      { value: 'security', label: '安全保卫' },
      { value: 'greenery', label: '绿化维护' },
      { value: 'elevator', label: '电梯维保' },
      { value: 'service', label: '物业服务态度' }
    ]
  },
  {
    id: 'q4',
    type: 'rating',
    title: '您对小区安全保卫工作的满意程度？',
    required: true
  },
  {
    id: 'q5',
    type: 'radio',
    title: '您每月为小区物业缴纳的费用是否合理？',
    required: true,
    options: [
      { value: 'reasonable', label: '非常合理' },
      { value: 'acceptable', label: '基本合理' },
      { value: 'expensive', label: '略显偏高' },
      { value: 'too_expensive', label: '明显偏高' }
    ]
  },
  {
    id: 'q6',
    type: 'text',
    title: '请描述您遇到的主要问题或对物业的改进建议（选填）',
    required: false,
    placeholder: '请详细描述，以便我们针对性改进...'
  },
  {
    id: 'q7',
    type: 'image',
    title: '如有问题现场照片，可在此上传（选填，最多3张）',
    required: false
  }
])

const answers = reactive({})

onMounted(() => {
  const pages = getCurrentPages()
  const currentPage = pages[pages.length - 1]
  const options = currentPage.$page?.options || currentPage.options || {}
  if (options.title) {
    surveyTitle.value = decodeURIComponent(options.title)
  }
  // 初始化答案
  questions.value.forEach(q => {
    if (q.type === 'checkbox') answers[q.id] = []
    else if (q.type === 'image') answers[q.id] = []
    else answers[q.id] = null
  })
})

const setAnswer = (qid, value) => {
  answers[qid] = value
}

const isChecked = (qid, value) => {
  return (answers[qid] || []).includes(value)
}

const toggleCheckbox = (qid, value) => {
  if (!answers[qid]) answers[qid] = []
  const idx = answers[qid].indexOf(value)
  if (idx === -1) {
    answers[qid] = [...answers[qid], value]
  } else {
    answers[qid] = answers[qid].filter(v => v !== value)
  }
}

const addImage = (qid) => {
  uni.chooseImage({
    count: 3 - (answers[qid] || []).length,
    sizeType: ['compressed'],
    sourceType: ['album', 'camera'],
    success: (res) => {
      if (!answers[qid]) answers[qid] = []
      answers[qid] = [...answers[qid], ...res.tempFilePaths]
    }
  })
}

const removeImage = (qid, idx) => {
  answers[qid] = answers[qid].filter((_, i) => i !== idx)
}

const validate = () => {
  for (const q of questions.value) {
    if (!q.required) continue
    const ans = answers[q.id]
    if (q.type === 'checkbox' && (!ans || ans.length === 0)) {
      uni.showToast({ title: `请回答第 ${questions.value.indexOf(q) + 1} 题`, icon: 'none' })
      return false
    }
    if (q.type !== 'checkbox' && (ans === null || ans === undefined || ans === '')) {
      uni.showToast({ title: `请回答第 ${questions.value.indexOf(q) + 1} 题`, icon: 'none' })
      return false
    }
  }
  return true
}

const handleSubmit = async () => {
  if (!validate()) return
  submitting.value = true
  try {
    const payload = {
      surveyId: 1,
      answers: Object.entries(answers).map(([qid, value]) => ({ qid, value })),
      token: uni.getStorageSync('token') || ''
    }
    await new Promise((resolve, reject) => {
      uni.request({
        url: '/api/survey/submit',
        method: 'POST',
        data: payload,
        success: resolve,
        fail: reject
      })
    })
    uni.showToast({ title: '提交成功！已获得20积分', icon: 'success' })
    setTimeout(() => uni.navigateBack(), 1500)
  } catch (err) {
    console.error('问卷提交失败：', err)
    uni.showToast({ title: '提交失败，请稍后重试', icon: 'none' })
  } finally {
    submitting.value = false
  }
}
</script>

<style scoped>
.detail-container {
  background: #f4f6f9;
  min-height: 100vh;
  padding-bottom: 160rpx;
}

.survey-header {
  background: linear-gradient(135deg, #07c160, #0a9e4e);
  padding: 40rpx 32rpx;
}

.survey-title {
  font-size: 38rpx;
  font-weight: bold;
  color: #fff;
  display: block;
  margin-bottom: 16rpx;
  line-height: 1.4;
}

.survey-desc {
  font-size: 26rpx;
  color: rgba(255,255,255,0.85);
  line-height: 1.6;
  display: block;
  margin-bottom: 20rpx;
}

.survey-meta {
  display: flex;
  justify-content: space-between;
}

.meta-text { font-size: 22rpx; color: rgba(255,255,255,0.7); }
.meta-points { font-size: 22rpx; color: #fde68a; font-weight: 600; }

.questions-list {
  padding: 20rpx 24rpx 0;
}

.question-card {
  background: #fff;
  border-radius: 20rpx;
  padding: 32rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.04);
}

.question-header {
  display: flex;
  align-items: flex-start;
  margin-bottom: 24rpx;
  gap: 8rpx;
}

.question-index {
  background: #07c160;
  color: #fff;
  width: 44rpx;
  height: 44rpx;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22rpx;
  font-weight: bold;
  flex-shrink: 0;
  line-height: 44rpx;
  text-align: center;
}

.question-required {
  color: #ef4444;
  font-size: 32rpx;
  line-height: 1;
  flex-shrink: 0;
}

.question-title {
  font-size: 30rpx;
  color: #333;
  line-height: 1.5;
  flex: 1;
}

/* 满意度评分 */
.rating-wrap { padding: 8rpx 0; }

.rating-labels {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12rpx;
}

.rating-label-text {
  font-size: 22rpx;
  color: #999;
}

.rating-stars {
  display: flex;
  justify-content: space-around;
}

.star-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
  padding: 12rpx 16rpx;
  border-radius: 12rpx;
  transition: background 0.2s;
}

.star-item.star-active {
  background: #f0faf4;
}

.star-text {
  font-size: 56rpx;
  color: #ddd;
  line-height: 1;
}

.star-item.star-active .star-text {
  color: #f59e0b;
}

.star-label {
  font-size: 18rpx;
  color: #999;
}

/* 选项 */
.options-wrap {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.option-item {
  display: flex;
  align-items: center;
  gap: 16rpx;
  padding: 20rpx 24rpx;
  border-radius: 12rpx;
  border: 2rpx solid #e5e7eb;
  background: #fafafa;
}

.option-item.option-selected {
  border-color: #07c160;
  background: #f0faf4;
}

.option-radio {
  width: 36rpx;
  height: 36rpx;
  border-radius: 50%;
  border: 2rpx solid #ccc;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.option-item.option-selected .option-radio {
  border-color: #07c160;
}

.option-radio-dot {
  width: 20rpx;
  height: 20rpx;
  border-radius: 50%;
  background: #07c160;
}

.option-checkbox {
  width: 36rpx;
  height: 36rpx;
  border-radius: 8rpx;
  border: 2rpx solid #ccc;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  font-size: 22rpx;
  background: #fff;
}

.option-item.option-selected .option-checkbox {
  background: #07c160;
  border-color: #07c160;
  color: #fff;
}

.checkbox-check { color: #fff; font-size: 22rpx; }

.option-text {
  font-size: 28rpx;
  color: #333;
  flex: 1;
  line-height: 1.4;
}

/* 文字输入 */
.text-wrap {
  position: relative;
}

.text-input {
  width: 100%;
  min-height: 160rpx;
  border: 2rpx solid #e5e7eb;
  border-radius: 12rpx;
  padding: 20rpx;
  font-size: 28rpx;
  color: #333;
  background: #fafafa;
  box-sizing: border-box;
  line-height: 1.6;
}

.text-count {
  position: absolute;
  right: 12rpx;
  bottom: 12rpx;
  font-size: 20rpx;
  color: #bbb;
}

/* 图片上传 */
.image-wrap {
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx;
}

.image-preview-item {
  position: relative;
  width: 160rpx;
  height: 160rpx;
}

.preview-img {
  width: 160rpx;
  height: 160rpx;
  border-radius: 12rpx;
  object-fit: cover;
}

.img-del {
  position: absolute;
  top: -10rpx;
  right: -10rpx;
  width: 40rpx;
  height: 40rpx;
  border-radius: 50%;
  background: rgba(0,0,0,0.6);
  color: #fff;
  font-size: 28rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 40rpx;
  text-align: center;
}

.image-add-btn {
  width: 160rpx;
  height: 160rpx;
  border: 2rpx dashed #ccc;
  border-radius: 12rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8rpx;
  background: #fafafa;
}

.image-add-icon {
  font-size: 56rpx;
  color: #ccc;
  line-height: 1;
}

.image-add-text {
  font-size: 22rpx;
  color: #bbb;
}

/* 提交 */
.submit-area {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 24rpx 32rpx;
  background: #fff;
  box-shadow: 0 -2rpx 16rpx rgba(0,0,0,0.08);
}

.submit-btn {
  width: 100%;
  height: 96rpx;
  background: #07c160;
  color: #fff;
  font-size: 34rpx;
  font-weight: 500;
  border-radius: 48rpx;
  border: none;
}
</style>
