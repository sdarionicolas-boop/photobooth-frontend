<template>
  <q-page-sticky position="bottom" id="gallery-toolbar" class="toolbar" v-if="item">
    <div class="q-mb-lg action-buttons col">
      <!-- right after taking a picture the operator decides: keep it or take it again -->
      <div v-if="presenterMode" class="q-pa-md row flex flex-center">
        <q-btn
          id="presenter-button-retake"
          stack
          rounded
          no-caps
          size="lg"
          color="orange-9"
          class="q-mr-md action-button col-auto"
          icon="sym_o_replay"
          :label="$t('BTN_LABEL_RETAKE')"
          @click="emit('retake')"
        />
        <q-btn
          id="presenter-button-save"
          stack
          rounded
          no-caps
          size="lg"
          color="green-8"
          class="action-button col-auto"
          icon="sym_o_check_circle"
          :label="$t('BTN_LABEL_SAVE_PHOTO')"
          @click="emit('save')"
        />
      </div>
      <div class="q-pa-md row flex flex-center">
        <q-btn
          v-if="showDelete"
          stack
          rounded
          class="q-mr-sm action-button action-button-delete col-auto glass-effect"
          color="primary"
          no-caps
          icon="sym_o_delete"
          :label="$t('BTN_LABEL_GALLERY_DELETE')"
          @click="confirmDeleteDialog = true"
        />

        <q-btn
          v-if="showFilter && enableFilter"
          stack
          no-caps
          rounded
          color="primary"
          class="q-mr-sm action-button action-button-filter col-auto glass-effect"
          icon="sym_o_filter"
          :label="$t('BTN_LABEL_GALLERY_FILTER')"
          @click="invokeToggleDisplayFilter"
        />
        <q-btn
          v-if="(item.media_type === 'image' || item.media_type === 'collage') && isPrintableImage(item.processed)"
          stack
          no-caps
          rounded
          color="primary"
          class="q-mr-sm action-button action-button-sign col-auto glass-effect"
          icon="sym_o_draw"
          :label="$t('BTN_LABEL_GALLERY_SIGN')"
          @click="router.push({ name: 'signature', params: { id: item.id } })"
        />
        <q-btn
          v-if="showDownload"
          stack
          no-caps
          rounded
          color="primary"
          class="q-mr-sm action-button action-button-download col-auto glass-effect"
          icon="sym_o_download"
          :label="$t('BTN_LABEL_GALLERY_DOWNLOAD')"
          @click="openURL(`/sharepage/#?url=${encodeURIComponent(mediaUrl)}`)"
        />
        <ShareTriggerButtons
          v-if="showShare"
          :triggers="shareButtons"
          :current-item-is-image="isPrintableImage(item.processed)"
          @trigger-action="invokeShareAction"
        ></ShareTriggerButtons>

        <FrontpageTriggerButtons
          v-if="lastActionTriggerButton"
          class="q-ml-md"
          :triggers="[lastActionTriggerButton]"
          @trigger-action="invokeAction"
        ></FrontpageTriggerButtons>
      </div>

      <div class="q-mr-sm row flex flex-center">
        <q-badge color="grey-8" class="q-mr-xs" v-if="props.image_number && props.images_total">
          <q-icon name="sym_o_tag" color="white" class="q-mr-xs" />
          {{
            $t('LABEL_ELEMENT_X_OF_Y', {
              no: props.image_number,
              total: props.images_total,
            })
          }}
        </q-badge>
      </div>
    </div>
  </q-page-sticky>
  <q-dialog v-model="confirmDeleteDialog">
    <q-card id="gallery-confirm-delete-dialog" class="q-pa-sm" style="min-width: 350px" flat>
      <q-card-section class="row items-center" style="flex-wrap: nowrap">
        <q-avatar icon="sym_o_delete" color="primary" text-color="white" />
        <span class="q-ml-sm">{{ $t('MSG_CONFIRM_DELETE_IMAGE') }}</span>
      </q-card-section>

      <q-card-actions align="right">
        <q-btn v-close-popup flat :label="$t('BTN_LABEL_CANCEL')" />
        <q-btn v-close-popup :label="$t('BTN_LABEL_DELETE_IMAGE')" color="primary" @click="[invokeDeleteMediaitem(item.id), $emit('closeEvent')]" />
      </q-card-actions>
    </q-card>
  </q-dialog>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { openURL } from 'quasar'
import { useRouter } from 'vue-router'
import { default as ShareTriggerButtons, type ShareSchema } from '../ShareTriggerButtons.vue'
import { default as FrontpageTriggerButtons } from '../FrontpageTriggerButtons.vue'
import type { TriggerSchema } from '@/types/trigger-schema'
import type { MediaitemPublic } from '@/dto/generated'
import { isPrintableImage } from '@/util/media_is_type'

const router = useRouter()
const confirmDeleteDialog = ref(false)

const props = defineProps<{
  item: MediaitemPublic
  image_number?: number
  images_total?: number
  showDownload: boolean
  showDelete: boolean
  showFilter: boolean
  showShare: boolean
  shareButtons: ShareSchema[]
  enableFilter: boolean
  lastActionTriggerButton: TriggerSchema | null
  presenterMode?: boolean
}>()

const emit = defineEmits<{
  triggerShareAction: [config_index: number]
  triggerToggleDisplayFilter: []
  triggerDeleteMediaitem: [id: string]
  triggerAction: [trigger: TriggerSchema]
  save: []
  retake: []
  closeEvent: [] // from quasar
}>()

function invokeShareAction(config_index: number) {
  emit('triggerShareAction', config_index)
}

function invokeToggleDisplayFilter() {
  emit('triggerToggleDisplayFilter')
}

function invokeDeleteMediaitem(id: string) {
  emit('triggerDeleteMediaitem', id)
}

function invokeAction(trigger: TriggerSchema) {
  emit('triggerAction', trigger)
}

const mediaUrl = computed(() => `/media/full/${props.item.id}?rev=${props.item.revision}`)
</script>

<style lang="sass"></style>
