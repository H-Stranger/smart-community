<template>
  <view class="points-container">
    <!-- 积分余额卡 -->
    <view class="points-banner">
      <view class="points-label">我的积分</view>
      <view class="points-value-row">
        <text class="points-num">{{ totalPoints }}</text>
        <text class="points-unit">分</text>
      </view>
      <view class="points-tips">
        <text class="points-tip-text">填写问卷 +10~25分 | 反馈被采纳 +15分 | 每日签到 +3分</text>
      </view>
    </view>

    <!-- 兑换商品 -->
    <view class="section">
      <view class="section-header">
        <text class="sec-title">积分兑换</text>
        <text class="sec-sub">已上架 {{ coupons.length }} 款优惠</text>
      </view>
      <view class="coupon-grid">
        <view
          v-for="coupon in coupons"
          :key="coupon.id"
          class="coupon-card"
          @click="exchangeCoupon(coupon)"
        >
          <view class="coupon-top" :style="{ background: coupon.color }">
            <text class="coupon-discount">{{ coupon.discount }}</text>
            <text class="coupon-merchant">{{ coupon.merchant }}</text>
          </view>
          <view class="coupon-bottom">
            <text class="coupon-desc">{{ coupon.desc }}</text>
            <view class="coupon-footer">
              <text class="coupon-cost">{{ coupon.cost }}积分</text>
              <view
                :class="['coupon-btn', totalPoints < coupon.cost ? 'btn-disabled' : '']"
                @click.stop="exchangeCoupon(coupon)"
              >
                {{ totalPoints >= coupon.cost ? '立即兑换' : '积分不足' }}
              </view>
            </view>
          </view>
        </view>
      </view>
    </view>

    <!-- 积分明细 -->
    <view class="section">
      <view class="section-header">
        <text class="sec-title">积分明细</text>
      </view>
      <view
        v-for="record in pointsHistory"
        :key="record.id"
        class="record-item"
      >
        <view class="record-left">
          <text class="record-icon">{{ record.icon }}</text>
          <view>
            <text class="record-title">{{ record.title }}</text>
            <text class="record-time">{{ record.time }}</text>
          </view>
        </view>
        <text :class="['record-points', record.delta > 0 ? 'points-add' : 'points-sub']">
          {{ record.delta > 0 ? '+' : '' }}{{ record.delta }}
        </text>
      </view>
    </view>

    <view style="height: 60rpx;"></view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

const totalPoints = ref(85)

const coupons = ref([
  {
    id: 1,
    discount: '满10减5',
    merchant: '社区超市',
    desc: '适用于社区超市任意商品购买，满10元可减5元',
    cost: 30,
    color: 'linear-gradient(135deg, #07c160, #0a9e4e)'
  },
  {
    id: 2,
    discount: '9折优惠',
    merchant: '周边餐厅',
    desc: '合作餐厅任意消费享9折，不与其他优惠叠加',
    cost: 50,
    color: 'linear-gradient(135deg, #f59e0b, #d97706)'
  },
  {
    id: 3,
    discount: '免费停车',
    merchant: '小区停车场',
    desc: '小区地下停车场免费停车2小时',
    cost: 20,
    color: 'linear-gradient(135deg, #3b82f6, #1d4ed8)'
  },
  {
    id: 4,
    discount: '满50减10',
    merchant: '药店',
    desc: '社区药店消费满50元减10元，限部分商品',
    cost: 40,
    color: 'linear-gradient(135deg, #ec4899, #be185d)'
  }
])

const pointsHistory = ref([
  { id: 1, icon: '📋', title: '填写《物业满意度问卷》', time: '2025-06-28 14:30', delta: 20 },
  { id: 2, icon: '📷', title: '随手拍反馈被采纳', time: '2025-06-26 10:15', delta: 15 },
  { id: 3, icon: '📋', title: '填写《环境卫生意见征集》', time: '2025-06-20 09:45', delta: 10 },
  { id: 4, icon: '📅', title: '每日签到', time: '2025-07-01 08:00', delta: 3 },
  { id: 5, icon: '🎁', title: '兑换社区超市优惠券', time: '2025-06-15 16:20', delta: -30 },
  { id: 6, icon: '📅', title: '每日签到', time: '2025-06-30 08:05', delta: 3 }
])

const exchangeCoupon = (coupon) => {
  if (totalPoints.value < coupon.cost) {
    uni.showToast({ title: `积分不足，还需 ${coupon.cost - totalPoints.value} 积分`, icon: 'none' })
    return
  }
  uni.showModal({
    title: '确认兑换',
    content: `确认使用 ${coupon.cost} 积分兑换【${coupon.merchant} ${coupon.discount}】？`,
    success: (res) => {
      if (res.confirm) {
        // 调用后端兑换接口
        uni.request({
          url: '/api/points/exchange',
          method: 'POST',
          data: {
            couponId: coupon.id,
            cost: coupon.cost,
            token: uni.getStorageSync('token') || ''
          },
          success: () => {
            totalPoints.value -= coupon.cost
            pointsHistory.value.unshift({
              id: Date.now(),
              icon: '🎁',
              title: `兑换${coupon.merchant}${coupon.discount}`,
              time: new Date().toLocaleString('zh-CN').replace(/\//g, '-'),
              delta: -coupon.cost
            })
            uni.showToast({ title: '兑换成功！优惠券已到账', icon: 'success' })
          },
          fail: () => {
            uni.showToast({ title: '兑换失败，请稍后重试', icon: 'none' })
          }
        })
      }
    }
  })
}
</script>

<style scoped>
.points-container {
  background: #f4f6f9;
  min-height: 100vh;
}

/* 积分横幅 */
.points-banner {
  background: linear-gradient(135deg, #07c160, #0a9e4e);
  padding: 48rpx 40rpx;
  text-align: center;
}

.points-label {
  font-size: 28rpx;
  color: rgba(255,255,255,0.8);
  margin-bottom: 16rpx;
}

.points-value-row {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  gap: 8rpx;
  margin-bottom: 24rpx;
}

.points-num {
  font-size: 96rpx;
  font-weight: bold;
  color: #fff;
  line-height: 1;
}

.points-unit {
  font-size: 36rpx;
  color: rgba(255,255,255,0.8);
  margin-bottom: 16rpx;
}

.points-tips {
  background: rgba(0,0,0,0.15);
  border-radius: 20rpx;
  padding: 12rpx 24rpx;
  display: inline-block;
}

.points-tip-text {
  font-size: 20rpx;
  color: rgba(255,255,255,0.85);
}

/* 通用区块 */
.section {
  background: #fff;
  margin: 20rpx 24rpx;
  border-radius: 20rpx;
  padding: 32rpx;
  box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.04);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 28rpx;
}

.sec-title {
  font-size: 30rpx;
  font-weight: 600;
  color: #333;
}

.sec-sub {
  font-size: 24rpx;
  color: #999;
}

/* 优惠券网格 */
.coupon-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20rpx;
}

.coupon-card {
  border-radius: 16rpx;
  overflow: hidden;
  box-shadow: 0 4rpx 16rpx rgba(0,0,0,0.1);
}

.coupon-top {
  padding: 24rpx 20rpx;
  text-align: center;
}

.coupon-discount {
  font-size: 34rpx;
  font-weight: bold;
  color: #fff;
  display: block;
  margin-bottom: 6rpx;
}

.coupon-merchant {
  font-size: 22rpx;
  color: rgba(255,255,255,0.85);
  display: block;
}

.coupon-bottom {
  padding: 16rpx 16rpx;
  background: #fff;
}

.coupon-desc {
  font-size: 20rpx;
  color: #666;
  line-height: 1.4;
  display: block;
  margin-bottom: 16rpx;
  min-height: 56rpx;
}

.coupon-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.coupon-cost {
  font-size: 22rpx;
  color: #f59e0b;
  font-weight: 600;
}

.coupon-btn {
  background: #07c160;
  color: #fff;
  font-size: 20rpx;
  padding: 8rpx 18rpx;
  border-radius: 20rpx;
}

.coupon-btn.btn-disabled {
  background: #e5e7eb;
  color: #9ca3af;
}

/* 积分明细 */
.record-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20rpx 0;
  border-bottom: 1rpx solid #f5f5f5;
}

.record-item:last-child { border-bottom: none; }

.record-left {
  display: flex;
  align-items: center;
  gap: 16rpx;
}

.record-icon { font-size: 40rpx; }

.record-title {
  font-size: 28rpx;
  color: #333;
  display: block;
  margin-bottom: 4rpx;
}

.record-time {
  font-size: 20rpx;
  color: #bbb;
  display: block;
}

.record-points {
  font-size: 32rpx;
  font-weight: 600;
}

.points-add { color: #07c160; }
.points-sub { color: #ef4444; }
</style>
