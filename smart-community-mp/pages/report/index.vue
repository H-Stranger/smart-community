<template>
  <view class="report-container">
    <!-- 发起新反馈按钮 -->
    <view class="new-report-bar" @click="goCreate">
      <view class="new-report-left">
        <text class="new-report-icon">📷</text>
        <view>
          <text class="new-report-title">发现问题？随手拍！</text>
          <text class="new-report-sub">路灯损坏、垃圾堆积、违规停车...</text>
        </view>
      </view>
      <text class="new-report-arrow">›</text>
    </view>

    <!-- 状态统计 -->
    <view class="stats-row">
      <view
        v-for="stat in stats"
        :key="stat.key"
        :class="['stat-item', filterStatus === stat.key ? 'stat-active' : '']"
        @click="filterStatus = stat.key"
      >
        <text class="stat-num" :style="{ color: stat.color }">{{ stat.count }}</text>
        <text class="stat-label">{{ stat.label }}</text>
      </view>
    </view>

    <!-- 反馈列表 -->
    <view class="report-list">
      <view
        v-for="item in filteredReports"
        :key="item.id"
        class="report-card"
        @click="goDetail(item)"
      >
        <view class="card-top">
          <view class="report-thumb-wrap" v-if="item.images && item.images.length">
            <view class="report-thumb-placeholder">
              <text class="thumb-icon">🖼️</text>
            </view>
          </view>
          <view class="card-info">
            <view class="card-row">
              <view :class="['status-badge', `badge-${item.status}`]">{{ item.statusText }}</view>
              <text class="category-text">{{ item.category }}</text>
            </view>
            <text class="card-title">{{ item.title }}</text>
            <text class="card-address">📍 {{ item.address }}</text>
          </view>
        </view>
        <view class="card-bottom">
          <text class="card-date">{{ item.createdAt }}</text>
          <text class="card-progress">{{ item.progressText }}</text>
        </view>
      </view>
    </view>

    <view v-if="filteredReports.length === 0" class="empty-state">
      <text class="empty-icon">📭</text>
      <text class="empty-text">暂无反馈记录</text>
    </view>

    <view style="height: 120rpx;"></view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue'

const filterStatus = ref('all')

const myReports = ref([
  {
    id: 1,
    title: '3号楼门口路灯长期不亮',
    category: '路灯损坏',
    address: '阳光花园 3号楼门口',
    status: 'processing',
    statusText: '处理中',
    progressText: '已派工 → 维修人员今日上门',
    images: ['placeholder'],
    createdAt: '2025-06-28'
  },
  {
    id: 2,
    title: '地下车库B区出口垃圾堆积',
    category: '垃圾堆积',
    address: '阳光花园 地下车库B区',
    status: 'done',
    statusText: '已完结',
    progressText: '已于2025-06-25清理完毕',
    images: ['placeholder'],
    createdAt: '2025-06-20'
  },
  {
    id: 3,
    title: '主干道违规停车影响通行',
    category: '违规停车',
    address: '阳光花园 主干道入口',
    status: 'pending',
    statusText: '待处理',
    progressText: '已提交，等待审核',
    images: [],
    createdAt: '2025-07-01'
  }
])

const stats = computed(() => [
  { key: 'all', label: '全部', count: myReports.value.length, color: '#333' },
  { key: 'pending', label: '待处理', count: myReports.value.filter(r => r.status === 'pending').length, color: '#f59e0b' },
  { key: 'processing', label: '处理中', count: myReports.value.filter(r => r.status === 'processing').length, color: '#3b82f6' },
  { key: 'done', label: '已完结', count: myReports.value.filter(r => r.status === 'done').length, color: '#07c160' }
])

const filteredReports = computed(() => {
  if (filterStatus.value === 'all') return myReports.value
  return myReports.value.filter(r => r.status === filterStatus.value)
})

const goCreate = () => {
  uni.navigateTo({ url: '/pages/report/create' })
}

const goDetail = (item) => {
  uni.navigateTo({ url: `/pages/report/detail?id=${item.id}` })
}
</script>

<style scoped>
.report-container {
  background: #f4f6f9;
  min-height: 100vh;
}

.new-report-bar {
  background: linear-gradient(135deg, #f59e0b, #d97706);
  margin: 20rpx 24rpx;
  border-radius: 20rpx;
  padding: 28rpx 32rpx;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-shadow: 0 4rpx 16rpx rgba(245,158,11,0.3);
}

.new-report-left {
  display: flex;
  align-items: center;
  gap: 20rpx;
}

.new-report-icon { font-size: 48rpx; }

.new-report-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #fff;
  display: block;
  margin-bottom: 6rpx;
}

.new-report-sub {
  font-size: 22rpx;
  color: rgba(255,255,255,0.85);
}

.new-report-arrow {
  font-size: 48rpx;
  color: rgba(255,255,255,0.7);
}

.stats-row {
  display: flex;
  background: #fff;
  margin: 0 24rpx 20rpx;
  border-radius: 16rpx;
  overflow: hidden;
}

.stat-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 24rpx 0;
  gap: 6rpx;
  border-bottom: 4rpx solid transparent;
}

.stat-item.stat-active {
  border-bottom-color: #07c160;
  background: #f9fffe;
}

.stat-num {
  font-size: 40rpx;
  font-weight: bold;
}

.stat-label {
  font-size: 22rpx;
  color: #666;
}

.report-list {
  padding: 0 24rpx;
}

.report-card {
  background: #fff;
  border-radius: 20rpx;
  padding: 28rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 12rpx rgba(0,0,0,0.05);
}

.card-top {
  display: flex;
  gap: 20rpx;
  margin-bottom: 20rpx;
}

.report-thumb-wrap {
  flex-shrink: 0;
}

.report-thumb-placeholder {
  width: 120rpx;
  height: 120rpx;
  border-radius: 12rpx;
  background: #f3f4f6;
  display: flex;
  align-items: center;
  justify-content: center;
}

.thumb-icon { font-size: 48rpx; }

.card-info { flex: 1; }

.card-row {
  display: flex;
  align-items: center;
  gap: 12rpx;
  margin-bottom: 12rpx;
}

.status-badge {
  font-size: 20rpx;
  padding: 4rpx 16rpx;
  border-radius: 20rpx;
}

.badge-pending { background: #fef3c7; color: #d97706; }
.badge-processing { background: #dbeafe; color: #2563eb; }
.badge-done { background: #e8f9ef; color: #07c160; }
.badge-rated { background: #f3e8ff; color: #7c3aed; }

.category-text {
  font-size: 24rpx;
  color: #666;
}

.card-title {
  font-size: 30rpx;
  font-weight: 600;
  color: #333;
  display: block;
  margin-bottom: 10rpx;
  line-height: 1.4;
}

.card-address {
  font-size: 24rpx;
  color: #999;
}

.card-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 16rpx;
  border-top: 1rpx solid #f5f5f5;
}

.card-date { font-size: 22rpx; color: #bbb; }

.card-progress {
  font-size: 22rpx;
  color: #07c160;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 120rpx 0;
  gap: 20rpx;
}

.empty-icon { font-size: 80rpx; }
.empty-text { font-size: 28rpx; color: #999; }
</style>
