<template>
  <view class="home-container">
    <!-- 顶部用户信息栏 -->
    <view class="header-bar">
      <view class="user-info">
        <view class="avatar">
          <text class="avatar-text">{{ userInitial }}</text>
        </view>
        <view class="user-detail">
          <text class="user-name">{{ displayName }}</text>
          <text class="user-address">{{ userAddress }}</text>
        </view>
      </view>
      <view class="header-right">
        <text class="points-badge">积分 {{ points }}</text>
      </view>
    </view>

    <!-- 轮播公告 -->
    <swiper class="banner-swiper" autoplay indicator-dots circular :interval="4000">
      <swiper-item v-for="(banner, idx) in banners" :key="idx">
        <view class="banner-item" :style="{ background: banner.color }">
          <text class="banner-title">{{ banner.title }}</text>
          <text class="banner-desc">{{ banner.desc }}</text>
        </view>
      </swiper-item>
    </swiper>

    <!-- 快捷入口 -->
    <view class="section">
      <view class="section-header">
        <text class="section-title">快捷入口</text>
      </view>
      <view class="quick-entry-grid">
        <view
          v-for="entry in quickEntries"
          :key="entry.key"
          class="entry-item"
          @click="navigateTo(entry.path)"
        >
          <view class="entry-icon" :style="{ background: entry.color }">
            <text class="entry-icon-text">{{ entry.icon }}</text>
          </view>
          <text class="entry-label">{{ entry.label }}</text>
        </view>
      </view>
    </view>

    <!-- 进行中的问卷 -->
    <view class="section">
      <view class="section-header">
        <text class="section-title">城市体检问卷</text>
        <text class="section-more" @click="navigateTab('/pages/survey/index')">查看全部 ›</text>
      </view>
      <view
        v-for="survey in activeSurveys"
        :key="survey.id"
        class="survey-card"
        @click="goSurveyDetail(survey)"
      >
        <view class="survey-card-left">
          <view class="survey-tag" :class="survey.tagClass">{{ survey.tag }}</view>
          <text class="survey-title">{{ survey.title }}</text>
          <text class="survey-deadline">截止：{{ survey.deadline }}</text>
        </view>
        <view class="survey-card-right">
          <view class="survey-progress-circle">
            <text class="survey-progress-text">{{ survey.answered ? '已填' : '未填' }}</text>
          </view>
          <text class="survey-points">+{{ survey.points }}分</text>
        </view>
      </view>
    </view>

    <!-- 社区公告 -->
    <view class="section">
      <view class="section-header">
        <text class="section-title">社区公告</text>
      </view>
      <view
        v-for="notice in notices"
        :key="notice.id"
        class="notice-item"
      >
        <view class="notice-dot" :class="notice.urgent ? 'urgent' : ''"></view>
        <view class="notice-content">
          <text class="notice-title">{{ notice.title }}</text>
          <text class="notice-date">{{ notice.date }}</text>
        </view>
      </view>
    </view>

    <!-- 底部占位（避免被 tabBar 遮挡） -->
    <view style="height: 120rpx;"></view>
  </view>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const userInfo = ref({
  name: '',
  isAnonymous: false,
  phone: '',
  communityName: '',
  buildingName: '',
  roomName: '',
  points: 0
})

const displayName = computed(() => {
  if (userInfo.value.isAnonymous) {
    const phone = userInfo.value.phone
    return '匿名用户_' + (phone ? phone.slice(-4) : '****')
  }
  return userInfo.value.name || '居民'
})

const userInitial = computed(() => displayName.value.charAt(0) || '居')

const userAddress = computed(() => {
  const { communityName, buildingName, roomName } = userInfo.value
  if (communityName) return `${communityName} ${buildingName} ${roomName}`
  return '点击完善地址信息'
})

const points = computed(() => userInfo.value.points || 0)

const banners = ref([
  { title: '2025年度社区体检问卷', desc: '您的声音，让社区更美好 →', color: 'linear-gradient(135deg,#07c160,#0a9e4e)' },
  { title: '电梯加装意见征集', desc: '老旧小区改造，欢迎建议 →', color: 'linear-gradient(135deg,#3b82f6,#1d4ed8)' },
  { title: '社区满意度调查', desc: '参与即可获得20积分 →', color: 'linear-gradient(135deg,#f59e0b,#d97706)' }
])

const quickEntries = ref([
  { key: 'survey', label: '问卷调查', icon: '📋', color: '#e8f9ef', path: '/pages/survey/index' },
  { key: 'report', label: '随手拍', icon: '📷', color: '#fef3c7', path: '/pages/report/index' },
  { key: 'feedback', label: '我的反馈', icon: '📬', color: '#ede9fe', path: '/pages/mine/feedback' },
  { key: 'points', label: '积分中心', icon: '🎁', color: '#fee2e2', path: '/pages/mine/points' }
])

const activeSurveys = ref([
  { id: 1, title: '小区物业服务满意度调查', tag: '新', tagClass: 'tag-new', deadline: '2025-08-31', answered: false, points: 20 },
  { id: 2, title: '社区停车位需求调研', tag: '热', tagClass: 'tag-hot', deadline: '2025-07-15', answered: false, points: 15 },
  { id: 3, title: '环境卫生整治意见征集', tag: '进行中', tagClass: 'tag-going', deadline: '2025-09-30', answered: true, points: 10 }
])

const notices = ref([
  { id: 1, title: '关于小区门禁系统升级的通知', date: '2025-07-01', urgent: true },
  { id: 2, title: '本周六社区大扫除活动安排', date: '2025-06-28', urgent: false },
  { id: 3, title: '停水通知：7月5日上午8:00-12:00', date: '2025-06-25', urgent: true },
  { id: 4, title: '2025年度社区体检报告发布', date: '2025-06-20', urgent: false }
])

onMounted(() => {
  // 从本地缓存加载用户信息
  const stored = uni.getStorageSync('userInfo')
  if (stored) {
    userInfo.value = { ...userInfo.value, ...stored }
  }
})

const navigateTo = (path) => {
  uni.navigateTo({ url: path })
}

const navigateTab = (path) => {
  uni.switchTab({ url: path })
}

const goSurveyDetail = (survey) => {
  if (survey.answered) {
    uni.showToast({ title: '您已填写该问卷', icon: 'none' })
    return
  }
  uni.navigateTo({ url: `/pages/survey/detail?id=${survey.id}&title=${encodeURIComponent(survey.title)}` })
}
</script>

<style scoped>
.home-container {
  background: #f4f6f9;
  min-height: 100vh;
}

/* 顶部用户栏 */
.header-bar {
  background: linear-gradient(135deg, #07c160, #0a9e4e);
  padding: 32rpx 32rpx 40rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 20rpx;
}

.avatar {
  width: 80rpx;
  height: 80rpx;
  border-radius: 50%;
  background: rgba(255,255,255,0.3);
  display: flex;
  align-items: center;
  justify-content: center;
}

.avatar-text {
  font-size: 32rpx;
  color: #fff;
  font-weight: bold;
}

.user-name {
  font-size: 32rpx;
  color: #fff;
  font-weight: 600;
  display: block;
}

.user-address {
  font-size: 24rpx;
  color: rgba(255,255,255,0.8);
  margin-top: 4rpx;
  display: block;
}

.points-badge {
  background: rgba(255,255,255,0.2);
  color: #fff;
  font-size: 24rpx;
  padding: 8rpx 20rpx;
  border-radius: 30rpx;
  border: 1rpx solid rgba(255,255,255,0.4);
}

/* 轮播 */
.banner-swiper {
  height: 220rpx;
  margin-top: -20rpx;
}

.banner-item {
  height: 220rpx;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 40rpx;
  border-radius: 0 0 24rpx 24rpx;
}

.banner-title {
  font-size: 36rpx;
  color: #fff;
  font-weight: bold;
  margin-bottom: 12rpx;
}

.banner-desc {
  font-size: 26rpx;
  color: rgba(255,255,255,0.85);
}

/* 通用区块 */
.section {
  background: #fff;
  margin: 20rpx 24rpx;
  border-radius: 20rpx;
  padding: 32rpx;
  box-shadow: 0 2rpx 12rpx rgba(0,0,0,0.05);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 28rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #333;
}

.section-more {
  font-size: 26rpx;
  color: #07c160;
}

/* 快捷入口 */
.quick-entry-grid {
  display: flex;
  justify-content: space-between;
}

.entry-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12rpx;
  flex: 1;
}

.entry-icon {
  width: 96rpx;
  height: 96rpx;
  border-radius: 24rpx;
  display: flex;
  align-items: center;
  justify-content: center;
}

.entry-icon-text {
  font-size: 44rpx;
}

.entry-label {
  font-size: 24rpx;
  color: #555;
  text-align: center;
}

/* 问卷卡片 */
.survey-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24rpx 0;
  border-bottom: 1rpx solid #f5f5f5;
}

.survey-card:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.survey-card-left {
  flex: 1;
}

.survey-tag {
  display: inline-block;
  font-size: 20rpx;
  padding: 4rpx 12rpx;
  border-radius: 6rpx;
  margin-bottom: 10rpx;
}

.tag-new { background: #fee2e2; color: #ef4444; }
.tag-hot { background: #fef3c7; color: #f59e0b; }
.tag-going { background: #e8f9ef; color: #07c160; }

.survey-title {
  font-size: 28rpx;
  color: #333;
  display: block;
  margin-bottom: 8rpx;
  line-height: 1.5;
}

.survey-deadline {
  font-size: 22rpx;
  color: #999;
}

.survey-card-right {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
  margin-left: 20rpx;
}

.survey-progress-circle {
  width: 80rpx;
  height: 80rpx;
  border-radius: 50%;
  background: #f0faf4;
  border: 3rpx solid #07c160;
  display: flex;
  align-items: center;
  justify-content: center;
}

.survey-progress-text {
  font-size: 20rpx;
  color: #07c160;
}

.survey-points {
  font-size: 22rpx;
  color: #f59e0b;
  font-weight: 600;
}

/* 公告列表 */
.notice-item {
  display: flex;
  align-items: flex-start;
  gap: 16rpx;
  padding: 16rpx 0;
  border-bottom: 1rpx solid #f5f5f5;
}

.notice-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.notice-dot {
  width: 14rpx;
  height: 14rpx;
  border-radius: 50%;
  background: #ccc;
  margin-top: 10rpx;
  flex-shrink: 0;
}

.notice-dot.urgent {
  background: #ef4444;
}

.notice-title {
  font-size: 28rpx;
  color: #333;
  display: block;
  line-height: 1.5;
}

.notice-date {
  font-size: 22rpx;
  color: #999;
  margin-top: 4rpx;
  display: block;
}
</style>

