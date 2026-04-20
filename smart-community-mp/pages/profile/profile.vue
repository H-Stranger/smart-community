<template>
  <view class="profile-container">
    <view class="section-title">完善个人信息</view>

    <!-- 匿名模式开关 -->
    <view class="form-item switch-item">
      <text class="form-label">匿名模式</text>
      <switch :checked="isAnonymous" color="#07c160" @change="onAnonymousChange" />
    </view>

    <!-- 展示名称预览 -->
    <view class="nickname-preview" v-if="form.name || isAnonymous">
      <text class="preview-label">展示昵称：</text>
      <text class="preview-value">{{ displayName }}</text>
    </view>

    <!-- 姓名 -->
    <view class="form-item">
      <text class="form-label"><text class="required">*</text>姓名</text>
      <input
        class="form-input"
        v-model="form.name"
        placeholder="请输入真实姓名"
        maxlength="20"
      />
    </view>

    <!-- 手机号 -->
    <view class="form-item">
      <text class="form-label"><text class="required">*</text>手机号</text>
      <input
        class="form-input"
        v-model="form.phone"
        placeholder="请输入手机号"
        type="number"
        maxlength="11"
      />
    </view>

    <!-- 小区/楼宇/房号 三级联动 -->
    <view class="form-item" @click="openPicker">
      <text class="form-label"><text class="required">*</text>所在房号</text>
      <view class="form-picker">
        <text :class="addressText ? 'picker-value' : 'picker-placeholder'">
          {{ addressText || '请选择小区 / 楼宇 / 房号' }}
        </text>
        <text class="picker-arrow">›</text>
      </view>
    </view>

    <!-- 三级联动 Picker 弹层 -->
    <view class="picker-modal" v-if="pickerVisible" @click.stop>
      <view class="picker-mask" @click="closePicker" />
      <view class="picker-panel">
        <view class="picker-header">
          <text class="picker-cancel" @click="closePicker">取消</text>
          <text class="picker-title">选择房号</text>
          <text class="picker-confirm" @click="confirmPicker">确定</text>
        </view>
        <view class="picker-columns">
          <!-- 小区列 -->
          <scroll-view class="picker-col" scroll-y>
            <view
              v-for="(item, idx) in communityList"
              :key="item.id"
              :class="['picker-col-item', tempSelected.communityIdx === idx ? 'active' : '']"
              @click="onSelectCommunity(idx)"
            >{{ item.name }}</view>
          </scroll-view>
          <!-- 楼宇列 -->
          <scroll-view class="picker-col" scroll-y>
            <view
              v-for="(item, idx) in currentBuildingList"
              :key="item.id"
              :class="['picker-col-item', tempSelected.buildingIdx === idx ? 'active' : '']"
              @click="onSelectBuilding(idx)"
            >{{ item.name }}</view>
          </scroll-view>
          <!-- 房号列 -->
          <scroll-view class="picker-col" scroll-y>
            <view
              v-for="(item, idx) in currentRoomList"
              :key="item.id"
              :class="['picker-col-item', tempSelected.roomIdx === idx ? 'active' : '']"
              @click="onSelectRoom(idx)"
            >{{ item.name }}</view>
          </scroll-view>
        </view>
      </view>
    </view>

    <!-- 提交按钮 -->
    <button
      class="submit-btn"
      type="primary"
      :loading="submitting"
      :disabled="submitting"
      @click="handleSubmit"
    >
      提交
    </button>
  </view>
</template>

<script setup>
import { ref, computed, reactive } from 'vue'

// ---- 匿名模式 ----
const isAnonymous = ref(false)

const onAnonymousChange = (e) => {
  isAnonymous.value = e.detail.value
}

// ---- 表单数据 ----
const form = reactive({
  name: '',
  phone: ''
})

// 展示名称：匿名时显示虚拟昵称，否则显示真实姓名
const displayName = computed(() => {
  if (isAnonymous.value) {
    return '匿名用户_' + (form.phone ? form.phone.slice(-4) : '****')
  }
  return form.name || ''
})

// ---- 三级联动数据 ----
// 实际项目中此数据可从接口获取
const communityList = ref([
  {
    id: 1,
    name: '阳光花园',
    buildings: [
      { id: 11, name: '1号楼', rooms: [{ id: 111, name: '101' }, { id: 112, name: '102' }, { id: 113, name: '201' }, { id: 114, name: '202' }] },
      { id: 12, name: '2号楼', rooms: [{ id: 121, name: '101' }, { id: 122, name: '102' }, { id: 123, name: '201' }, { id: 124, name: '202' }] },
      { id: 13, name: '3号楼', rooms: [{ id: 131, name: '101' }, { id: 132, name: '102' }, { id: 133, name: '201' }, { id: 134, name: '202' }] }
    ]
  },
  {
    id: 2,
    name: '翠湖名苑',
    buildings: [
      { id: 21, name: 'A座', rooms: [{ id: 211, name: '101' }, { id: 212, name: '102' }, { id: 213, name: '201' }, { id: 214, name: '202' }] },
      { id: 22, name: 'B座', rooms: [{ id: 221, name: '101' }, { id: 222, name: '102' }, { id: 223, name: '201' }, { id: 224, name: '202' }] }
    ]
  },
  {
    id: 3,
    name: '碧桂园',
    buildings: [
      { id: 31, name: '东区1栋', rooms: [{ id: 311, name: '101' }, { id: 312, name: '102' }, { id: 313, name: '201' }] },
      { id: 32, name: '东区2栋', rooms: [{ id: 321, name: '101' }, { id: 322, name: '102' }, { id: 323, name: '201' }] },
      { id: 33, name: '西区1栋', rooms: [{ id: 331, name: '101' }, { id: 332, name: '102' }, { id: 333, name: '201' }] }
    ]
  }
])

// 临时选中（用于 Picker 未确认前）
const tempSelected = reactive({
  communityIdx: 0,
  buildingIdx: 0,
  roomIdx: 0
})

// 已确认的选中
const selected = reactive({
  communityIdx: -1,
  buildingIdx: -1,
  roomIdx: -1
})

const currentBuildingList = computed(() => {
  const community = communityList.value[tempSelected.communityIdx]
  return community ? community.buildings : []
})

const currentRoomList = computed(() => {
  const building = currentBuildingList.value[tempSelected.buildingIdx]
  return building ? building.rooms : []
})

const addressText = computed(() => {
  if (selected.communityIdx < 0) return ''
  const c = communityList.value[selected.communityIdx]
  if (!c) return ''
  const b = c.buildings[selected.buildingIdx]
  if (!b) return ''
  const r = b.rooms[selected.roomIdx]
  if (!r) return ''
  return `${c.name} ${b.name} ${r.name}`
})

// ---- Picker 控制 ----
const pickerVisible = ref(false)

const openPicker = () => {
  // 打开时同步临时选中到已选值（若已有选择）
  if (selected.communityIdx >= 0) {
    tempSelected.communityIdx = selected.communityIdx
    tempSelected.buildingIdx = selected.buildingIdx
    tempSelected.roomIdx = selected.roomIdx
  } else {
    tempSelected.communityIdx = 0
    tempSelected.buildingIdx = 0
    tempSelected.roomIdx = 0
  }
  pickerVisible.value = true
}

const closePicker = () => {
  pickerVisible.value = false
}

const confirmPicker = () => {
  selected.communityIdx = tempSelected.communityIdx
  selected.buildingIdx = tempSelected.buildingIdx
  selected.roomIdx = tempSelected.roomIdx
  pickerVisible.value = false
}

const onSelectCommunity = (idx) => {
  tempSelected.communityIdx = idx
  tempSelected.buildingIdx = 0
  tempSelected.roomIdx = 0
}

const onSelectBuilding = (idx) => {
  tempSelected.buildingIdx = idx
  tempSelected.roomIdx = 0
}

const onSelectRoom = (idx) => {
  tempSelected.roomIdx = idx
}

// ---- 表单校验 & 提交 ----
const submitting = ref(false)

// 中国大陆手机号：1 开头，第二位 3-9，共 11 位
const PHONE_REGEX = /^1[3-9]\d{9}$/
// 注册成功响应码
const SUCCESS_CODE = 0
// 成功提示后跳转延迟（毫秒），确保用户能看到成功提示
const REDIRECT_DELAY_MS = 1500

const validate = () => {
  if (!form.name.trim()) {
    uni.showToast({ title: '请输入姓名', icon: 'none' })
    return false
  }
  if (!form.phone.trim()) {
    uni.showToast({ title: '请输入手机号', icon: 'none' })
    return false
  }
  if (!PHONE_REGEX.test(form.phone.trim())) {
    uni.showToast({ title: '手机号格式不正确', icon: 'none' })
    return false
  }
  if (selected.communityIdx < 0) {
    uni.showToast({ title: '请选择所在房号', icon: 'none' })
    return false
  }
  return true
}

const handleSubmit = async () => {
  if (!validate()) return

  const community = communityList.value[selected.communityIdx]
  const building = community.buildings[selected.buildingIdx]
  const room = building.rooms[selected.roomIdx]

  const payload = {
    name: form.name.trim(),
    phone: form.phone.trim(),
    communityId: community.id,
    communityName: community.name,
    buildingId: building.id,
    buildingName: building.name,
    roomId: room.id,
    roomName: room.name,
    isAnonymous: isAnonymous.value,
    token: uni.getStorageSync('token') || ''
  }

  submitting.value = true
  try {
    const res = await new Promise((resolve, reject) => {
      uni.request({
        url: '/api/user/register',
        method: 'POST',
        data: payload,
        success: resolve,
        fail: reject
      })
    })

    if (res.data && res.data.code === SUCCESS_CODE) {
      uni.showToast({ title: '注册成功', icon: 'success' })
      setTimeout(() => {
        uni.switchTab({ url: '/pages/index/index' })
      }, REDIRECT_DELAY_MS)
    } else {
      uni.showToast({ title: res.data?.msg || '提交失败，请重试', icon: 'none' })
    }
  } catch (err) {
    console.error('注册接口调用失败：', err)
    uni.showToast({ title: '网络异常，请稍后重试', icon: 'none' })
  } finally {
    submitting.value = false
  }
}
</script>

<style scoped>
.profile-container {
  padding: 40rpx 32rpx 80rpx;
  background-color: #f8f8f8;
  min-height: 100vh;
  box-sizing: border-box;
}

.section-title {
  font-size: 40rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 40rpx;
}

.form-item {
  background: #fff;
  border-radius: 16rpx;
  padding: 28rpx 28rpx;
  margin-bottom: 24rpx;
  display: flex;
  align-items: center;
}

.switch-item {
  justify-content: space-between;
}

.form-label {
  font-size: 30rpx;
  color: #333;
  width: 160rpx;
  flex-shrink: 0;
}

.required {
  color: #e74c3c;
  margin-right: 4rpx;
}

.form-input {
  flex: 1;
  font-size: 30rpx;
  color: #333;
  text-align: right;
}

.form-picker {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: flex-end;
}

.picker-value {
  font-size: 30rpx;
  color: #333;
}

.picker-placeholder {
  font-size: 30rpx;
  color: #bbb;
}

.picker-arrow {
  font-size: 36rpx;
  color: #bbb;
  margin-left: 12rpx;
}

.nickname-preview {
  background: #e8f9ef;
  border-radius: 12rpx;
  padding: 20rpx 28rpx;
  margin-bottom: 24rpx;
  display: flex;
  align-items: center;
}

.preview-label {
  font-size: 26rpx;
  color: #07c160;
}

.preview-value {
  font-size: 26rpx;
  color: #07c160;
  font-weight: 500;
}

/* Picker 弹层 */
.picker-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 999;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.picker-mask {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
}

.picker-panel {
  position: relative;
  background: #fff;
  border-radius: 24rpx 24rpx 0 0;
  z-index: 1000;
}

.picker-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 28rpx 32rpx;
  border-bottom: 1rpx solid #f0f0f0;
}

.picker-cancel {
  font-size: 30rpx;
  color: #999;
}

.picker-title {
  font-size: 32rpx;
  font-weight: 500;
  color: #333;
}

.picker-confirm {
  font-size: 30rpx;
  color: #07c160;
}

.picker-columns {
  display: flex;
  height: 480rpx;
}

.picker-col {
  flex: 1;
  height: 100%;
  border-right: 1rpx solid #f0f0f0;
}

.picker-col:last-child {
  border-right: none;
}

.picker-col-item {
  padding: 24rpx 16rpx;
  font-size: 28rpx;
  color: #333;
  text-align: center;
  line-height: 1.4;
}

.picker-col-item.active {
  color: #07c160;
  font-weight: 600;
  background: #f0faf4;
}

.submit-btn {
  width: 100%;
  height: 96rpx;
  border-radius: 48rpx;
  background-color: #07c160;
  color: #fff;
  font-size: 34rpx;
  font-weight: 500;
  border: none;
  margin-top: 60rpx;
}
</style>
