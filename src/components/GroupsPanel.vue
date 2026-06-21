<template>
  <div class="groups-panel card">
    <h3>🌟 出道组合</h3>
    <div v-if="groups.length === 0" class="empty">暂无出道组合</div>
    <div v-for="group in groups" :key="group.id" class="group-item">
      <div class="group-head">
        <strong>{{ group.name }}</strong>
        <span class="debut-day">第 {{ group.debutedDay }} 天出道</span>
      </div>
      <div class="members">
        {{ memberNames(group).join(' · ') }}
      </div>
      <div class="group-stats">
        <span>总销量 {{ group.totalSales.toLocaleString() }}</span>
        <span>{{ group.singles.length }} 张单曲</span>
        <span>总收入 ¥{{ totalRevenue(group).toLocaleString() }}</span>
      </div>

      <div class="advice-row" v-if="adviceMap[group.id]">
        <div class="advice-tag" :class="{ ready: adviceMap[group.id].canReleaseNow }">
          {{ adviceMap[group.id].canReleaseNow ? '可发行' : `冷却 ${adviceMap[group.id].daysUntilReady}天` }}
        </div>
        <span class="advice-text">{{ adviceMap[group.id].trendAdvice }}</span>
      </div>

      <button
        class="btn primary sm"
        :disabled="money < singleCost || (adviceMap[group.id] && !adviceMap[group.id].canReleaseNow)"
        @click="$emit('release', group.id)"
      >
        发行单曲 (¥{{ singleCost.toLocaleString() }})
      </button>

      <button v-if="group.singles.length > 0" class="btn link sm toggle-btn" @click="toggleExpand(group.id)">
        {{ expanded[group.id] ? '收起发行记录 ▲' : '查看发行记录 ▼' }}
      </button>

      <div v-if="expanded[group.id] && group.singles.length > 0" class="singles-list">
        <div class="singles-header">
          <span>单曲</span>
          <span>发行日</span>
          <span>销量</span>
          <span>收入</span>
        </div>
        <div
          v-for="(s, idx) in [...group.singles].reverse()"
          :key="idx"
          class="single-row"
          :class="{ latest: idx === 0 }"
        >
          <span>{{ s.title }}</span>
          <span>第 {{ s.day }} 天</span>
          <span>{{ s.sales.toLocaleString() }}</span>
          <span>¥{{ s.revenue.toLocaleString() }}</span>
        </div>
        <div class="singles-summary">
          平均销量：{{ avgSales(group).toLocaleString() }}
          <span class="sep">|</span>
          平均收入：¥{{ avgRevenue(group).toLocaleString() }}
          <span v-if="bestSingle(group)" class="sep">|</span>
          最佳单曲：{{ bestSingle(group)?.title }}（{{ bestSingle(group)?.sales.toLocaleString() }}）
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { GAME_CONFIG } from '../config/gameConfig'

const props = defineProps({
  groups: Array,
  trainees: Array,
  money: Number,
  releaseAdvice: Object,
})

defineEmits(['release'])

const singleCost = GAME_CONFIG.single.creationCost
const expanded = ref({})

const adviceMap = computed(() => {
  if (!props.releaseAdvice || !props.releaseAdvice.groups) return {}
  const map = {}
  for (const a of props.releaseAdvice.groups) {
    map[a.groupId] = a
  }
  return map
})

function memberNames(group) {
  return group.memberIds
    .map((id) => props.trainees.find((t) => t.id === id)?.name)
    .filter(Boolean)
}

function toggleExpand(groupId) {
  expanded.value = { ...expanded.value, [groupId]: !expanded.value[groupId] }
}

function totalRevenue(group) {
  return (group.singles || []).reduce((s, r) => s + (r.revenue || 0), 0)
}

function avgSales(group) {
  if (!group.singles || group.singles.length === 0) return 0
  return Math.round(group.totalSales / group.singles.length)
}

function avgRevenue(group) {
  const singles = group.singles || []
  if (singles.length === 0) return 0
  return Math.round(totalRevenue(group) / singles.length)
}

function bestSingle(group) {
  const singles = group.singles || []
  if (singles.length === 0) return null
  return singles.reduce((best, cur) => (cur.sales > best.sales ? cur : best), singles[0])
}
</script>

<style scoped>
.groups-panel h3 { margin-bottom: 0.75rem; }

.empty {
  color: var(--text-muted);
  font-size: 0.9rem;
}

.group-item {
  padding: 0.75rem;
  background: var(--bg-secondary);
  border-radius: 8px;
  margin-bottom: 0.75rem;
}

.group-head {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.35rem;
}

.debut-day {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.members {
  font-size: 0.85rem;
  color: var(--text-secondary);
  margin-bottom: 0.35rem;
}

.group-stats {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  font-size: 0.8rem;
  color: var(--text-muted);
  margin-bottom: 0.5rem;
}

.advice-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
}

.advice-tag {
  font-size: 0.7rem;
  padding: 0.15rem 0.5rem;
  border-radius: 4px;
  background: var(--bg-muted);
  color: var(--text-secondary);
}

.advice-tag.ready {
  background: var(--accent);
  color: #fff;
}

.advice-text {
  font-size: 0.78rem;
  color: var(--text-secondary);
}

.toggle-btn {
  margin-top: 0.5rem;
  padding: 0.2rem 0;
  font-size: 0.8rem;
}

.singles-list {
  margin-top: 0.75rem;
  padding-top: 0.75rem;
  border-top: 1px solid var(--border);
  font-size: 0.8rem;
}

.singles-header,
.single-row {
  display: grid;
  grid-template-columns: 1fr 0.7fr 0.7fr 0.8fr;
  gap: 0.5rem;
  padding: 0.3rem 0;
}

.singles-header {
  color: var(--text-muted);
  font-weight: 600;
  border-bottom: 1px solid var(--border);
}

.single-row {
  color: var(--text-secondary);
}

.single-row.latest {
  background: var(--bg-muted);
  border-radius: 4px;
  padding: 0.3rem 0.4rem;
  margin: 0.2rem -0.4rem;
}

.singles-summary {
  margin-top: 0.6rem;
  padding-top: 0.5rem;
  border-top: 1px dashed var(--border);
  color: var(--text-muted);
  font-size: 0.78rem;
}

.singles-summary .sep {
  margin: 0 0.5rem;
  color: var(--border);
}
</style>
