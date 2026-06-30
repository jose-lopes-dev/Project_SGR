<script setup>
definePageMeta({
  middleware: ["auth", "admin"],
  layout: "admin"
})

import DashboardCard from '~/components/DashboardCard.vue'
import BarChart from '~/components/BarChart.vue'

const { getDashboardKpis, getReceitaUltimos3Meses } = useApi()

const resumo = ref({})
const chartData = ref({
  labels: [],
  datasets: []
})
const currentMonthLabel = ref("")

const mesesPt = ["Jan", "Fev", "Mar", "Abr", "Mai", "Jun", "Jul", "Ago", "Set", "Out", "Nov", "Dez"]
const formatMes = (ym) => {
  const [y, m] = (ym || "").split("-").map(Number)
  if (!y || !m) return ym
  return `${mesesPt[m - 1]} ${y}`
}

onMounted(async () => {
  const hoje = new Date()
  const mes = hoje.getMonth() + 1
  const ano = hoje.getFullYear()
  const dataInicio = `${ano}-${String(mes).padStart(2, "0")}-01`
  const dataFim = `${ano}-${String(mes).padStart(2, "0")}-${String(new Date(ano, mes, 0).getDate()).padStart(2, "0")}`
  currentMonthLabel.value = `${mesesPt[mes - 1]} ${ano}`

  resumo.value = await getDashboardKpis({
    data_inicio: dataInicio,
    data_fim: dataFim
  })

  const dados = await getReceitaUltimos3Meses()

  if (dados && dados.length) {
    chartData.value = {
      labels: dados.map(d => formatMes(d.mes)),
      datasets: [
        {
          label: "Receita (€)",
          data: dados.map(d => d.receita),
          backgroundColor: "#2563eb",
          borderColor: "#1d4ed8",
          borderWidth: 1
        }
      ]
    }
  }
})
</script>

<template>
<div class="space-y-6">
  <h1 class="text-2xl font-bold">Dashboard</h1>

  <div class="grid grid-cols-4 gap-4">
    <DashboardCard :title="`Total Resíduos (${currentMonthLabel})`" :value="resumo.total_residuos"/>
    <DashboardCard :title="`Receita (${currentMonthLabel})`" :value="resumo.receita_total" format="currency"/>
    <DashboardCard :title="`Reutilizado (${currentMonthLabel})`" :value="resumo.total_reutilizado"/>
    <DashboardCard :title="`Aterro (${currentMonthLabel})`" :value="resumo.total_aterro"/>
  </div>

  <!-- ⬅ renderiza BarChart apenas se chartData tiver labels -->
  <BarChart v-if="chartData.labels.length" :chartData="chartData"/>
</div>
</template>