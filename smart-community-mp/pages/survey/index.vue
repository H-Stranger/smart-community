<template>
  <view class="survey-container">
    <!-- 筛选标签 -->
    <view class="filter-tabs">
      <view
        v-for="tab in tabs"
        :key="tab.key"
        :class="['filter-tab', activeTab === tab.key ? 'active' : '']"
        @click="activeTab = tab.key"
      >
        {{ tab.label }}
      </view>
    </view>

    <!-- 问卷列表 -->
    <view class="survey-list">
      <view
        v-for="survey in filteredSurveys"
        :key="survey.id"
        class="survey-card"
        @click="goDetail(survey)"
      >
        <view class="card-header">
          <view class="card-tag" :class="`tag-${survey.type}`">{{ survey.typeLabel }}</view>
          <view :class="['card-status', `status-${survey.status}`]">{{ survey.statusText }}</view>
        </view>
        <text class="card-title">{{ survey.title }}</text>
        <text class="card-desc">{{ survey.desc }}</text>
        <view class="card-footer">
          <view class="card-meta">
            <text class="meta-item">📅 截止 {{ survey.deadline }}</text>
            <text class="meta-item">👥 {{ survey.count }}人参与</text>
          </view>
          <view class="card-action">
            <text class="action-points">+{{ survey.points }}积分</text>
            <view :class="['action-btn', survey.answered ? 'answered' : '']">
              {{ survey.answered ? '已填写' : '去填写' }}
            </view>
          </view>
        </view>
      </view>
    </view>

    <view v-if="filteredSurveys.length === 0" class="empty-state">
      <text class="empty-icon">📭</text>
      <text class="empty-text">暂无相关问卷</text>
    </view>

    <view style="height: 120rpx;"></view>
  </view>
</template>

<script setup>
import { ref, computed } from 'vue'

const activeTab = ref('all')

const tabs = [
  { key: 'all', label: '全部' },
  { key: 'ongoing', label: '进行中' },
  { key: 'done', label: '已完成' },
  { key: 'expired', label: '已截止' }
]

const surveys = ref([
  {
    id: 1,
    title: '小区物业服务满意度调查',
    desc: '针对本小区物业服务质量的综合评价，您的反馈将直接影响服务改善方向。',
    type: 'satisfaction',
    typeLabel: '满意度',
    status: 'ongoing',
    statusText: '进行中',
    deadline: '2025-08-31',
    count: 238,
    points: 20,
    answered: false
  },
  {
    id: 2,
    title: '社区停车位需求专项调研',
    desc: '了解居民停车困难现状，为小区停车改造方案提供数据支撑。',
    type: 'research',
    typeLabel: '调研',
    status: 'ongoing',
    statusText: '进行中',
    deadline: '2025-07-15',
    count: 156,
    points: 15,
    answered: false
  },
  {
    id: 3,
    title: '环境卫生整治意见征集',
    desc: '就社区环境卫生问题收集居民意见，共同打造整洁社区。',
    type: 'opinion',
    typeLabel: '意见征集',
    status: 'ongoing',
    statusText: '进行中',
    deadline: '2025-09-30',
    count: 89,
    points: 10,
    answered: true
  },
  {
    id: 4,
    title: '电梯加装可行性意见调查',
    desc: '针对老旧楼栋加装电梯的可行性与意愿调查，请如实填写。',
    type: 'construction',
    typeLabel: '改造',
    status: 'expired',
    statusText: '已截止',
    deadline: '2025-05-30',
    count: 312,
    points: 25,
    answered: true
  }
])

const filteredSurveys = computed(() => {
  if (activeTab.value === 'all') return surveys.value
  if (activeTab.value === 'done') return surveys.value.filter(s => s.answered && s.status === 'ongoing')
  return surveys.value.filter(s => s.status === activeTab.value)
})

const goDetail = (survey) => {
  if (survey.status === 'expired') {
    uni.showToast({ title: '该问卷已截止', icon: 'none' })
    return
  }
  if (survey.answered) {
    uni.showToast({ title: '您已填写该问卷', icon: 'none' })
    return
  }
  uni.navigateTo({ url: `/pages/survey/detail?id=${survey.id}&title=${encodeURIComponent(survey.title)}` })
}
</script>

<style scoped>
.survey-container {
  background: #f4f6f9;
  min-height: 100vh;
}

.filter-tabs {
  display: flex;
  background: #fff;
  padding: 0 24rpx;
  gap: 8rpx;
}

.filter-tab {
  padding: 24rpx 20rpx;
  font-size: 28rpx;
  color: #666;
  border-bottom: 4rpx solid transparent;
  flex-shrink: 0;
}

.filter-tab.active {
  color: #07c160;
  border-bottom-color: #07c160;
  font-weight: 600;
}

.survey-list {
  padding: 20rpx 24rpx 0;
}

.survey-card {
  background: #fff;
  border-radius: 20rpx;
  padding: 32rpx;
  margin-bottom: 20rpx;
  box-shadow: 0 2rpx 12rpx rgba(0,0,0,0.05);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16rpx;
}

.card-tag {
  font-size: 22rpx;
  padding: 4rpx 16rpx;
  border-radius: 8rpx;
}

.tag-satisfaction { background: #e8f9ef; color: #07c160; }
.tag-research { background: #ede9fe; color: #7c3aed; }
.tag-opinion { background: #fef3c7; color: #d97706; }
.tag-construction { background: #fee2e2; color: #ef4444; }

.card-status {
  font-size: 22rpx;
  padding: 4rpx 16rpx;
  border-radius: 20rpx;
}

.status-ongoing { background: #e8f9ef; color: #07c160; }
.status-expired { background: #f3f4f6; color: #9ca3af; }

.card-title {
  font-size: 32rpx;
  font-weight: 600;
  color: #222;
  display: block;
  margin-bottom: 12rpx;
  line-height: 1.5;
}

.card-desc {
  font-size: 26rpx;
  color: #666;
  line-height: 1.6;
  display: block;
  margin-bottom: 24rpx;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-meta {
  display: flex;
  flex-direction: column;
  gap: 6rpx;
}

.meta-item {
  font-size: 22rpx;
  color: #999;
}

.card-action {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8rpx;
}

.action-points {
  font-size: 22rpx;
  color: #f59e0b;
  font-weight: 600;
}

.action-btn {
  background: #07c160;
  color: #fff;
  font-size: 24rpx;
  padding: 10rpx 28rpx;
  border-radius: 30rpx;
}

.action-btn.answered {
  background: #f3f4f6;
  color: #9ca3af;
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
