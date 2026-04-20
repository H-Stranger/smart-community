<template>
  <view class="mine-container">
    <!-- 用户卡片 -->
    <view class="user-card">
      <view class="user-avatar">
        <text class="avatar-char">{{ userInitial }}</text>
      </view>
      <view class="user-info">
        <text class="user-name">{{ displayName }}</text>
        <text class="user-address">{{ userAddress }}</text>
      </view>
      <view class="user-edit" @click="goEditProfile">
        <text class="edit-text">编辑</text>
      </view>
    </view>

    <!-- 积分/数据概览 -->
    <view class="stats-card">
      <view class="stat-block" @click="goPoints">
        <text class="stat-num green">{{ userInfo.points || 0 }}</text>
        <text class="stat-label">积分</text>
      </view>
      <view class="stat-divider"></view>
      <view class="stat-block" @click="goFeedback">
        <text class="stat-num">{{ userInfo.reportCount || 3 }}</text>
        <text class="stat-label">反馈数</text>
      </view>
      <view class="stat-divider"></view>
      <view class="stat-block">
        <text class="stat-num orange">{{ userInfo.surveyCount || 2 }}</text>
        <text class="stat-label">参与问卷</text>
      </view>
    </view>

    <!-- 菜单列表 -->
    <view class="menu-section">
      <view class="menu-item" @click="goFeedback">
        <text class="menu-icon">📬</text>
        <text class="menu-label">我的反馈</text>
        <view class="menu-right">
          <view v-if="pendingCount > 0" class="menu-badge">{{ pendingCount }}</view>
          <text class="menu-arrow">›</text>
        </view>
      </view>
      <view class="menu-item" @click="goPoints">
        <text class="menu-icon">🎁</text>
        <text class="menu-label">积分中心</text>
        <view class="menu-right">
          <text class="menu-sub">{{ userInfo.points || 0 }}积分可兑换</text>
          <text class="menu-arrow">›</text>
        </view>
      </view>
      <view class="menu-item" @click="navigateTo('/pages/survey/index')">
        <text class="menu-icon">📋</text>
        <text class="menu-label">问卷调查</text>
        <view class="menu-right">
          <text class="menu-arrow">›</text>
        </view>
      </view>
    </view>

    <view class="menu-section">
      <view class="menu-item" @click="toggleAnonymous">
        <text class="menu-icon">🎭</text>
        <text class="menu-label">匿名模式</text>
        <view class="menu-right">
          <switch
            :checked="userInfo.isAnonymous"
            color="#07c160"
            @change="onAnonymousChange"
          />
        </view>
      </view>
      <view class="menu-item" @click="showAbout">
        <text class="menu-icon">ℹ️</text>
        <text class="menu-label">关于智慧社区</text>
        <view class="menu-right">
          <text class="menu-arrow">›</text>
        </view>
      </view>
    </view>

    <view class="menu-section">
      <view class="menu-item danger" @click="handleLogout">
        <text class="menu-icon">🚪</text>
        <text class="menu-label danger-text">退出登录</text>
      </view>
    </view>

    <view style="height: 120rpx;"></view>
  </view>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'

const userInfo = reactive({
  name: '张三',
  phone: '13800138000',
  isAnonymous: false,
  communityName: '阳光花园',
  buildingName: '3号楼',
  roomName: '302',
  points: 85,
  reportCount: 3,
  surveyCount: 2
})

const displayName = computed(() => {
  if (userInfo.isAnonymous) {
    return '匿名用户_' + (userInfo.phone ? userInfo.phone.slice(-4) : '****')
  }
  return userInfo.name || '居民'
})

const userInitial = computed(() => displayName.value.charAt(0) || '居')

const userAddress = computed(() => {
  if (userInfo.communityName) {
    return `${userInfo.communityName} ${userInfo.buildingName} ${userInfo.roomName}`
  }
  return '未设置地址'
})

const pendingCount = ref(1)

onMounted(() => {
  const stored = uni.getStorageSync('userInfo')
  if (stored) {
    Object.assign(userInfo, stored)
  }
})

const onAnonymousChange = (e) => {
  userInfo.isAnonymous = e.detail.value
  const stored = uni.getStorageSync('userInfo') || {}
  uni.setStorageSync('userInfo', { ...stored, isAnonymous: userInfo.isAnonymous })
  uni.showToast({
    title: userInfo.isAnonymous ? '已开启匿名模式' : '已关闭匿名模式',
    icon: 'none'
  })
}

const toggleAnonymous = () => {
  userInfo.isAnonymous = !userInfo.isAnonymous
  const stored = uni.getStorageSync('userInfo') || {}
  uni.setStorageSync('userInfo', { ...stored, isAnonymous: userInfo.isAnonymous })
}

const goEditProfile = () => {
  uni.navigateTo({ url: '/pages/profile/profile' })
}

const goFeedback = () => {
  uni.navigateTo({ url: '/pages/mine/feedback' })
}

const goPoints = () => {
  uni.navigateTo({ url: '/pages/mine/points' })
}

const navigateTo = (path) => {
  uni.switchTab({ url: path })
}

const showAbout = () => {
  uni.showModal({
    title: '智慧社区',
    content: '版本 v1.0.0\n\n智慧社区小程序由街道办联合居委会共同打造，旨在构建居民与社区管理部门的高效沟通渠道。',
    showCancel: false
  })
}

const handleLogout = () => {
  uni.showModal({
    title: '确认退出',
    content: '退出后需要重新登录',
    success: (res) => {
      if (res.confirm) {
        uni.removeStorageSync('token')
        uni.removeStorageSync('userInfo')
        uni.reLaunch({ url: '/pages/login/login' })
      }
    }
  })
}
</script>

<style scoped>
.mine-container {
  background: #f4f6f9;
  min-height: 100vh;
}

/* 用户卡片 */
.user-card {
  background: linear-gradient(135deg, #07c160, #0a9e4e);
  padding: 40rpx 32rpx 60rpx;
  display: flex;
  align-items: center;
  gap: 24rpx;
}

.user-avatar {
  width: 112rpx;
  height: 112rpx;
  border-radius: 50%;
  background: rgba(255,255,255,0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  border: 3rpx solid rgba(255,255,255,0.4);
  flex-shrink: 0;
}

.avatar-char {
  font-size: 48rpx;
  color: #fff;
  font-weight: bold;
}

.user-info { flex: 1; }

.user-name {
  font-size: 36rpx;
  font-weight: bold;
  color: #fff;
  display: block;
  margin-bottom: 8rpx;
}

.user-address {
  font-size: 24rpx;
  color: rgba(255,255,255,0.8);
}

.user-edit {
  background: rgba(255,255,255,0.2);
  padding: 8rpx 24rpx;
  border-radius: 30rpx;
  border: 1rpx solid rgba(255,255,255,0.4);
}

.edit-text {
  font-size: 24rpx;
  color: #fff;
}

/* 统计卡片 */
.stats-card {
  background: #fff;
  margin: -32rpx 24rpx 0;
  border-radius: 20rpx;
  padding: 32rpx;
  display: flex;
  align-items: center;
  justify-content: space-around;
  box-shadow: 0 4rpx 20rpx rgba(0,0,0,0.1);
  position: relative;
  z-index: 1;
}

.stat-block {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
  flex: 1;
}

.stat-num {
  font-size: 48rpx;
  font-weight: bold;
  color: #333;
}

.stat-num.green { color: #07c160; }
.stat-num.orange { color: #f59e0b; }

.stat-label {
  font-size: 24rpx;
  color: #999;
}

.stat-divider {
  width: 1rpx;
  height: 60rpx;
  background: #f0f0f0;
}

/* 菜单 */
.menu-section {
  background: #fff;
  margin: 20rpx 24rpx 0;
  border-radius: 20rpx;
  overflow: hidden;
  box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.04);
}

.menu-item {
  display: flex;
  align-items: center;
  padding: 28rpx 32rpx;
  border-bottom: 1rpx solid #f5f5f5;
  gap: 20rpx;
}

.menu-item:last-child { border-bottom: none; }
.menu-item.danger { justify-content: center; }

.menu-icon { font-size: 40rpx; }

.menu-label {
  font-size: 30rpx;
  color: #333;
  flex: 1;
}

.menu-label.danger-text { color: #ef4444; }

.menu-right {
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.menu-badge {
  background: #ef4444;
  color: #fff;
  font-size: 20rpx;
  min-width: 36rpx;
  height: 36rpx;
  border-radius: 18rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 8rpx;
}

.menu-sub {
  font-size: 24rpx;
  color: #07c160;
}

.menu-arrow {
  font-size: 36rpx;
  color: #ccc;
}
</style>
