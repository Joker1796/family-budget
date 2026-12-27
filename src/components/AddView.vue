<script setup>
import { ref, computed, onMounted } from 'vue'
import { categoriesOf, childrenOf, recurring, saveTx, deleteTx } from '../store'
import { estimate, paymentsOf, scheduledPart } from '../recurring'
import { isoDate, parseAmount, money } from '../format'
import CatIcon from './CatIcon.vue'
import Segmented from './Segmented.vue'
import DateField from './DateField.vue'
import AmountInput from './AmountInput.vue'
import { localRef } from '../local'

const TYPES = [
  { value: 'expense', label: 'Расход' },
  { value: 'income', label: 'Доход' },
]

// tx — редактирование существующей записи, draft — предзаполненная новая (оплата регулярного платежа)
const props = defineProps({ tx: { type: Object, default: null }, draft: { type: Object, default: null } })
const emit = defineEmits(['saved', 'cancel'])

const init = props.tx ?? props.draft ?? {}

// новая запись открывается на том типе, что выбирали в прошлый раз
const lastType = localRef('fb.addType', 'expense', ['expense', 'income'])
const type = ref(init.type ?? lastType.value)
const amountStr = ref(init.amount ? String(init.amount) : '')
const category = ref(init.category ?? '')
const comment = ref(init.comment ?? '')
const date = ref(init.date ?? isoDate())
// регулярный платёж, оплатой которого считается запись (для draft он уже задан)
const linked = ref(props.draft ? '' : (init.recurringId ?? ''))
// ипотека: сколько из суммы по графику (остальное — досрочно)
const scheduledStr = ref(props.tx?.recurringId ? String(scheduledPart(props.tx)) : '')
const flash = ref('')
const saved = ref(null) // последняя сохранённая запись — для «Отменить»
const justSaved = ref(false) // кнопка на секунду показывает «Сохранено»
const amountInput = ref(null)
let flashTimer, savedTimer

const COLUMNS = 4
const categoryRows = computed(() => {
  const rows = []
  const parents = new Set()
  for (const c of categoriesOf(type.value)) {
    // Подтипы выводим один раз вместе с заголовком. Сам источник выбрать нельзя.
    if (parents.has(c.parent)) continue
    const children = childrenOf(c.id)
    const group = children.length ? c : null
    if (group) parents.add(c.id)
    const items = group ? children : [c]

    // Группы идут по порядку, у большой группы повторяем заголовок на каждой строке.
    // Одиночные категории заполняют свободные места сверху вниз, за пределами рамок.
    for (let i = 0; i < items.length; i += COLUMNS) {
      const part = items.slice(i, i + COLUMNS)
      let row = group ? rows.at(-1) : rows.find((r) => r.free > 0)
      if (!row || row.free < part.length) {
        row = { key: part[0].id, parts: [], free: COLUMNS }
        rows.push(row)
      }
      row.parts.push({ group, items: part, start: COLUMNS - row.free + 1 })
      row.free -= part.length
    }
  }
  return rows
})
const amount = computed(() => parseAmount(amountStr.value))
// у выбранной категории есть регулярные платежи — предлагаем отметить запись как оплату
const payments = computed(() =>
  props.draft || type.value !== 'expense' ? [] : recurring.value.filter((r) => r.category === category.value),
)
const linkedRec = computed(() => payments.value.find((r) => r.id === linked.value))
const mortgage = computed(() => {
  const id = props.draft ? props.draft.recurringId : linked.value
  const rec = recurring.value.find((r) => r.id === id)
  return rec?.kind === 'mortgage' ? rec : null
})
const scheduled = computed(() => parseAmount(scheduledStr.value))
const extra = computed(() => (mortgage.value ? Math.max(0, amount.value - scheduled.value) : 0))

// по умолчанию — прошлый платёж по графику
function prefillScheduled() {
  const last = mortgage.value && paymentsOf(mortgage.value).find((t) => t.id !== props.tx?.id)
  if (last && !scheduledStr.value) scheduledStr.value = String(scheduledPart(last))
}
prefillScheduled()
const ready = computed(() => Boolean(amount.value && category.value))

// подсказка на кнопке: чего не хватает или что именно сохранится
const saveLabel = computed(() => {
  if (justSaved.value) return 'Сохранено'
  if (!amount.value && !category.value) return 'Введите сумму и выберите категорию'
  if (!amount.value) return 'Введите сумму'
  if (!category.value) return 'Выберите категорию'
  return linkedRec.value ? `Оплатить «${linkedRec.value.name}» ${money(amount.value)}` : `Сохранить ${money(amount.value)}`
})

onMounted(() => !props.tx && amountInput.value?.focus())

function setType(t) {
  type.value = t
  if (!props.tx) lastType.value = t
  category.value = ''
  linked.value = ''
}

// повторный тап снимает выбор
function pick(name) {
  justSaved.value = false
  category.value = category.value === name ? '' : name
  unlink()
  if (!amount.value) amountInput.value?.focus()
}

// тап по платежу подставляет его сумму и название, повторный — отвязывает
function link(rec) {
  if (linked.value === rec.id) return unlink()
  unlink()
  linked.value = rec.id
  if (!amount.value) amountStr.value = String(estimate(rec))
  if (!comment.value.trim()) comment.value = rec.name
  prefillScheduled()
}

function unlink() {
  if (linkedRec.value && comment.value === linkedRec.value.name) comment.value = ''
  linked.value = ''
}

function showFlash(text, tx = null) {
  clearTimeout(flashTimer)
  flash.value = text
  saved.value = tx
  flashTimer = setTimeout(() => {
    flash.value = ''
    saved.value = null
  }, 5000)
}

function save() {
  if (!amount.value) {
    amountInput.value?.focus()
    return showFlash('Введите сумму')
  }
  if (!category.value) return showFlash('Выберите категорию')
  if (mortgage.value && !scheduled.value) return showFlash('Введите платёж по графику')
  if (mortgage.value && scheduled.value > amount.value) return showFlash('Платёж по графику больше всей суммы')
  const fields = { type: type.value, amount: amount.value, category: category.value, comment: comment.value.trim(), date: date.value, extra: extra.value }
  if (props.tx) fields.id = props.tx.id
  if (props.draft) Object.assign(fields, { recurringId: props.draft.recurringId, period: props.draft.period })
  else Object.assign(fields, { recurringId: linked.value, period: linked.value ? date.value.slice(0, 7) : '' })
  const tx = saveTx(fields)
  if (props.tx || props.draft) return emit('saved')
  showFlash(`Сохранено: ${linkedRec.value?.name ?? tx.category}, ${money(tx.amount)}`, tx)
  clearTimeout(savedTimer)
  justSaved.value = true
  savedTimer = setTimeout(() => (justSaved.value = false), 1500)
  amountStr.value = ''
  comment.value = ''
  category.value = ''
  linked.value = ''
  scheduledStr.value = ''
  amountInput.value?.focus()
  emit('saved')
}

function undo() {
  deleteTx(saved.value.id)
  showFlash('Запись удалена')
}

function remove() {
  if (!confirm('Удалить запись?')) return
  deleteTx(props.tx.id)
  emit('saved')
}
</script>

<template>
  <section class="add">
    <p v-if="draft" class="draft-title">Оплата: {{ draft.comment }}</p>
    <Segmented v-else :model-value="type" :options="TYPES" @update:model-value="setType" />

    <AmountInput ref="amountInput" v-model="amountStr" class="amount" :class="type" enterkeyhint="done" placeholder="0 ₽" @input="justSaved = false" @keyup.enter="save" />

    <Transition name="expand">
      <div v-if="mortgage" class="expand"><div>
        <div class="row mortgage-split">
          <label>Из них по графику<AmountInput v-model="scheduledStr" placeholder="0 ₽" @keyup.enter="save" /></label>
          <div class="field">Досрочно<b>{{ money(extra) }}</b></div>
        </div>
      </div></div>
    </Transition>

    <div class="row">
      <input v-model="comment" placeholder="Комментарий" @keyup.enter="save" />
      <DateField v-model="date" align="right" />
    </div>

    <p class="flash" :class="{ ok: saved }">
      <Transition name="fade" mode="out-in">
        <span :key="flash">
          {{ flash }}
          <button v-if="saved" class="link" @click="undo">Отменить</button>
        </span>
      </Transition>
    </p>

    <Transition name="fade" mode="out-in">
      <div :key="type" class="categories" :style="{ '--columns': COLUMNS }">
        <div v-for="row in categoryRows" :key="row.key" class="cat-line">
          <template v-for="part in row.parts" :key="part.items[0].id">
            <div v-if="part.group" class="cat-group-title" aria-hidden="true" :style="{ gridColumn: part.start + ' / span ' + part.items.length }">
              <CatIcon v-if="part.items.length > 1" :icon="part.group.icon" :size="15" />{{ part.group.name }}
            </div>
            <div
              class="cat-buttons" :class="{ 'cat-group': part.group }" :style="{ '--span': part.items.length }"
              :role="part.group ? 'group' : undefined" :aria-label="part.group?.name"
            >
              <button
                v-for="c in part.items" :key="c.id" :class="{ active: category === c.name }"
                :aria-pressed="category === c.name" @click="pick(c.name)"
              >
                <CatIcon :icon="c.icon" :size="26" /><span>{{ c.name }}</span>
              </button>
            </div>
          </template>
        </div>
      </div>
    </Transition>

    <Transition name="expand">
      <div v-if="payments.length" class="expand"><div>
        <div class="rec-links">
          <small>Это оплата регулярного платежа?</small>
          <div class="rec-chips">
            <button v-for="r in payments" :key="r.id" :class="{ active: linked === r.id }" @click="link(r)">
              ↻ {{ r.name }}<small>{{ r.kind === 'variable' ? '~' : '' }}{{ money(estimate(r)) }}</small>
            </button>
          </div>
        </div>
      </div></div>
    </Transition>

    <div class="actions save-bar">
      <button class="primary" :class="{ waiting: !ready && !justSaved, done: justSaved }" @click="save">
        <Transition name="fade" mode="out-in"><span :key="justSaved">{{ tx ? 'Сохранить' : saveLabel }}</span></Transition>
      </button>
      <button v-if="tx || draft" @click="emit('cancel')">Отмена</button>
      <button v-if="tx" class="danger" @click="remove">Удалить</button>
    </div>
  </section>
</template>
