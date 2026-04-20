<template>
  <view class="feedback-container">
    <!-- 状态筛选 -->
    <view class="filter-tabs">
      <view
        v-for="tab in tabs"
        :key="tab.key"
        :class="['filter-tab', activeTab === tab.key ? 'active' : '']"
        @click="activeTab = tab.key"
      >
        <text>{{ tab.label }}</text>
        <view v-if="tab.count > 0" class="tab-badge">{{ tab.count }}</view>
      </view>
    </view>

    <!-- 反馈列表 -->
    <view class="feedback-list">
      <view
        v-for="item in filteredList"
        :key="item.id"
        class="feedback-card"
        @click="goDetail(item)"
      >
        <view class="card-header">
          <view :class="['status-badge', `badge-${item.status}`]">{{ item.statusText }}</view>
          <text class="card-date">{{ item.createdAt }}</text>
        </view>
        <text class="card-title">{{ item.title }}</text>
        <text class="card-address">📍 {{ item.address }}</text>
        <view class="card-footer">
          <view class="category-tag">{{ item.categoryIcon }} {{ item.category }}</view>
          <text class="card-progress">{{ item.progressText }}</text>
        </view>
        <!-- 待评价提示 -->
        <view v-if="item.status === 'done' && !item.rated" class="rate-tip">
          点击评价本次处理结果 →
        </view>
      </view>
    </view>

    <view v-if="filteredList.length === 0" class="empty-state">
      <text class="empty-icon">📭</text>
      <text class="empty-text">暂无{{ activeTab === 'all' ? '' : tabs.find(t=>t.key===activeTab)?.label }}反馈</text>
      <view class="empty-btn" @click="goCreate">去提交反馈</view>
    </view>

    <view style="height: 60rpx;"></view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue'

const activeTab = ref('all')

const feedbackList = ref([
  {
    id: 1,
    title: '3号楼门口路灯长期不亮',
    category: '路灯损坏',
    categoryIcon: '💡',
    address: '阳光花园 3号楼门口',
    status: 'processing',
    statusText: '处理中',
    progressText: '维修人员今日上门',
    rated: false,
    createdAt: '2025-06-28'
  },
  {
    id: 2,
    title: '地下车库B区出口垃圾堆积',
    category: '垃圾堆积',
    categoryIcon: '🗑️',
    address: '阳光花园 地下车库B区',
    status: 'done',
    statusText: '已完结',
    progressText: '已于2025-06-25清理完毕',
    rated: false,
    createdAt: '2025-06-20'
  },
  {
    id: 3,
    title: '主干道违规停车影响通行',
    category: '违规停车',
    categoryIcon: '🚗',
    address: '阳光花园 主干道入口',
    status: 'pending',
    statusText: '待处理',
    progressText: '等待物业审核',
    rated: false,
    createdAt: '2025-07-01'
  }
])

const tabs = computed(() => [
  { key: 'all', label: '全部', count: 0 },
  { key: 'pending', label: '待处理', count: feedbackList.value.filter(f => f.status === 'pending').length },
  { key: 'processing', label: '处理中', count: feedbackList.value.filter(f => f.status === 'processing').length },
  { key: 'done', label: '已完结', count: feedbackList.value.filter(f => f.status === 'done' && !f.rated).length }
])

const filteredList = computed(() => {
  if (activeTab.value === 'all') return feedbackList.value
  return feedbackList.value.filter(f => f.status === activeTab.value)
})

const goDetail = (item) => {
  uni.navigateTo({ url: `/pages/report/detail?id=${item.id}` })
}

const goCreate = () => {
  uni.navigateTo({ url: '/pages/report/create' })
}
</script>

<style scoped>
.feedback-container {
  background: #f4f6f9;
  min-height: 100vh;
}

.filter-tabs {
  display: flex;
  background: #fff;
  padding: 0 16rpx;
  gap: 4rpx;
}

.filter-tab {
  display: flex;
  align-items: center;
  gap: 8rpx;
  padding: 24rpx 16rpx;
  font-size: 28rpx;
  color: #666;
  border-bottom: 4rpx solid transparent;
  flex-shrink: 0;
  white-space: nowrap;
}

.filter-tab.active {
  color: #07c160;
  border-bottom-color: #07c160;
  font-weight: 600;
}

.tab-badge {
  background: #ef4444;
  color: #fff;
  font-size: 18rpx;
  min-width: 32rpx;
  height: 32rpx;
  border-radius: 16rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 6rpx;
}

.feedback-list {
  padding: 20rpx 24rpx 0;
}

.feedback-card {
  background: #fff;
  border-radius: 20rpx;
  padding: 28rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.04);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16rpx;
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

.card-date {
  font-size: 22rpx;
  color: #bbb;
}

.card-title {
  font-size: 30rpx;
  font-weight: 600;
  color: #333;
  display: block;
  margin-bottom: 12rpx;
  line-height: 1.4;
}

.card-address {
  font-size: 24rpx;
  color: #999;
  display: block;
  margin-bottom: 20rpx;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.category-tag {
  font-size: 22rpx;
  color: #666;
  background: #f3f4f6;
  padding: 6rpx 16rpx;
  border-radius: 20rpx;
}

.card-progress {
  font-size: 22rpx;
  color: #07c160;
}

.rate-tip {
  margin-top: 16rpx;
  padding: 12rpx 20rpx;
  background: #fef3c7;
  border-radius: 10rpx;
  font-size: 24rpx;
  color: #d97706;
  text-align: center;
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

.empty-btn {
  background: #07c160;
  color: #fff;
  font-size: 28rpx;
  padding: 16rpx 48rpx;
  border-radius: 40rpx;
  margin-top: 20rpx;
}
</style>
