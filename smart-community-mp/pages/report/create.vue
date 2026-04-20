<template>
  <view class="create-container">
    <!-- 图片上传区 -->
    <view class="section">
      <view class="section-title-row">
        <text class="sec-title">上传现场照片</text>
        <text class="sec-sub">最多9张，支持拍照或相册</text>
      </view>
      <view class="image-grid">
        <view
          v-for="(img, idx) in form.images"
          :key="idx"
          class="img-item"
        >
          <image :src="img" mode="aspectFill" class="img-preview" />
          <view class="img-del" @click="removeImage(idx)">×</view>
        </view>
        <view
          v-if="form.images.length < 9"
          class="img-add"
          @click="addImages"
        >
          <text class="img-add-icon">+</text>
          <text class="img-add-text">添加图片</text>
        </view>
      </view>
    </view>

    <!-- 问题分类 -->
    <view class="section">
      <text class="sec-title"><text class="required">*</text>问题类型</text>
      <view class="category-grid">
        <view
          v-for="cat in categories"
          :key="cat.key"
          :class="['cat-item', form.category === cat.key ? 'cat-active' : '']"
          @click="form.category = cat.key"
        >
          <text class="cat-icon">{{ cat.icon }}</text>
          <text class="cat-label">{{ cat.label }}</text>
        </view>
      </view>
    </view>

    <!-- 标题描述 -->
    <view class="section">
      <text class="sec-title"><text class="required">*</text>问题描述</text>
      <input
        class="title-input"
        v-model="form.title"
        placeholder="请简要描述问题（如：3号楼路灯损坏）"
        maxlength="50"
      />
      <textarea
        class="desc-input"
        v-model="form.desc"
        placeholder="详细描述问题情况，便于工作人员快速处理..."
        maxlength="500"
      />
      <text class="text-count">{{ form.desc.length }}/500</text>
    </view>

    <!-- 位置信息 -->
    <view class="section">
      <text class="sec-title"><text class="required">*</text>问题位置</text>
      <view class="location-row" @click="getLocation">
        <view class="location-left">
          <text class="loc-icon">📍</text>
          <view>
            <text class="loc-address">{{ form.address || '点击获取当前位置' }}</text>
            <text v-if="form.lat" class="loc-coord">{{ form.lat.toFixed(4) }}, {{ form.lng.toFixed(4) }}</text>
          </view>
        </view>
        <text class="loc-refresh">{{ form.lat ? '重新定位' : '获取位置' }}</text>
      </view>
      <input
        class="address-input"
        v-model="form.addressDetail"
        placeholder="可补充具体位置，如：B区地下停车场入口"
        maxlength="100"
      />
    </view>

    <!-- 联系方式 -->
    <view class="section">
      <text class="sec-title">联系方式（选填）</text>
      <input
        class="title-input"
        v-model="form.contact"
        placeholder="留下手机号，方便工作人员回访"
        type="number"
        maxlength="11"
      />
    </view>

    <!-- 提交按钮 -->
    <view class="submit-area">
      <button
        class="submit-btn"
        :loading="submitting"
        :disabled="submitting"
        @click="handleSubmit"
      >
        提交反馈
      </button>
    </view>
  </view>
</template>

<script setup>
import { ref, reactive } from 'vue'

const submitting = ref(false)

const form = reactive({
  images: [],
  category: '',
  title: '',
  desc: '',
  address: '',
  addressDetail: '',
  lat: null,
  lng: null,
  contact: ''
})

const categories = [
  { key: 'light', icon: '💡', label: '路灯损坏' },
  { key: 'garbage', icon: '🗑️', label: '垃圾堆积' },
  { key: 'parking', icon: '🚗', label: '违规停车' },
  { key: 'water', icon: '💧', label: '管道漏水' },
  { key: 'green', icon: '🌿', label: '绿化问题' },
  { key: 'facility', icon: '🔧', label: '设施损坏' },
  { key: 'noise', icon: '🔊', label: '噪音扰民' },
  { key: 'other', icon: '📌', label: '其他问题' }
]

const addImages = () => {
  const remaining = 9 - form.images.length
  uni.chooseImage({
    count: remaining,
    sizeType: ['compressed'],
    sourceType: ['album', 'camera'],
    success: (res) => {
      form.images = [...form.images, ...res.tempFilePaths]
    }
  })
}

const removeImage = (idx) => {
  form.images = form.images.filter((_, i) => i !== idx)
}

const getLocation = () => {
  uni.showLoading({ title: '定位中...' })
  uni.getLocation({
    type: 'gcj02',
    success: (res) => {
      form.lat = res.latitude
      form.lng = res.longitude
      // 逆地理编码（实际项目中调用地图API）
      form.address = `当前位置（${res.latitude.toFixed(4)}, ${res.longitude.toFixed(4)}）`
      uni.hideLoading()
    },
    fail: () => {
      uni.hideLoading()
      uni.showToast({ title: '获取位置失败，请手动填写', icon: 'none' })
    }
  })
}

const validate = () => {
  if (!form.category) {
    uni.showToast({ title: '请选择问题类型', icon: 'none' })
    return false
  }
  if (!form.title.trim()) {
    uni.showToast({ title: '请填写问题描述', icon: 'none' })
    return false
  }
  if (!form.address && !form.addressDetail.trim()) {
    uni.showToast({ title: '请填写或获取问题位置', icon: 'none' })
    return false
  }
  return true
}

const handleSubmit = async () => {
  if (!validate()) return
  submitting.value = true
  try {
    const payload = {
      images: form.images,
      category: form.category,
      title: form.title.trim(),
      desc: form.desc.trim(),
      address: form.address || form.addressDetail,
      addressDetail: form.addressDetail.trim(),
      lat: form.lat,
      lng: form.lng,
      contact: form.contact.trim(),
      token: uni.getStorageSync('token') || ''
    }
    await new Promise((resolve, reject) => {
      uni.request({
        url: '/api/report/create',
        method: 'POST',
        data: payload,
        success: resolve,
        fail: reject
      })
    })
    uni.showToast({ title: '反馈已提交，感谢您的建议！', icon: 'success' })
    setTimeout(() => uni.navigateBack(), 1500)
  } catch (err) {
    console.error('反馈提交失败：', err)
    uni.showToast({ title: '提交失败，请稍后重试', icon: 'none' })
  } finally {
    submitting.value = false
  }
}
</script>

<style scoped>
.create-container {
  background: #f4f6f9;
  min-height: 100vh;
  padding-bottom: 160rpx;
}

.section {
  background: #fff;
  margin: 20rpx 24rpx;
  border-radius: 20rpx;
  padding: 32rpx;
  box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.04);
}

.section-title-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24rpx;
}

.sec-title {
  font-size: 30rpx;
  font-weight: 600;
  color: #333;
  display: block;
  margin-bottom: 24rpx;
}

.sec-sub {
  font-size: 22rpx;
  color: #999;
}

.required {
  color: #ef4444;
  margin-right: 4rpx;
}

/* 图片上传网格 */
.image-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 16rpx;
}

.img-item {
  position: relative;
  width: 192rpx;
  height: 192rpx;
}

.img-preview {
  width: 192rpx;
  height: 192rpx;
  border-radius: 12rpx;
  object-fit: cover;
}

.img-del {
  position: absolute;
  top: -10rpx;
  right: -10rpx;
  width: 44rpx;
  height: 44rpx;
  border-radius: 50%;
  background: rgba(0,0,0,0.6);
  color: #fff;
  font-size: 32rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 44rpx;
  text-align: center;
}

.img-add {
  width: 192rpx;
  height: 192rpx;
  border: 2rpx dashed #ccc;
  border-radius: 12rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8rpx;
  background: #fafafa;
}

.img-add-icon { font-size: 64rpx; color: #ccc; line-height: 1; }
.img-add-text { font-size: 22rpx; color: #bbb; }

/* 分类网格 */
.category-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16rpx;
  margin-top: 8rpx;
}

.cat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;
  padding: 20rpx 8rpx;
  border-radius: 16rpx;
  border: 2rpx solid #e5e7eb;
  background: #fafafa;
}

.cat-item.cat-active {
  border-color: #07c160;
  background: #f0faf4;
}

.cat-icon { font-size: 44rpx; }
.cat-label { font-size: 22rpx; color: #555; text-align: center; }
.cat-item.cat-active .cat-label { color: #07c160; font-weight: 600; }

/* 输入框 */
.title-input {
  width: 100%;
  height: 80rpx;
  border: 2rpx solid #e5e7eb;
  border-radius: 12rpx;
  padding: 0 20rpx;
  font-size: 28rpx;
  color: #333;
  background: #fafafa;
  box-sizing: border-box;
  margin-bottom: 20rpx;
}

.desc-input {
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
  display: block;
  text-align: right;
  font-size: 20rpx;
  color: #bbb;
  margin-top: 8rpx;
}

/* 位置 */
.location-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border: 2rpx solid #e5e7eb;
  border-radius: 12rpx;
  padding: 20rpx;
  background: #fafafa;
  margin-bottom: 20rpx;
}

.location-left {
  display: flex;
  align-items: center;
  gap: 12rpx;
  flex: 1;
}

.loc-icon { font-size: 36rpx; }

.loc-address {
  font-size: 26rpx;
  color: #333;
  display: block;
  line-height: 1.4;
}

.loc-coord {
  font-size: 20rpx;
  color: #999;
  margin-top: 4rpx;
  display: block;
}

.loc-refresh {
  font-size: 26rpx;
  color: #07c160;
  flex-shrink: 0;
  margin-left: 12rpx;
}

.address-input {
  width: 100%;
  height: 80rpx;
  border: 2rpx solid #e5e7eb;
  border-radius: 12rpx;
  padding: 0 20rpx;
  font-size: 28rpx;
  color: #333;
  background: #fafafa;
  box-sizing: border-box;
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
