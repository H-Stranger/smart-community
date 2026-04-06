<template>
	<view class="profile-container">
		<!-- 用户信息头部 -->
		<view class="profile-header">
			<view class="avatar-wrapper">
				<image class="avatar" :src="userInfo.avatar || '/static/default-avatar.png'" mode="aspectFill" @tap="changeAvatar" />
			</view>
			<view class="user-info">
				<text class="username">{{ userInfo.name || '未设置姓名' }}</text>
				<text class="user-id">居民编号：{{ userInfo.residentId || '未绑定' }}</text>
			</view>
		</view>

		<!-- 社区信息 -->
		<view class="section">
			<view class="section-title">社区信息</view>
			<view class="info-list">
				<view class="info-item">
					<text class="info-label">所在社区</text>
					<text class="info-value">{{ userInfo.community || '未绑定' }}</text>
				</view>
				<view class="info-item">
					<text class="info-label">楼栋单元</text>
					<text class="info-value">{{ userInfo.building || '未填写' }}</text>
				</view>
				<view class="info-item">
					<text class="info-label">联系电话</text>
					<text class="info-value">{{ userInfo.phone || '未填写' }}</text>
				</view>
			</view>
		</view>

		<!-- 功能菜单 -->
		<view class="section">
			<view class="section-title">我的服务</view>
			<view class="menu-list">
				<view class="menu-item" @tap="goToSurveyHistory">
					<view class="menu-icon survey-icon"></view>
					<text class="menu-text">我的调查</text>
					<text class="menu-arrow">›</text>
				</view>
				<view class="menu-item" @tap="goToFeedbackHistory">
					<view class="menu-icon feedback-icon"></view>
					<text class="menu-text">我的反馈</text>
					<text class="menu-arrow">›</text>
				</view>
				<view class="menu-item" @tap="goToSettings">
					<view class="menu-icon settings-icon"></view>
					<text class="menu-text">账号设置</text>
					<text class="menu-arrow">›</text>
				</view>
			</view>
		</view>

		<!-- 退出登录 -->
		<view class="logout-btn" @tap="handleLogout">
			<text class="logout-text">退出登录</text>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				userInfo: {
					name: '',
					residentId: '',
					avatar: '',
					community: '',
					building: '',
					phone: ''
				}
			}
		},
		onLoad() {
			this.loadUserInfo()
		},
		methods: {
			loadUserInfo() {
				const stored = uni.getStorageSync('userInfo')
				if (stored && typeof stored === 'object') {
					const allowedKeys = ['name', 'residentId', 'avatar', 'community', 'building', 'phone']
					allowedKeys.forEach(key => {
						if (typeof stored[key] === 'string') {
							this.userInfo[key] = stored[key]
						}
					})
				}
			},
			changeAvatar() {
				uni.chooseImage({
					count: 1,
					sizeType: ['compressed'],
					sourceType: ['album', 'camera'],
					success: (res) => {
						this.userInfo.avatar = res.tempFilePaths[0]
						this.saveUserInfo()
					}
				})
			},
			saveUserInfo() {
				uni.setStorageSync('userInfo', this.userInfo)
			},
			goToSurveyHistory() {
				uni.showToast({ title: '功能开发中', icon: 'none' })
			},
			goToFeedbackHistory() {
				uni.showToast({ title: '功能开发中', icon: 'none' })
			},
			goToSettings() {
				uni.showToast({ title: '功能开发中', icon: 'none' })
			},
			handleLogout() {
				uni.showModal({
					title: '提示',
					content: '确定要退出登录吗？',
					success: (res) => {
						if (res.confirm) {
							uni.clearStorageSync()
							uni.reLaunch({ url: '/pages/index/index' })
						}
					}
				})
			}
		}
	}
</script>

<style>
	.profile-container {
		background-color: #f5f5f5;
		min-height: 100vh;
	}

	.profile-header {
		background-color: #4a90e2;
		padding: 40rpx 30rpx 50rpx;
		display: flex;
		flex-direction: row;
		align-items: center;
	}

	.avatar-wrapper {
		margin-right: 30rpx;
	}

	.avatar {
		width: 120rpx;
		height: 120rpx;
		border-radius: 60rpx;
		border: 4rpx solid #fff;
	}

	.user-info {
		display: flex;
		flex-direction: column;
	}

	.username {
		font-size: 36rpx;
		font-weight: bold;
		color: #fff;
		margin-bottom: 10rpx;
	}

	.user-id {
		font-size: 24rpx;
		color: rgba(255, 255, 255, 0.8);
	}

	.section {
		margin-top: 20rpx;
		background-color: #fff;
	}

	.section-title {
		font-size: 26rpx;
		color: #999;
		padding: 20rpx 30rpx 10rpx;
	}

	.info-list {
		padding: 0 30rpx;
	}

	.info-item {
		display: flex;
		flex-direction: row;
		justify-content: space-between;
		align-items: center;
		padding: 24rpx 0;
		border-bottom: 1rpx solid #f0f0f0;
	}

	.info-item:last-child {
		border-bottom: none;
	}

	.info-label {
		font-size: 30rpx;
		color: #333;
	}

	.info-value {
		font-size: 28rpx;
		color: #666;
	}

	.menu-list {
		padding: 0 30rpx;
	}

	.menu-item {
		display: flex;
		flex-direction: row;
		align-items: center;
		padding: 28rpx 0;
		border-bottom: 1rpx solid #f0f0f0;
	}

	.menu-item:last-child {
		border-bottom: none;
	}

	.menu-icon {
		width: 40rpx;
		height: 40rpx;
		border-radius: 8rpx;
		margin-right: 20rpx;
	}

	.survey-icon {
		background-color: #4a90e2;
	}

	.feedback-icon {
		background-color: #5cb85c;
	}

	.settings-icon {
		background-color: #f0ad4e;
	}

	.menu-text {
		font-size: 30rpx;
		color: #333;
		flex: 1;
	}

	.menu-arrow {
		font-size: 36rpx;
		color: #ccc;
	}

	.logout-btn {
		margin: 60rpx 30rpx;
		background-color: #fff;
		border-radius: 10rpx;
		padding: 28rpx 0;
		text-align: center;
	}

	.logout-text {
		font-size: 32rpx;
		color: #e74c3c;
	}
</style>
