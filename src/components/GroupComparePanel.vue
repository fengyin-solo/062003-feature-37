<template>
  <div class="compare-panel card">
    <h3>📊 组合表现对比</h3>
    <div v-if="!data || data.groups.length === 0" class="empty">
      暂无出道组合，无法进行对比
    </div>
    <div v-else>
      <div class="overall-tip">
        🏆 总销量冠军：<strong>{{ data.bestSales?.name }}</strong>
        <span v-if="data.bestRevenue && data.bestRevenue.id !== data.bestSales?.id">
          · 💰 总收入冠军：<strong>{{ data.bestRevenue.name }}</strong>
        </span>
        <span v-if="data.bestAvg && data.bestAvg.id !== data.bestSales?.id && data.bestAvg.id !== data.bestRevenue?.id">
          · 📈 单均冠军：<strong>{{ data.bestAvg.name }}</strong>
        </span>
      </div>

      <div class="compare-section">
        <div class="section-title">总销量对比</div>
        <div class="bar-chart">
          <div v-for="g in data.sortedBySales" :key="g.id" class="bar-row">
            <span class="bar-label">{{ g.name }}</span>
            <div class="bar-track">
              <div
                class="bar-fill sales"
                :style="{ width: barWidth(g.totalSales, data.bestSales?.totalSales) + '%' }"
              ></div>
            </div>
            <span class="bar-value">{{ g.totalSales.toLocaleString() }}</span>
          </div>
        </div>
      </div>

      <div class="compare-section">
        <div class="section-title">总收入对比（¥）</div>
        <div class="bar-chart">
          <div v-for="g in data.sortedByRevenue" :key="g.id" class="bar-row">
            <span class="bar-label">{{ g.name }}</span>
            <div class="bar-track">
              <div
                class="bar-fill revenue"
                :style="{ width: barWidth(g.totalRevenue, data.bestRevenue?.totalRevenue) + '%' }"
              ></div>
            </div>
            <span class="bar-value">{{ g.totalRevenue.toLocaleString() }}</span>
          </div>
        </div>
      </div>

      <div class="compare-section">
        <div class="section-title">平均单曲销量对比</div>
        <div class="bar-chart">
          <div v-for="g in data.sortedByAvg.filter((x) => x.avgSales > 0)" :key="g.id" class="bar-row">
            <span class="bar-label">{{ g.name }}</span>
            <div class="bar-track">
              <div
                class="bar-fill avg"
                :style="{ width: barWidth(g.avgSales, data.bestAvg?.avgSales) + '%' }"
              ></div>
            </div>
            <span class="bar-value">{{ g.avgSales.toLocaleString() }}</span>
          </div>
        </div>
      </div>

      <div class="detail-table">
        <div class="detail-header">
          <span>组合</span>
          <span>出道天数</span>
          <span>单曲数</span>
          <span>成员粉丝</span>
          <span>日均销量</span>
        </div>
        <div v-for="g in data.groups" :key="g.id" class="detail-row">
          <span class="group-name">{{ g.name }}</span>
          <span>{{ g.daysSinceDebut }}天</span>
          <span>{{ g.singles.length }}张</span>
          <span>{{ g.memberFans.toLocaleString() }}</span>
          <span>{{ g.salesPerDay }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  data: Object,
})

function barWidth(value, max) {
  if (!max || max === 0) return 0
  return Math.max(4, Math.round((value / max) * 100))
}
</script>

<style scoped>
.compare-panel h3 { margin-bottom: 0.75rem; }

.empty {
  color: var(--text-muted);
  font-size: 0.9rem;
}

.overall-tip {
  padding: 0.6rem 0.8rem;
  background: var(--bg-muted);
  border-radius: 6px;
  font-size: 0.85rem;
  color: var(--text-secondary);
  margin-bottom: 0.85rem;
  line-height: 1.5;
}

.overall-tip strong {
  color: var(--accent);
}

.compare-section {
  margin-bottom: 0.85rem;
}

.section-title {
  font-size: 0.8rem;
  color: var(--text-muted);
  font-weight: 600;
  margin-bottom: 0.4rem;
}

.bar-chart {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.bar-row {
  display: grid;
  grid-template-columns: 4.5rem 1fr 4.5rem;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
}

.bar-label {
  color: var(--text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.bar-track {
  height: 14px;
  background: var(--bg-muted);
  border-radius: 7px;
  overflow: hidden;
}

.bar-fill {
  height: 100%;
  border-radius: 7px;
  transition: width 0.4s ease;
}

.bar-fill.sales {
  background: linear-gradient(90deg, #6366f1, #8b5cf6);
}

.bar-fill.revenue {
  background: linear-gradient(90deg, #f59e0b, #ef4444);
}

.bar-fill.avg {
  background: linear-gradient(90deg, #10b981, #14b8a6);
}

.bar-value {
  color: var(--text-primary);
  text-align: right;
  font-variant-numeric: tabular-nums;
  font-size: 0.78rem;
}

.detail-table {
  margin-top: 0.85rem;
  padding-top: 0.75rem;
  border-top: 1px solid var(--border);
  font-size: 0.78rem;
}

.detail-header,
.detail-row {
  display: grid;
  grid-template-columns: 1fr 0.8fr 0.7fr 0.9fr 0.8fr;
  gap: 0.4rem;
  padding: 0.3rem 0;
}

.detail-header {
  color: var(--text-muted);
  font-weight: 600;
  border-bottom: 1px solid var(--border);
}

.detail-row {
  color: var(--text-secondary);
  border-bottom: 1px dashed var(--border-light);
}

.detail-row:last-child {
  border-bottom: none;
}

.group-name {
  color: var(--text-primary);
  font-weight: 500;
}
</style>
