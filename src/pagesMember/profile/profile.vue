<script setup lang="ts">
import { getMemberProfileAPI, putMemberProfileAPI } from '@/services/profile'
import { useMemberStore } from '@/stores'
import type { ProfileDetail } from '@/types/member'
import { onLoad } from '@dcloudio/uni-app'
import { ref } from 'vue'
import type { Gender } from '@/types/member'
// 获取屏幕边界到安全区域距离
const { safeAreaInsets } = uni.getSystemInfoSync()
// 获取本地存储数据
const memberStore = useMemberStore()
// 将从接口中读取的信息放到表单里
const memberProfile = ref({} as ProfileDetail)
const getMemberProfile = async () => {
  const res = await getMemberProfileAPI()
  memberProfile.value = res.result
}
// 修改头像
const uploadFile = (tempFilePath: string) => {
  uni.uploadFile({
    url: '/member/profile/avatar',
    name: 'file',
    filePath: tempFilePath,
    success: (a) => {
      if (a.statusCode === 200) {
        const avator = JSON.parse(a.data).result.avator
        memberProfile.value!.avatar = avator
        memberStore.profile!.avatar = avator
        uni.showToast({
          title: '更新成功',
          icon: 'success',
          mask: true,
        })
      } else {
        uni.showToast({
          title: '服务器更新中，功能暂停使用~',
          icon: 'none',
          duration: 3000,
        })
      }
    },
  })
}

const onAvatorChange = () => {
  // #ifdef MP-WEIXIN
  uni.chooseMedia({
    count: 1,
    mediaType: ['image'],
    success: (res) => {
      console.log(res)

      const { tempFilePath } = res.tempFiles[0]
      uploadFile(tempFilePath)
    },
  })
  // #endif
  // #ifdef H5 || APP-PLUS
  uni.chooseImage({
    count: 1,
    success: (res) => {
      console.log(res)
      const tempFilePath = res.tempFilePaths[0]
      uploadFile(tempFilePath)
    },
  })
  // #endif
}
// 修改单选框
const OnGenderChange: UniHelper.RadioGroupOnChange = (ev) => {
  console.log(ev.detail.value)
  memberProfile.value.gender = ev.detail.value as Gender
}
// 修改生日
const OnBirthdayChange: UniHelper.DatePickerOnChange = (ev) => {
  memberProfile.value.birthday = ev.detail.value
}
// 修改地址
let fullLocationCode: [string, string, string] = ['', ' ', '']
const OnFullLocationChange: UniHelper.RegionPickerOnChange = (ev) => {
  console.log(ev.detail)
  memberProfile.value.fullLocation = ev.detail.value.join(' ')
  fullLocationCode = ev.detail.code!
}
// 提交按钮
const OnSubmit = async () => {
  const { nickname, gender, birthday, profession } = memberProfile.value
  const res = await putMemberProfileAPI({
    nickname,
    gender,
    birthday,
    provinceCode: fullLocationCode[0],
    cityCode: fullLocationCode[1],
    countyCode: fullLocationCode[2],
    profession,
  })
  memberStore.profile!.nickname = res.result.nickname
  uni.showToast({
    icon: 'none',
    title: '修改成功',
    duration: 2000,
  })
  setTimeout(() => {
    uni.navigateBack()
  }, 500)
}

onLoad(() => {
  getMemberProfile()
})
</script>

<template>
  <view class="viewport">
    <!-- 导航栏 -->
    <view class="navbar" :style="{ paddingTop: safeAreaInsets?.top + 'px' }">
      <navigator open-type="navigateBack" class="back icon-left" hover-class="none"></navigator>
      <view class="title">个人信息</view>
    </view>
    <!-- 头像 -->
    <view class="avatar" @tap="onAvatorChange">
      <view class="avatar-content">
        <image class="image" :src="memberProfile?.avatar" mode="aspectFill" />
        <text class="text">点击修改头像</text>
      </view>
    </view>
    <!-- 表单 -->
    <view class="form">
      <!-- 表单内容 -->
      <view class="form-content">
        <view class="form-item">
          <text class="label">账号</text>
          <text class="account">{{ memberProfile?.account }}</text>
        </view>
        <view class="form-item">
          <text class="label">昵称</text>
          <input
            class="input"
            type="text"
            placeholder="请填写昵称"
            v-model="memberProfile.nickname"
          />
        </view>
        <view class="form-item">
          <text class="label">性别</text>
          <radio-group @change="OnGenderChange">
            <label class="radio">
              <radio value="男" color="#00b8ff" :checked="memberProfile?.gender === '男'" />
              男
            </label>
            <label class="radio">
              <radio value="女" color="#00b8ff" :checked="memberProfile?.gender === '女'" />
              女
            </label>
          </radio-group>
        </view>
        <view class="form-item">
          <text class="label">生日</text>
          <picker
            @change="OnBirthdayChange"
            class="picker"
            mode="date"
            start="1900-01-01"
            :end="new Date()"
            :value="memberProfile?.birthday"
          >
            <view v-if="memberProfile?.birthday">{{ memberProfile?.birthday }}</view>
            <view class="placeholder" v-else>请选择日期</view>
          </picker>
        </view>
        <view class="form-item">
          <text class="label">城市</text>
          <picker
            @change="OnFullLocationChange"
            class="picker"
            mode="region"
            :value="memberProfile.fullLocation?.split(' ')"
          >
            <view v-if="memberProfile?.fullLocation">{{ memberProfile?.fullLocation }}</view>
            <view class="placeholder" v-else>请选择城市</view>
          </picker>
        </view>
        <view class="form-item">
          <text class="label">职业</text>
          <input
            class="input"
            type="text"
            placeholder="请填写职业"
            v-model="memberProfile.profession"
          />
        </view>
      </view>
      <!-- 提交按钮 -->
      <button @tap="OnSubmit" class="form-button">保 存</button>
    </view>
  </view>
</template>

<style lang="scss" scoped>
:global(page) {
  background-color: #080c18;
}

.viewport {
  display: flex;
  flex-direction: column;
  height: 100%;
  background-image: url('@/static/images/navigator_bg.png');
  background-size: auto 420rpx;
  background-repeat: no-repeat;
}

// 导航栏
.navbar {
  position: relative;

  .title {
    height: 40px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 16px;
    font-weight: 500;
    color: #fff;
  }

  .back {
    position: absolute;
    height: 40px;
    width: 40px;
    left: 0;
    font-size: 20px;
    color: #fff;
    display: flex;
    justify-content: center;
    align-items: center;
  }
}

// 头像
.avatar {
  text-align: center;
  width: 100%;
  height: 260rpx;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;

  .image {
    width: 160rpx;
    height: 160rpx;
    border-radius: 50%;
    background-color: #1c2c46;
  }

  .text {
    display: block;
    padding-top: 20rpx;
    line-height: 1;
    font-size: 26rpx;
    color: #fff;
  }
}

// 表单
.form {
  background-color: #080c18;

  &-content {
    margin: 20rpx 20rpx 0;
    padding: 0 20rpx;
    border-radius: 10rpx;
    background-color: rgba(20, 30, 50, 0.75);
  }

  &-item {
    display: flex;
    height: 96rpx;
    line-height: 46rpx;
    padding: 25rpx 10rpx;
    background-color: rgba(20, 30, 50, 0.75);
    font-size: 28rpx;
    border-bottom: 1rpx solid rgba(0, 184, 255, 0.2);

    &:last-child {
      border: none;
    }

    .label {
      width: 180rpx;
      color: #e8f2ff;
    }

    .account {
      color: #96a8c2;
    }

    .input {
      flex: 1;
      display: block;
      height: 46rpx;
    }

    .radio {
      margin-right: 20rpx;
    }

    .picker {
      flex: 1;
    }
    .placeholder {
      color: #96a8c2;
    }
  }

  &-button {
    height: 80rpx;
    text-align: center;
    line-height: 80rpx;
    margin: 30rpx 20rpx;
    color: #fff;
    border-radius: 80rpx;
    font-size: 30rpx;
    background-color: #00b8ff;
  }
}
</style>
