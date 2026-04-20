<template>
  <view class="login-container">
    <view class="login-logo">
      <image src="/static/logo.png" class="logo-img" mode="aspectFit" />
    </view>
    <view class="login-title">
      <text class="title-text">智慧社区</text>
      <text class="subtitle-text">让生活更便捷</text>
    </view>
    <view class="login-btn-area">
      <button
        class="wechat-login-btn"
        type="primary"
        :loading="loading"
        :disabled="loading"
        @click="handleWechatLogin"
      >
        微信一键登录
      </button>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue'

const loading = ref(false)

const handleWechatLogin = async () => {
  loading.value = true
  try {
    const loginRes = await new Promise((resolve, reject) => {
      uni.login({
        provider: 'weixin',
        success: resolve,
        fail: reject
      })
    })

    const code = loginRes.code
    if (!code) {
      uni.showToast({ title: '获取登录凭证失败', icon: 'none' })
      return
    }

    // 将 code 传给后端换取用户信息（openid / session_key）
    const res = await new Promise((resolve, reject) => {
      uni.request({
        url: '/api/user/login',
        method: 'POST',
        data: { code },
        success: resolve,
        fail: reject
      })
    })

    if (res.data && (res.data.token || res.data.isNewUser)) {
      // 登录/预注册成功：有 token 时缓存，统一跳转信息完善页
      if (res.data.token) {
        uni.setStorageSync('token', res.data.token)
      }
      uni.redirectTo({ url: '/pages/profile/profile' })
    } else {
      uni.showToast({ title: res.data?.msg || '登录失败，请重试', icon: 'none' })
    }
  } catch (err) {
    console.error('微信登录失败：', err)
    uni.showToast({ title: '登录失败，请重试', icon: 'none' })
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.login-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
  background-color: #f8f8f8;
  padding: 0 60rpx;
  box-sizing: border-box;
}

.login-logo {
  margin-bottom: 40rpx;
}

.logo-img {
  width: 160rpx;
  height: 160rpx;
}

.login-title {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 100rpx;
}

.title-text {
  font-size: 52rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 16rpx;
}

.subtitle-text {
  font-size: 28rpx;
  color: #999;
}

.login-btn-area {
  width: 100%;
}

.wechat-login-btn {
  width: 100%;
  height: 96rpx;
  border-radius: 48rpx;
  background-color: #07c160;
  color: #fff;
  font-size: 34rpx;
  font-weight: 500;
  border: none;
}
</style>
