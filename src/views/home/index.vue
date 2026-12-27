<!-- 首页 -->
<script lang="ts" setup>
// import { useWatermark } from '@/hooks/web/useWatermark'
import type { WorkplaceTotal, Project, Notice, Shortcut } from './types'

import { useRouter } from 'vue-router'

import { EChartsOption } from 'echarts'

import { set } from '@/utils'
import { formatDate } from '@/utils/date'
import { openWindow } from '@/utils/window'
import { useUserStore } from '@/store/modules/user'
import { useLocaleStore } from '@/store/modules/locale'

import { pieOptions, barOptions } from './echarts-data'

defineOptions({ name: 'Index' })

const { t } = useI18n()
const router = useRouter()
const userStore = useUserStore()
// const { setWatermark } = useWatermark()
const loading = ref(true)
const avatar = userStore.getUser.avatar
const username = userStore.getUser.nickname
const pieOptionsData = reactive<EChartsOption>(pieOptions) as EChartsOption
let totalSate = reactive<WorkplaceTotal>({
  project: 0,
  access: 0,
  todo: 0
})

/** 获取统计数 */
async function getCount() {
  const data = {
    project: 40,
    access: 2340,
    todo: 10
  }
  totalSate = Object.assign(totalSate, data)
}

let projects = reactive<Project[]>([])

/** 获取项目列表 */
async function getProject() {
  const data = [
    {
      name: '商品中心',
      icon: 'icon-park-outline:mall-bag',
      message: '商品、分类、品牌、规格与评论',
      personal: 'product',
      time: new Date('2026-12-27'),
      color: '#ff4d4f'
    },
    {
      name: '交易中心',
      icon: 'ep:shopping-cart',
      message: '订单、售后、配送与交易配置',
      personal: 'trade',
      time: new Date('2026-12-27'),
      color: '#1890ff'
    },
    {
      name: '营销中心',
      icon: 'ep:present',
      message: '优惠券、满减、限时折扣等活动',
      personal: 'promotion',
      time: new Date('2026-12-27'),
      color: '#e18525'
    },
    {
      name: '会员中心',
      icon: 'ep:user',
      message: '会员、标签、等级与积分',
      personal: 'member',
      time: new Date('2026-12-27'),
      color: '#409EFF'
    },
    {
      name: '支付中心',
      icon: 'ep:wallet',
      message: '支付应用、渠道、订单与退款',
      personal: 'pay',
      time: new Date('2026-12-27'),
      color: '#6DB33F'
    },
    {
      name: '系统管理',
      icon: 'ep:setting',
      message: '用户、角色、菜单、租户与字典',
      personal: 'system',
      time: new Date('2026-12-27'),
      color: '#2979ff'
    }
  ]
  projects = Object.assign(projects, data)
}

let notice = reactive<Notice[]>([])

/** 获取通知公告 */
async function getNotice() {
  const data = [
    {
      title: ['前端基于 ', 'Vue 3', ' + ', 'Element Plus', ' + ', 'Vite'],
      type: '前端',
      date: new Date()
    },
    {
      title: ['后端基于 Spring ', 'Boot', ' + ', 'MyBatis Plus', ' + ', 'PostgreSQL'],
      type: '后端',
      date: new Date()
    },
    {
      title: ['当前版本聚焦', '商品、交易、营销、会员、支付', '五大电商模块'],
      type: '版本',
      date: new Date()
    }
  ]
  notice = Object.assign(notice, data)
}

let shortcut = reactive<Shortcut[]>([])

/** 获取快捷入口 */
async function getShortcut() {
  const data = [
    {
      name: '首页',
      icon: 'ion:home-outline',
      url: '/',
      color: '#1fdaca'
    },
    {
      name: '商城中心',
      icon: 'ep:shop',
      url: '/mall/home',
      color: '#ff6b6b'
    },
    {
      name: '商品管理',
      icon: 'icon-park-outline:mall-bag',
      url: '/mall/product/spu',
      color: '#7c3aed'
    },
    {
      name: '订单管理',
      icon: 'ep:shopping-cart',
      url: '/mall/trade/order',
      color: '#3fb27f'
    },
    {
      name: '会员管理',
      icon: 'ep:user',
      url: '/member/user',
      color: '#4daf1bc9'
    },
    {
      name: '用户管理',
      icon: 'ep:setting',
      url: '/system/user',
      color: '#1a73e8'
    }
  ]
  shortcut = Object.assign(shortcut, data)
}

/** 用户来源 */
async function getUserAccessSource() {
  const data = [
    { value: 335, name: 'analysis.directAccess' },
    { value: 310, name: 'analysis.mailMarketing' },
    { value: 234, name: 'analysis.allianceAdvertising' },
    { value: 135, name: 'analysis.videoAdvertising' },
    { value: 1548, name: 'analysis.searchEngines' }
  ]
  // 标题与系列名也按当前语言设置（echarts-data 中的取值在模块加载时已固定）
  set(pieOptionsData, 'title.text', t('analysis.userAccessSource'))
  set(pieOptionsData, 'series[0].name', t('analysis.userAccessSource'))
  set(
    pieOptionsData,
    'legend.data',
    data.map((v) => t(v.name))
  )
  pieOptionsData!.series![0].data = data.map((v) => ({ name: t(v.name), value: v.value }))
}
const barOptionsData = reactive<EChartsOption>(barOptions) as EChartsOption

/** 周活跃量 */
async function getWeeklyUserActivity() {
  const data = [
    { value: 13253, name: 'analysis.monday' },
    { value: 34235, name: 'analysis.tuesday' },
    { value: 26321, name: 'analysis.wednesday' },
    { value: 12340, name: 'analysis.thursday' },
    { value: 24643, name: 'analysis.friday' },
    { value: 1322, name: 'analysis.saturday' },
    { value: 1324, name: 'analysis.sunday' }
  ]
  set(barOptionsData, 'title.text', t('analysis.weeklyUserActivity'))
  set(
    barOptionsData,
    'xAxis.data',
    data.map((v) => t(v.name))
  )
  set(barOptionsData, 'series', [
    {
      name: t('analysis.activeQuantity'),
      data: data.map((v) => v.value),
      type: 'bar'
    }
  ])
}

/** 加载首页全部数据 */
async function getAllApi() {
  await Promise.all([
    getCount(),
    getProject(),
    getNotice(),
    getShortcut(),
    getUserAccessSource(),
    getWeeklyUserActivity()
  ])
  loading.value = false
}

// 不刷新页面切换语言后，重新生成图表中的翻译文案
const localeStore = useLocaleStore()
watch(
  () => localeStore.getCurrentLocale.lang,
  () => {
    getUserAccessSource()
    getWeeklyUserActivity()
  }
)

/** 打开项目地址 */
function handleProjectClick(message: string) {
  openWindow(`https://${message}`)
}

/** 跳转快捷入口 */
function handleShortcutClick(url: string) {
  router.push(url)
}

getAllApi()
</script>

<template>
  <div>
    <ElCard shadow="never">
      <ElSkeleton :loading="loading" animated>
        <ElRow :gutter="16" justify="space-between">
          <ElCol :xl="12" :lg="12" :md="12" :sm="24" :xs="24">
            <div class="flex items-center">
              <ElAvatar :src="avatar" :size="70" class="mr-16px">
                <img src="@/assets/common/avatar.gif" alt="" />
              </ElAvatar>
              <div>
                <div class="text-20px">
                  {{ t('workplace.welcome') }} {{ username }} {{ t('workplace.happyDay') }}
                </div>
                <div class="mt-10px text-14px text-gray-500">
                  {{ t('workplace.toady') }}，20℃ - 32℃！
                </div>
              </div>
            </div>
          </ElCol>
          <ElCol :xl="12" :lg="12" :md="12" :sm="24" :xs="24">
            <div class="h-70px flex items-center justify-end lt-sm:mt-10px">
              <div class="px-8px text-right">
                <div class="mb-16px text-14px text-gray-400">{{ t('workplace.project') }}</div>
                <CountTo
                  class="text-20px"
                  :start-val="0"
                  :end-val="totalSate.project"
                  :duration="2600"
                />
              </div>
              <ElDivider direction="vertical" />
              <div class="px-8px text-right">
                <div class="mb-16px text-14px text-gray-400">{{ t('workplace.toDo') }}</div>
                <CountTo
                  class="text-20px"
                  :start-val="0"
                  :end-val="totalSate.todo"
                  :duration="2600"
                />
              </div>
              <ElDivider direction="vertical" border-style="dashed" />
              <div class="px-8px text-right">
                <div class="mb-16px text-14px text-gray-400">{{ t('workplace.access') }}</div>
                <CountTo
                  class="text-20px"
                  :start-val="0"
                  :end-val="totalSate.access"
                  :duration="2600"
                />
              </div>
            </div>
          </ElCol>
        </ElRow>
      </ElSkeleton>
    </ElCard>
  </div>

  <ElRow class="mt-8px" :gutter="8" justify="space-between">
    <ElCol :xl="16" :lg="16" :md="24" :sm="24" :xs="24" class="mb-8px">
      <ElCard shadow="never">
        <template #header>
          <div class="h-3 flex justify-between">
            <span>{{ t('workplace.project') }}</span>
          </div>
        </template>
        <ElSkeleton :loading="loading" animated>
          <ElRow :gutter="8" class="gap-y-8px">
            <ElCol
              v-for="(item, index) in projects"
              :key="`card-${index}`"
              :xl="8"
              :lg="8"
              :md="8"
              :sm="24"
              :xs="24"
              class="!flex"
            >
              <ElCard
                shadow="hover"
                class="flex-1 cursor-pointer"
                body-class="flex h-full flex-col"
                @click="handleProjectClick(item.message)"
              >
                <div class="flex items-center">
                  <Icon
                    :icon="item.icon"
                    :size="25"
                    class="mr-8px flex-none"
                    :style="{ color: item.color }"
                  />
                  <span class="min-w-0 line-clamp-2 text-16px" :title="item.name">
                    {{ item.name }}
                  </span>
                </div>
                <div
                  class="mt-12px break-all line-clamp-2 text-12px text-gray-400"
                  :title="t(item.message)"
                >
                  {{ t(item.message) }}
                </div>
                <div
                  class="mt-auto flex items-center justify-between gap-8px pt-12px text-12px text-gray-400"
                >
                  <span class="min-w-0 truncate" :title="item.personal">{{ item.personal }}</span>
                  <span class="shrink-0 whitespace-nowrap">
                    {{ formatDate(item.time) }}
                  </span>
                </div>
              </ElCard>
            </ElCol>
          </ElRow>
        </ElSkeleton>
      </ElCard>

      <ElCard shadow="never" class="mt-8px">
        <ElSkeleton :loading="loading" animated>
          <ElRow :gutter="20" justify="space-between">
            <ElCol :xl="10" :lg="10" :md="24" :sm="24" :xs="24">
              <ElCard shadow="hover" class="mb-8px">
                <ElSkeleton :loading="loading" animated>
                  <Echart :options="pieOptionsData" :height="280" />
                </ElSkeleton>
              </ElCard>
            </ElCol>
            <ElCol :xl="14" :lg="14" :md="24" :sm="24" :xs="24">
              <ElCard shadow="hover" class="mb-8px">
                <ElSkeleton :loading="loading" animated>
                  <Echart :options="barOptionsData" :height="280" />
                </ElSkeleton>
              </ElCard>
            </ElCol>
          </ElRow>
        </ElSkeleton>
      </ElCard>
    </ElCol>
    <ElCol :xl="8" :lg="8" :md="24" :sm="24" :xs="24" class="mb-8px">
      <ElCard shadow="never">
        <template #header>
          <div class="h-3 flex justify-between">
            <span>{{ t('workplace.shortcutOperation') }}</span>
          </div>
        </template>
        <ElSkeleton :loading="loading" animated>
          <ElRow>
            <ElCol v-for="item in shortcut" :key="`team-${item.name}`" :span="8" class="mb-8px">
              <div class="flex items-center">
                <Icon :icon="item.icon" class="mr-8px" :style="{ color: item.color }" />
                <ElLink type="default" underline="never" @click="handleShortcutClick(item.url)">
                  {{ item.name }}
                </ElLink>
              </div>
            </ElCol>
          </ElRow>
        </ElSkeleton>
      </ElCard>
      <ElCard shadow="never" class="mt-8px">
        <template #header>
          <div class="h-3 flex justify-between">
            <span>{{ t('workplace.notice') }}</span>
            <ElLink type="primary" underline="never">{{ t('action.more') }}</ElLink>
          </div>
        </template>
        <ElSkeleton :loading="loading" animated>
          <div v-for="(item, index) in notice" :key="`dynamics-${index}`">
            <div class="flex items-center">
              <ElAvatar :src="avatar" :size="35" class="mr-16px">
                <img src="@/assets/common/avatar.gif" alt="" />
              </ElAvatar>
              <div>
                <div class="text-14px">
                  {{ item.type }} :
                  <span
                    v-for="(text, textIndex) in item.title"
                    :key="textIndex"
                    :class="{ 'text-[var(--el-color-primary)]': textIndex % 2 === 1 }"
                    >{{ text }}</span
                  >
                </div>
                <div class="mt-16px text-12px text-gray-400">
                  {{ formatDate(item.date) }}
                </div>
              </div>
            </div>
            <ElDivider />
          </div>
        </ElSkeleton>
      </ElCard>
    </ElCol>
  </ElRow>
</template>
