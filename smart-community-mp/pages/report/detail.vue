<template>
  <view class="detail-container">
    <!-- 状态卡片 -->
    <view class="status-card" :class="`status-bg-${report.status}`">
      <view class="status-icon-wrap">
        <text class="status-icon">{{ statusConfig[report.status]?.icon }}</text>
      </view>
      <view>
        <text class="status-title">{{ statusConfig[report.status]?.label }}</text>
        <text class="status-desc">{{ statusConfig[report.status]?.desc }}</text>
      </view>
    </view>

    <!-- 处理进度 -->
    <view class="section">
      <text class="sec-title">处理进度</text>
      <view class="timeline">
        <view
          v-for="(step, idx) in report.timeline"
          :key="idx"
          class="timeline-item"
        >
          <view class="timeline-left">
            <view :class="['timeline-dot', step.done ? 'dot-done' : 'dot-pending']">
              <text v-if="step.done" class="dot-check">✓</text>
            </view>
            <view v-if="idx < report.timeline.length - 1" :class="['timeline-line', step.done ? 'line-done' : '']"></view>
          </view>
          <view class="timeline-content">
            <text class="timeline-title" :class="step.done ? 'title-done' : ''">{{ step.title }}</text>
            <text class="timeline-time" v-if="step.time">{{ step.time }}</text>
            <text class="timeline-note" v-if="step.note">{{ step.note }}</text>
          </view>
        </view>
      </view>
    </view>

    <!-- 反馈详情 -->
    <view class="section">
      <text class="sec-title">反馈内容</text>
      <view class="info-row">
        <text class="info-label">问题类型</text>
        <text class="info-value">{{ report.category }}</text>
      </view>
      <view class="info-row">
        <text class="info-label">问题描述</text>
        <text class="info-value">{{ report.title }}</text>
      </view>
      <view class="info-row" v-if="report.desc">
        <text class="info-label">详细说明</text>
        <text class="info-value">{{ report.desc }}</text>
      </view>
      <view class="info-row">
        <text class="info-label">问题位置</text>
        <text class="info-value">📍 {{ report.address }}</text>
      </view>
      <view class="info-row">
        <text class="info-label">提交时间</text>
        <text class="info-value">{{ report.createdAt }}</text>
      </view>
    </view>

    <!-- 居民评价（仅在已完结状态显示） -->
    <view class="section" v-if="report.status === 'done' && !report.rated">
      <text class="sec-title">对处理结果评价</text>
      <view class="rating-row">
        <view
          v-for="n in 5"
          :key="n"
          :class="['rate-star', userRating >= n ? 'star-lit' : '']"
          @click="userRating = n"
        >
          {{ userRating >= n ? '★' : '☆' }}
        </view>
      </view>
      <textarea
        class="rate-comment"
        v-model="rateComment"
        placeholder="请对本次处理结果留下您的评价..."
        maxlength="200"
      />
      <button class="rate-btn" @click="submitRating">提交评价</button>
    </view>
    <view class="section rated-section" v-else-if="report.rated">
      <text class="sec-title">您的评价</text>
      <view class="rating-row">
        <text v-for="n in 5" :key="n" :class="['rate-star', report.rating >= n ? 'star-lit' : '']">
          {{ report.rating >= n ? '★' : '☆' }}
        </text>
      </view>
      <text class="rated-comment">{{ report.rateComment }}</text>
    </view>
  </view>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const report = ref({
  id: 1,
  title: '3号楼门口路灯长期不亮',
  desc: '路灯从上周五开始一直不亮，影响居民夜间出行安全，请尽快维修。',
  category: '路灯损坏',
  address: '阳光花园 3号楼门口',
  status: 'processing',
  createdAt: '2025-06-28 10:32',
  rated: false,
  rating: 0,
  rateComment: '',
  timeline: [
    { title: '居民提交反馈', time: '2025-06-28 10:32', note: '反馈已成功提交', done: true },
    { title: '物业审核通过', time: '2025-06-28 14:05', note: '已确认为有效反馈，派单处理', done: true },
    { title: '派工至维修人员', time: '2025-06-29 09:00', note: '维修师傅张工今日上门处理', done: true },
    { title: '维修处理中', time: null, note: null, done: false },
    { title: '处理完成，等待居民确认', time: null, note: null, done: false }
  ]
})

const statusConfig = {
  pending: { icon: '⏳', label: '待处理', desc: '您的反馈已提交，等待物业审核' },
  processing: { icon: '🔧', label: '处理中', desc: '工作人员正在处理您的反馈' },
  done: { icon: '✅', label: '已完结', desc: '问题已处理完毕，欢迎评价本次服务' },
  rated: { icon: '⭐', label: '已评价', desc: '感谢您的评价，帮助我们持续改进' }
}

const userRating = ref(0)
const rateComment = ref('')

onMounted(() => {
  const pages = getCurrentPages()
  const currentPage = pages[pages.length - 1]
  const options = currentPage.$page?.options || currentPage.options || {}
  // 实际项目中通过 options.id 从接口加载详情
  console.log('反馈详情 ID:', options.id)
})

const submitRating = async () => {
  if (userRating.value === 0) {
    uni.showToast({ title: '请选择星级评价', icon: 'none' })
    return
  }
  try {
    await new Promise((resolve, reject) => {
      uni.request({
        url: '/api/report/rate',
        method: 'POST',
        data: {
          reportId: report.value.id,
          rating: userRating.value,
          comment: rateComment.value,
          token: uni.getStorageSync('token') || ''
        },
        success: resolve,
        fail: reject
      })
    })
    report.value.rated = true
    report.value.rating = userRating.value
    report.value.rateComment = rateComment.value
    report.value.status = 'rated'
    uni.showToast({ title: '评价成功，感谢您的反馈！', icon: 'success' })
  } catch (err) {
    console.error('评价提交失败：', err)
    uni.showToast({ title: '提交失败，请稍后重试', icon: 'none' })
  }
}
</script>

<style scoped>
.detail-container {
  background: #f4f6f9;
  min-height: 100vh;
  padding-bottom: 60rpx;
}

/* 状态卡片 */
.status-card {
  display: flex;
  align-items: center;
  gap: 24rpx;
  padding: 40rpx 32rpx;
}

.status-bg-pending { background: linear-gradient(135deg, #f59e0b, #d97706); }
.status-bg-processing { background: linear-gradient(135deg, #3b82f6, #1d4ed8); }
.status-bg-done { background: linear-gradient(135deg, #07c160, #0a9e4e); }
.status-bg-rated { background: linear-gradient(135deg, #7c3aed, #5b21b6); }

.status-icon-wrap {
  width: 80rpx;
  height: 80rpx;
  border-radius: 50%;
  background: rgba(255,255,255,0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.status-icon { font-size: 44rpx; }

.status-title {
  font-size: 36rpx;
  font-weight: bold;
  color: #fff;
  display: block;
  margin-bottom: 8rpx;
}

.status-desc {
  font-size: 24rpx;
  color: rgba(255,255,255,0.85);
  display: block;
}

.section {
  background: #fff;
  margin: 20rpx 24rpx;
  border-radius: 20rpx;
  padding: 32rpx;
  box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.04);
}

.sec-title {
  font-size: 30rpx;
  font-weight: 600;
  color: #333;
  display: block;
  margin-bottom: 28rpx;
}

/* 时间轴 */
.timeline {
  padding-left: 8rpx;
}

.timeline-item {
  display: flex;
  gap: 20rpx;
}

.timeline-left {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 40rpx;
  flex-shrink: 0;
}

.timeline-dot {
  width: 36rpx;
  height: 36rpx;
  border-radius: 50%;
  border: 2rpx solid #ddd;
  background: #f9f9f9;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.timeline-dot.dot-done {
  background: #07c160;
  border-color: #07c160;
}

.dot-check { color: #fff; font-size: 20rpx; font-weight: bold; }

.timeline-line {
  width: 2rpx;
  flex: 1;
  background: #e5e7eb;
  margin: 6rpx 0;
  min-height: 40rpx;
}

.timeline-line.line-done { background: #07c160; }

.timeline-content {
  padding-bottom: 32rpx;
  flex: 1;
}

.timeline-title {
  font-size: 28rpx;
  color: #999;
  display: block;
  margin-bottom: 6rpx;
}

.timeline-title.title-done { color: #333; font-weight: 500; }

.timeline-time {
  font-size: 22rpx;
  color: #bbb;
  display: block;
  margin-bottom: 6rpx;
}

.timeline-note {
  font-size: 24rpx;
  color: #07c160;
  display: block;
}

/* 信息行 */
.info-row {
  display: flex;
  padding: 16rpx 0;
  border-bottom: 1rpx solid #f5f5f5;
  gap: 20rpx;
}

.info-row:last-child { border-bottom: none; }

.info-label {
  font-size: 26rpx;
  color: #999;
  width: 140rpx;
  flex-shrink: 0;
}

.info-value {
  font-size: 26rpx;
  color: #333;
  flex: 1;
  line-height: 1.5;
}

/* 评价 */
.rating-row {
  display: flex;
  gap: 16rpx;
  margin-bottom: 24rpx;
}

.rate-star {
  font-size: 56rpx;
  color: #ddd;
  line-height: 1;
}

.rate-star.star-lit { color: #f59e0b; }

.rate-comment {
  width: 100%;
  min-height: 120rpx;
  border: 2rpx solid #e5e7eb;
  border-radius: 12rpx;
  padding: 20rpx;
  font-size: 28rpx;
  color: #333;
  background: #fafafa;
  box-sizing: border-box;
  line-height: 1.6;
  margin-bottom: 24rpx;
}

.rate-btn {
  background: #07c160;
  color: #fff;
  font-size: 30rpx;
  height: 84rpx;
  border-radius: 42rpx;
  border: none;
  width: 100%;
}

.rated-section {}

.rated-comment {
  font-size: 26rpx;
  color: #666;
  line-height: 1.6;
  display: block;
}
</style>
