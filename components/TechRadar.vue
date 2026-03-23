<template>
  <div class="radar-wrapper">
    <div class="radar-svg">
      <svg viewBox="0 0 500 500" width="100%" height="100%">
        <!-- Rings (outer to inner) -->
        <circle cx="250" cy="250" r="225" fill="#fafafa" stroke="#ddd" stroke-width="0.5" />
        <circle cx="250" cy="250" r="165" fill="#f2f2f2" stroke="#ddd" stroke-width="0.5" />
        <circle cx="250" cy="250" r="110" fill="#eaeaea" stroke="#ddd" stroke-width="0.5" />

        <!-- Quadrant dividers -->
        <line x1="250" y1="16" x2="250" y2="484" stroke="#ddd" stroke-width="0.5" />
        <line x1="16" y1="250" x2="484" y2="250" stroke="#ddd" stroke-width="0.5" />

        <!-- Quadrant labels -->
        <text x="28" y="30" fill="#555" font-size="7" font-weight="600" font-family="sans-serif">Levels</text>
        <text x="472" y="30" fill="#555" font-size="7" font-weight="600" font-family="sans-serif" text-anchor="end">Practices</text>
        <text x="28" y="486" fill="#555" font-size="7" font-weight="600" font-family="sans-serif">Tools</text>
        <text x="472" y="486" fill="#555" font-size="7" font-weight="600" font-family="sans-serif" text-anchor="end">Frameworks</text>

        <!-- Blips -->
        <g v-for="blip in blips" :key="blip.id">
          <!-- Adopted: solid fill -->
          <circle v-if="blip.ring === 2"
            :cx="pos(blip).x" :cy="pos(blip).y" r="14"
            :fill="colors[blip.q].bg" :stroke="colors[blip.q].stroke" stroke-width="1.5" />
          <!-- Experimenting: hollow with dashed border -->
          <circle v-else-if="blip.ring === 1"
            :cx="pos(blip).x" :cy="pos(blip).y" r="14"
            fill="white" :stroke="colors[blip.q].stroke" stroke-width="1.5" stroke-dasharray="3 2" />
          <!-- Not Started: hollow with dotted border -->
          <circle v-else
            :cx="pos(blip).x" :cy="pos(blip).y" r="14"
            fill="white" :stroke="colors[blip.q].stroke" stroke-width="1" stroke-dasharray="1 2" opacity="0.6" />
          <text :x="pos(blip).x" :y="pos(blip).y"
            :fill="blip.ring === 2 ? 'white' : colors[blip.q].stroke" font-size="7" text-anchor="middle" dominant-baseline="central" font-weight="bold" font-family="sans-serif">
            {{ blip.id }}
          </text>
        </g>
      </svg>
    </div>
    <div class="radar-legend">
      <div v-for="(qName, qi) in ['Levels','Practices','Tools','Frameworks']" :key="qi" class="leg-section">
        <div class="leg-title" :style="{ color: colors[qi].stroke }">{{ qName }}</div>
        <div v-for="b in blips.filter(b => b.q === qi)" :key="b.id" class="leg-row">
          <span class="leg-dot" :style="{
            background: b.ring === 2 ? colors[qi].bg : 'white',
            borderColor: colors[qi].stroke,
            borderStyle: b.ring === 2 ? 'solid' : b.ring === 1 ? 'dashed' : 'dotted',
            color: b.ring === 2 ? 'white' : colors[qi].stroke,
            opacity: b.ring === 0 ? 0.6 : 1
          }">{{ b.id }}</span>
          <span>{{ b.label }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const colors = [
  { bg: '#5b9aaa', stroke: '#3a7a8a' },
  { bg: '#6b9e6b', stroke: '#3d7a3d' },
  { bg: '#c49a3c', stroke: '#9e7a1e' },
  { bg: '#b05a5a', stroke: '#8c3a3a' },
]

// ring: 0=not-started(outer), 1=experimenting, 2=adopted(inner)
// q: 0=TL(levels), 1=TR(practices), 2=BL(tools), 3=BR(frameworks)
const blips = [
  { id: 1, label: 'L1-2 Tab Complete / IDE', q: 0, ring: 2, a: 0.15, d: 0.25 },
  { id: 2, label: 'L3 Context Engineering', q: 0, ring: 2, a: 0.85, d: 0.3 },
  { id: 3, label: 'L4 Compounding', q: 0, ring: 2, a: 0.5, d: 0.85 },
  { id: 4, label: 'L5 MCP & Skills', q: 0, ring: 2, a: 0.4, d: 0.35 },
  { id: 5, label: 'L6 Harness Engineering', q: 0, ring: 1, a: 0.5, d: 0.5 },
  { id: 6, label: 'L7 Background Agents', q: 0, ring: 0, a: 0.25, d: 0.35 },
  { id: 7, label: 'L8 Autonomous Teams', q: 0, ring: 0, a: 0.75, d: 0.65 },
  { id: 8, label: 'SDD', q: 1, ring: 2, a: 0.15, d: 0.25 },
  { id: 9, label: 'API-First', q: 1, ring: 2, a: 0.4, d: 0.7 },
  { id: 10, label: 'Best Practices First', q: 1, ring: 2, a: 0.65, d: 0.4 },
  { id: 11, label: 'Rigor Migration', q: 1, ring: 2, a: 0.85, d: 0.8 },
  { id: 12, label: 'Agent Experience First', q: 1, ring: 1, a: 0.2, d: 0.35 },
  { id: 13, label: 'SSOT', q: 1, ring: 1, a: 0.45, d: 0.6 },
  { id: 14, label: 'Workflow Formalization', q: 1, ring: 1, a: 0.7, d: 0.35 },
  { id: 15, label: 'TDD as Prompt Eng', q: 1, ring: 1, a: 0.9, d: 0.7 },
  { id: 16, label: 'Risk-Tiered Verification', q: 1, ring: 0, a: 0.3, d: 0.4 },
  { id: 17, label: 'Team Ceiling', q: 1, ring: 0, a: 0.7, d: 0.6 },
  { id: 18, label: 'Claude Code', q: 2, ring: 2, a: 0.15, d: 0.3 },
  { id: 19, label: 'MCP', q: 2, ring: 2, a: 0.5, d: 0.8 },
  { id: 20, label: 'OpenSpec', q: 2, ring: 2, a: 0.85, d: 0.4 },
  { id: 21, label: 'Pencil.dev', q: 2, ring: 1, a: 0.5, d: 0.5 },
  { id: 22, label: 'Superpowers', q: 3, ring: 2, a: 0.25, d: 0.35 },
  { id: 23, label: 'Agent Skills', q: 3, ring: 2, a: 0.75, d: 0.7 },
]

const radii = [225, 165, 110]

function pos(b) {
  const outer = radii[b.ring]
  const inner = b.ring < 2 ? radii[b.ring + 1] : 0
  const r = inner + (outer - inner) * (0.15 + b.d * 0.7)
  const starts = [180, 270, 90, 0]
  const deg = starts[b.q] + 8 + b.a * 74
  const rad = (deg * Math.PI) / 180
  return { x: 250 + r * Math.cos(rad), y: 250 + r * Math.sin(rad) }
}
</script>

<style scoped>
.radar-wrapper {
  display: flex;
  align-items: flex-start;
  gap: 20px;
  height: 420px;
}
.radar-svg {
  width: 420px;
  height: 420px;
  flex-shrink: 0;
}
.radar-legend {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px 20px;
  font-size: 10px;
  color: #555;
  line-height: 1.5;
}
.leg-title {
  font-weight: 700;
  font-size: 11px;
  margin-bottom: 2px;
}
.leg-row {
  display: flex;
  align-items: center;
  gap: 5px;
}
.leg-dot {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  border: 1.5px solid;
  font-size: 8px;
  font-weight: bold;
  color: white;
  flex-shrink: 0;
}
</style>
