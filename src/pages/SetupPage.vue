<template>
  <q-page id="setup-page" class="column items-center q-pa-md">
    <div class="setup-heading text-center q-mt-xl q-mb-md">{{ $t('LABEL_SETUP_HEADING') }}</div>

    <q-input
      v-model="title"
      outlined
      dark
      color="white"
      class="setup-input"
      input-class="setup-input-text text-center"
      :label="$t('LABEL_SETUP_PHRASE')"
      placeholder="MIS XV LUCIA♥"
      maxlength="40"
      counter
      :inputmode="showKeyboard ? 'none' : undefined"
      :autofocus="showKeyboard"
      @keyup.enter="save"
    >
      <template #append>
        <q-btn
          flat
          round
          dense
          :color="showKeyboard ? 'primary' : 'grey'"
          icon="sym_o_keyboard"
          :aria-label="$t('Toggle on-screen keyboard')"
          @mousedown.prevent
          @click="showKeyboard = !showKeyboard"
        />
      </template>
    </q-input>

    <!-- symbols that are hard to type -->
    <div class="row q-gutter-sm q-mt-sm justify-center">
      <q-btn v-for="symbol in symbols" :key="symbol" dense outline rounded class="symbol-btn" @click="title += symbol">{{ symbol }}</q-btn>
    </div>

    <div v-if="showKeyboard" class="setup-keyboard q-mt-md full-width">
      <on-screen-keyboard v-model="title" v-model:mode="keyboardMode" layout="qwerty" @enter="save" />
    </div>

    <q-input
      v-model="stripText"
      outlined
      dark
      color="white"
      class="setup-input q-mt-md"
      input-class="text-center"
      :label="$t('LABEL_SETUP_STRIP_TEXT')"
      :hint="$t('LABEL_SETUP_STRIP_HINT')"
      maxlength="40"
      @keyup.enter="save"
    />

    <q-input
      v-model="eventDateText"
      outlined
      dark
      color="white"
      class="setup-input q-mt-md"
      input-class="text-center"
      :label="$t('LABEL_SETUP_DATE')"
      :hint="$t('LABEL_SETUP_DATE_HINT')"
      maxlength="20"
      @keyup.enter="save"
    />

    <div class="setup-designs q-mt-md">
      <div class="setup-designs-label">{{ $t('LABEL_SETUP_DESIGN') }}</div>
      <div class="row q-gutter-sm justify-center">
        <button
          v-for="d in designs"
          :key="d.id"
          type="button"
          class="setup-design"
          :class="{ 'setup-design-active': design === d.id }"
          :style="{ background: d.bg, color: d.fg, borderColor: d.accent }"
          @click="design = d.id"
        >
          {{ d.name }}
        </button>
      </div>
    </div>

    <q-toggle v-model="showDate" dark color="white" class="q-mt-md" :label="$t('LABEL_SETUP_SHOW_DATE')" />

    <!-- preview, same look as the first screen of the guests -->
    <div class="setup-preview q-mt-md text-center text-white">
      <div class="setup-preview-title">{{ title || 'MIS XV LUCIA♥' }}</div>
      <div v-if="showDate" class="setup-preview-date">{{ eventDateOrToday(eventDateText, today) }}</div>
    </div>

    <div class="row q-gutter-md q-mt-md justify-center">
      <q-btn rounded no-caps size="lg" class="setup-save" :loading="saving" :disable="!title.trim()" @click="save">
        {{ $t('BTN_LABEL_SETUP_SAVE') }}
      </q-btn>
      <q-btn rounded no-caps outline color="white" size="lg" @click="router.push('/admin')">{{ $t('BTN_LABEL_SETUP_ADMIN') }}</q-btn>
    </div>
  </q-page>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { Notify, useQuasar } from 'quasar'
import { useI18n } from 'vue-i18n'
import { useLocalStorage } from '@vueuse/core'
import { _fetch } from '@/util/fetch_api.js'
import { eventDateOrToday, useToday } from '@/util/useToday'
import { useConfigurationStore } from '@/stores/configuration-store'
import OnScreenKeyboard, { type KeyboardMode } from '@/components/OnScreenKeyboard.vue'

const router = useRouter()
const $q = useQuasar()
const { t } = useI18n()
const configurationStore = useConfigurationStore()
const today = useToday()

const designs = [
  { id: 'noche', name: 'Noche estrellada', bg: '#0f0b24', fg: '#F5E6B8', accent: '#C9A24B' },
  { id: 'oro', name: 'Negro y oro', bg: '#1a160c', fg: '#F7E7A9', accent: '#D4AF37' },
  { id: 'blanco', name: 'Blanco elegante', bg: '#f7f3ea', fg: '#3B3226', accent: '#A08246' },
  { id: 'rosa', name: 'Rosa romántico', bg: '#f6cdd7', fg: '#7A2E45', accent: '#B76E79' },
  { id: 'esmeralda', name: 'Verde esmeralda', bg: '#143f2e', fg: '#F3EAD0', accent: '#C9A24B' },
  { id: 'fiesta', name: 'Fiesta de colores', bg: '#461660', fg: '#FFFFFF', accent: '#FF69B4' },
]
const symbols = ['♥', '♡', '★', '✦', '&', '❀', '♪']
const title = ref(configurationStore.configuration.uisettings.FRONTPAGE_TITLE ?? '')
const showDate = ref(configurationStore.configuration.uisettings.FRONTPAGE_SHOW_DATE)
const design = ref(configurationStore.configuration.uisettings.FRAME_DESIGN || 'noche')
const eventDateText = ref(configurationStore.configuration.uisettings.EVENT_DATE ?? '')
const stripText = ref(configurationStore.configuration.uisettings.STRIP_TEXT ?? '')
const saving = ref(false)

// kiosk mode has no system keyboard, so the in-app one is on by default on touch screens
const showKeyboard = useLocalStorage('setupShowOnScreenKeyboard', $q.platform.has.touch)
const keyboardMode = useLocalStorage<KeyboardMode>('setupOnScreenKeyboardMode', 'text')

const save = async () => {
  const phrase = title.value.trim()
  if (!phrase || saving.value) return

  saving.value = true
  try {
    // the admin endpoint takes the whole app config, so read it (with secrets), change two fields and write it back
    const current = await (await _fetch('/api/admin/config/app')).json()
    current.uisettings.FRONTPAGE_TITLE = phrase
    current.uisettings.FRONTPAGE_SHOW_DATE = showDate.value
    current.uisettings.STRIP_TEXT = stripText.value.trim()
    current.uisettings.EVENT_DATE = eventDateText.value.trim()
    current.uisettings.FRAME_DESIGN = design.value

    const response = await _fetch('/api/admin/config/app?reload=false', {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(current),
    })
    if (!response.ok) throw new Error(`${response.status} ${await response.text()}`)

    configurationStore.configuration.uisettings.FRONTPAGE_TITLE = phrase
    configurationStore.configuration.uisettings.FRONTPAGE_SHOW_DATE = showDate.value
    configurationStore.configuration.uisettings.STRIP_TEXT = stripText.value.trim()
    configurationStore.configuration.uisettings.EVENT_DATE = eventDateText.value.trim()
    configurationStore.configuration.uisettings.FRAME_DESIGN = design.value
    router.push('/')
  } catch (error) {
    console.error('saving the event phrase failed', error)
    Notify.create({ type: 'negative', message: t('MSG_SETUP_SAVE_FAILED') })
  } finally {
    saving.value = false
  }
}
</script>

<style lang="sass" scoped>
.setup-designs-label
  color: rgba(255,255,255,0.75)
  font-size: 0.9rem
  margin-bottom: 8px
.setup-design
  border: 3px solid
  border-radius: 14px
  padding: 10px 16px
  font-weight: 700
  cursor: pointer
  opacity: 0.65
.setup-design-active
  opacity: 1
  outline: 3px solid #fff
.setup-heading
  font-size: clamp(1.6rem, 5vw, 2.6rem)
  font-weight: 800
  letter-spacing: 0.08em

.setup-input
  width: min(92vw, 820px)

:deep(.setup-input-text)
  font-size: clamp(1.6rem, 5vw, 2.6rem)
  font-weight: 800

.symbol-btn
  min-width: 3rem
  font-size: 1.4rem
  color: #fff

.setup-keyboard
  max-width: 900px

.setup-preview
  width: min(92vw, 820px)
  padding: 1.5rem 1rem
  border: 1px dashed rgba(255, 255, 255, 0.35)
  border-radius: 16px
  background: #000
  text-shadow: 0 0 20px rgba(255, 255, 255, 0.5)

.setup-preview-title
  font-size: clamp(1.8rem, 7vw, 4rem)
  font-weight: 800
  line-height: 1.1
  overflow-wrap: anywhere

.setup-preview-date
  font-size: clamp(1.1rem, 3.5vw, 2rem)
  letter-spacing: 0.2em
  margin-top: 0.6rem
  opacity: 0.9

.setup-save
  background: #fff !important
  color: #000 !important
  font-weight: 800
  letter-spacing: 0.1em
</style>
