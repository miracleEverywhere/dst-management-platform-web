<template>
  <v-card>
    <v-card-title>
      <div class="card-header">
        {{ t('game.mod.setting.tabName') }}
        <div>
          <v-btn
            append-icon="ri-arrow-drop-down-line"
            :loading="multiEnableLoading || multiDisableLoading"
            color="primary"
          >
            {{ t('game.mod.add.headerMenuButton') }}
            <v-menu activator="parent">
              <v-list>
                <v-list-item
                  :disabled="preDownloadLoading"
                  class="text-info"
                  @click="openPreDownloadDialog"
                >
                  <template #prepend>
                    <v-icon
                      icon="ri-download-2-line"
                      size="22"
                    />
                  </template>
                  <v-list-item-title>
                    {{ t('game.mod.add.preDownload') }}
                  </v-list-item-title>
                </v-list-item>
                <v-list-item
                  :disabled="selectedMods.length===0||multiEnableLoading"
                  class="text-success"
                  @click="multiEnable"
                >
                  <template #prepend>
                    <v-icon
                      icon="ri-list-check-3"
                      size="22"
                    />
                  </template>
                  <v-list-item-title>
                    {{ t('game.mod.add.enableMulti') }}
                  </v-list-item-title>
                </v-list-item>
                <v-list-item
                  :disabled="selectedMods.length===0||multiDisableLoading"
                  class="text-warning"
                  @click="multiDisable"
                >
                  <template #prepend>
                    <v-icon
                      icon="ri-prohibited-2-line"
                      size="22"
                    />
                  </template>
                  <v-list-item-title>
                    {{ t('game.mod.setting.multiDisable') }}
                  </v-list-item-title>
                </v-list-item>
                <v-list-item
                  :disabled="selectedMods.length===0||multiDeleteLoading"
                  class="text-error"
                  @click="multiDelete"
                >
                  <template #prepend>
                    <v-icon
                      icon="ri-delete-bin-2-line"
                      size="22"
                    />
                  </template>
                  <v-list-item-title>
                    {{ t('game.mod.add.deleteMulti') }}
                  </v-list-item-title>
                </v-list-item>
                <v-list-item
                  :disabled="deleteAcfLoading"
                  class="text-error"
                  @click="deleteAcfDialog=true"
                >
                  <template #prepend>
                    <v-icon
                      icon="ri-delete-bin-line"
                      size="22"
                    />
                  </template>
                  <v-list-item-title>
                    {{ t('game.mod.add.deleteAcf') }}
                  </v-list-item-title>
                </v-list-item>
              </v-list>
            </v-menu>
          </v-btn>
          <v-dialog
            v-model="preDownloadDialog"
            :persistent="preDownloadLoading"
            :width="mobile?'90%':'40%'"
          >
            <v-card min-height="300">
              <v-card-title>
                <div class="card-header">
                  <span>
                    {{ t('game.mod.add.preDownloadDialog.title') }}
                  </span>
                  <v-btn
                    :disabled="preDownloadFetchInfoLoading"
                    :loading="preDownloadLoading"
                    @click="preDownload"
                  >
                    {{ t('game.mod.add.preDownloadDialog.button') }}
                  </v-btn>
                </div>
              </v-card-title>
              <v-card-text v-if="!preDownloadFetchInfoLoading">
                <v-alert
                  color="warning"
                  density="compact"
                  class="mt-2 mb-4"
                >
                  {{ t('game.mod.add.preDownloadDialog.tip') }}
                </v-alert>

                <v-progress-linear
                  v-model="preDownloadProgress"
                  color="info"
                  height="12"
                  rounded
                  rounded-bar
                  class="mb-4"
                />

                <v-chip
                  v-for="mod in modList"
                  :key="mod.id"
                  :color="mod.color"
                  label
                  class="mr-4 mt-4"
                >
                  {{ mod.name }}
                </v-chip>
              </v-card-text>
              <v-card-text v-else>
                <result
                  :height="230"
                  type="info"
                  :title="t('game.mod.setting.tip.fetching')"
                />
              </v-card-text>
            </v-card>
          </v-dialog>
          <v-dialog
            v-model="deleteAcfDialog"
            :persistent="deleteAcfLoading"
            :width="mobile?'90%':'40%'"
          >
            <v-card>
              <v-card-title>
                {{ t('game.mod.add.deleteAcfTitle') }}
              </v-card-title>
              <v-card-text>
                <v-alert
                  color="info"
                  border="start"
                  variant="tonal"
                  class="my-2"
                >
                  {{ t('game.mod.add.deleteAcfText') }}
                </v-alert>
              </v-card-text>
              <v-card-actions>
                <v-btn
                  :disabled="deleteAcfLoading"
                  :loading="deleteAcfLoading"
                  @click="handleDeleteAcf"
                >
                  {{ t('game.mod.add.deleteMod') }}
                </v-btn>
              </v-card-actions>
            </v-card>
          </v-dialog>
        </div>
      </div>
    </v-card-title>
    <v-card-text class="mt-4">
      <v-radio-group
        v-if="!modInOne"
        v-model="selectedWorldId"
        inline
        class="mb-2"
        @update:model-value="getEnabledMods"
      >
        <v-radio
          v-for="world in worldData"
          :key="world.id"
          :label="world.worldName"
          :value="world.id"
          class="mr-4"
        />
      </v-radio-group>
      <v-text-field
        v-model="downloadedModSearch"
        :loading="downloadedModsLoading || enabledModsLoading"
        :label="t('game.mod.add.search')"
        variant="outlined"
        hide-details
        single-line
        :placeholder="t('placeholders.game.modSearch')"
      >
        <template #append>
          <v-btn
            :loading="downloadedModsLoading || enabledModsLoading"
            prepend-icon="ri-refresh-line"
            color="default"
            variant="elevated"
            size="large"
            @click="refreshModData"
          >
            {{ t('game.mod.add.refresh') }}
          </v-btn>
        </template>
      </v-text-field>
      <v-sheet
        border
        rounded
        class="mt-4"
      >
        <v-data-table
          v-model="selectedMods"
          show-select
          return-object
          :headers="headers"
          :items="tableItems"
          :search="downloadedModSearch"
          :loading="downloadedModsLoading || enabledModsLoading"
          item-selectable="selectable"
        >
          <template #loading>
            <v-skeleton-loader type="table-row@10" />
          </template>

          <template #item.preview_url="{ item }">
            <v-img
              v-if="item.id!==0"
              :src="item.preview_url"
              :width="100"
              cover
              rounded
              aspect-ratio="1"
              class="ma-2"
            >
              <template #placeholder>
                <div class="d-flex align-center justify-center fill-height">
                  <v-progress-circular
                    color="grey-lighten-4"
                    indeterminate
                  />
                </div>
              </template>
            </v-img>
            <div
              v-else
              class="d-flex align-center justify-center ma-2"
              style="width: 100px; height: 100px;"
            >
              <v-icon
                icon="ri-prohibited-2-line"
                size="56"
                color="info"
              />
            </div>
          </template>
          <template #item.name="{ item }">
            <v-chip
              label
              color="info"
            >
              {{ item.name }}
            </v-chip>
          </template>
          <template #item.enabled="{ item }">
            <v-switch
              :model-value="isEnabled(item.id)"
              :loading="isModStatusLoading(item.id)"
              :disabled="enabledModsLoading || isModStatusLoading(item.id)"
              color="success"
              density="compact"
              hide-details
              inset
              @update:model-value="handleModStatusChange(item, $event)"
            />
          </template>
          <template #item.configure="{item}">
            <v-btn
              :disabled="item.id===0"
              color="info"
              icon="ri-settings-3-line"
              variant="text"
              size="small"
              @click="handleModAction('configure', item)"
            />
          </template>
          <template #item.serverSize="{ item, value }">
            <v-chip
              v-if="item.id!==0"
              label
              color="primary"
            >
              {{ formatBytes(parseInt(value)) }}
            </v-chip>
            <v-chip
              v-else
              label
              color="primary"
            >
              -
            </v-chip>
          </template>
          <template #item.id="{ item }">
            <v-chip
              v-if="item.id!==0"
              label
            >
              {{ item.id }}
            </v-chip>
            <v-chip
              v-else
              label
            >
              -
            </v-chip>
          </template>
          <template #item.update="{ item }">
            <template v-if="item.id!==0">
              <v-chip
                v-if="item.file_url!==''"
                label
              >
                {{ t('game.mod.add.notUGC') }}
              </v-chip>
              <v-chip
                v-if="item.file_url===''&&item.serverSize===item.localSize"
                label
                color="success"
              >
                {{ t('game.mod.add.needNoUpdate') }}
              </v-chip>
              <v-chip
                v-if="item.file_url===''&&item.serverSize!==item.localSize"
                label
                color="error"
              >
                {{ t('game.mod.add.needUpdate') }}
              </v-chip>
            </template>
            <template v-else>
              <v-chip
                label
                color="info"
                >
                -
              </v-chip>
            </template>
          </template>
          <template #item.actions="{ item }">
            <v-btn
              color="info"
              append-icon="ri-arrow-drop-down-line"
              variant="text"
            >
              {{ t('game.mod.add.actions') }}
              <v-menu activator="parent">
                <v-list>
                  <v-list-item
                    v-if="!isEnabled(item.id)"
                    :disabled="isModStatusLoading(item.id)"
                    class="text-success"
                    @click="handleModAction('enable', item)"
                  >
                    <template #prepend>
                      <v-icon
                        icon="ri-file-check-line"
                        size="22"
                      />
                    </template>
                    <v-list-item-title>
                      {{ t('game.mod.add.enable') }}
                    </v-list-item-title>
                  </v-list-item>
                  <v-list-item
                    v-else
                    :disabled="isModStatusLoading(item.id)"
                    class="text-warning"
                    @click="handleModAction('disable', item)"
                  >
                    <template #prepend>
                      <v-icon
                        icon="ri-prohibited-2-line"
                        size="22"
                      />
                    </template>
                    <v-list-item-title>
                      {{ t('game.mod.setting.disable') }}
                    </v-list-item-title>
                  </v-list-item>
                  <v-list-item
                    v-if="item.id!==0"
                    class="text-info"
                    @click="handleModAction('configure', item)"
                  >
                    <template #prepend>
                      <v-icon
                        icon="ri-settings-3-line"
                        size="22"
                      />
                    </template>
                    <v-list-item-title>
                      {{ t('game.mod.add.configure') }}
                    </v-list-item-title>
                  </v-list-item>
                  <v-list-item
                    v-if="item.id!==0"
                    :disabled="modUpdateLoading"
                    class="text-info"
                    @click="handleModAction('update', item)"
                  >
                    <template #prepend>
                      <v-icon
                        icon="ri-arrow-up-circle-line"
                        size="22"
                      />
                    </template>
                    <v-list-item-title>
                      {{ t('game.mod.add.updateMod') }}
                    </v-list-item-title>
                  </v-list-item>
                  <v-list-item
                    v-if="item.id!==0"
                    :disabled="deleteModLoading"
                    class="text-error"
                    @click="handleModAction('delete', item)"
                  >
                    <template #prepend>
                      <v-icon
                        icon="ri-delete-bin-line"
                        size="22"
                      />
                    </template>
                    <v-list-item-title>
                      {{ t('game.mod.add.deleteMod') }}
                    </v-list-item-title>
                  </v-list-item>
                </v-list>
              </v-menu>
            </v-btn>
          </template>
        </v-data-table>
      </v-sheet>
    </v-card-text>
    <config-dialog
      v-model="configDialog"
      :room-i-d="globalStore.room.id"
      :world-i-d="requestWorldID()"
      :mod="configMod"
      :height="configDialogHeight"
    />
  </v-card>
</template>

<script setup>
import ConfigDialog from "@/views/game/components/mod/configDialog.vue"
import modApi from "@/api/mod"
import useGlobalStore from "@store/global.js"
import { formatBytes } from "@/utils/tools"
import { showSnackbar } from "@/utils/snackbar"
import { useI18n } from "vue-i18n"
import roomApi from "@/api/room"
import { computed, ref } from "vue"
import { useDisplay } from "vuetify/framework"

const globalStore = useGlobalStore()
const { mobile } = useDisplay()
const { t } = useI18n()

const roomData = ref({})
const worldData = ref([])
const modInOne = ref(true)
const selectedWorldId = ref(0)

const downloadedMods = ref([])
const downloadedModsLoading = ref(false)
const downloadedModSearch = ref('')
const selectedMods = ref([])

const enabledMods = ref([])
const enabledModsLoading = ref(false)
const enabledModIds = computed(() => new Set(enabledMods.value.map(mod => mod.id)))
const isEnabled = modID => enabledModIds.value.has(modID)

const tableItems = computed(() => [
  {
    id: 0,
    name: t('game.mod.setting.clientModsDisabled'),
    serverSize: '0',
    localSize: '0',
    // eslint-disable-next-line camelcase
    file_url: '',
    // eslint-disable-next-line camelcase
    preview_url: '',
    selectable: false,
  },
  ...downloadedMods.value,
])

const headers = [
  { key: 'preview_url', title: t('game.mod.add.preview') },
  { key: 'name', title: t('game.mod.add.name') },
  { key: 'enabled', title: t('game.mod.add.enabledStatus') },
  { key: 'configure', title: t('game.mod.add.configure') },
  { key: 'serverSize', title: t('game.mod.add.size') },
  { key: 'id', title: 'ID' },
  { key: 'update', title: t('game.mod.add.update') },
  { key: 'actions', title: t('game.mod.add.actions') },
]

const requestWorldID = () => (modInOne.value ? 0 : selectedWorldId.value)

const getRoomTotalInfo = async () => {
  if (globalStore.room.id === 0) return

  const response = await roomApi.base.get({ id: globalStore.room.id })

  roomData.value = response.data.roomData || {}
  worldData.value = response.data.worldData || []
  modInOne.value = !!roomData.value.modInOne
  if (!modInOne.value && worldData.value.length > 0) {
    selectedWorldId.value = worldData.value[0].id
  } else {
    selectedWorldId.value = 0
  }
}

const getDownloadedMods = async () => {
  const reqForm = {
    roomID: globalStore.room.id,
  }

  downloadedModsLoading.value = true
  try {
    const response = await modApi.downloaded.get(reqForm)

    downloadedMods.value = response.data || []
    selectedMods.value = []
  } finally {
    downloadedModsLoading.value = false
  }
}

const fetchEnabledMods = async () => {
  const reqForm = {
    roomID: globalStore.room.id,
    worldID: requestWorldID(),
  }

  const response = await modApi.setting.enabledMods.get(reqForm)

  return response.data || []
}

const getEnabledMods = async () => {
  enabledModsLoading.value = true
  try {
    enabledMods.value = await fetchEnabledMods()
  } finally {
    enabledModsLoading.value = false
  }
}

const refreshModData = () => {
  getDownloadedMods()
  getEnabledMods()
}

const configDialog = ref(false)
const configMod = ref({})
const configDialogHeight = ref(400)

const openConfigDialog = mod => {
  if (!mod || mod.id === 0) return

  configMod.value = mod
  configDialogHeight.value = Math.max(260, Math.min(560, window.innerHeight - 320))
  configDialog.value = true
}

const handleModAction = (action, mod) => {
  switch (action) {
    case "enable":
      modEnable(mod)
      break
    case "disable":
      modDisable(mod)
      break
    case "configure":
      openConfigDialog(mod)
      break
    case "update":
      modUpdate(mod)
      break
    case "delete":
      handleDeleteMod(mod)
      break
    default:
      showSnackbar("牛哇", "error")
  }
}

const modStatusLoadingIds = ref(new Set())

const isModStatusLoading = modID => modStatusLoadingIds.value.has(modID)

const setModStatusLoading = (modID, loading) => {
  const next = new Set(modStatusLoadingIds.value)

  if (loading) {
    next.add(modID)
  } else {
    next.delete(modID)
  }
  modStatusLoadingIds.value = next
}

const submitModStatus = async (mod, enabled) => {
  if (!mod || isModStatusLoading(mod.id)) return

  setModStatusLoading(mod.id, true)
  try {
    const reqForm = {
      roomID: globalStore.room.id,
      worldID: requestWorldID(),
      id: mod.id,
    }

    if (enabled) {
      // eslint-disable-next-line camelcase
      reqForm.file_url = mod.file_url || ''
    }

    const response = enabled
      ? await modApi.add.enable.post(reqForm)
      : await modApi.setting.disableMod.post(reqForm)

    if (response?.message) {
      showSnackbar(response.message)
    }
  } catch {
    // axios 拦截器已经提示错误
  } finally {
    try {
      await getEnabledMods()
    } catch {
      // 刷新失败时 axios 拦截器已经提示错误
    } finally {
      setModStatusLoading(mod.id, false)
    }
  }
}

const handleModStatusChange = (mod, enabled) => {
  submitModStatus(mod, !!enabled)
}

const modEnable = mod => submitModStatus(mod, true)

const modDisable = mod => submitModStatus(mod, false)

const modUpdateLoading = ref(false)

const modUpdate = mod => {
  modUpdateLoading.value = true

  const reqFrom = {
    roomID: globalStore.room.id,
    id: mod.id,
    // eslint-disable-next-line camelcase
    file_url: mod.file_url,
    update: true,
    name: mod.name,
    size: mod.serverSize,
  }

  modApi.download.post(reqFrom).then(response => {
    showSnackbar(response.message)
    getDownloadedMods()
  }).finally(() => {
    modUpdateLoading.value = false
  })
}

const multiEnableLoading = ref(false)

const multiEnable = async () => {
  let allSuccess = true
  const messages = []

  multiEnableLoading.value = true
  try {
    for (const mod of selectedMods.value) {
      const reqForm = {
        roomID: globalStore.room.id,
        worldID: requestWorldID(),
        id: mod.id,
        // eslint-disable-next-line camelcase
        file_url: mod.file_url,
      }

      try {
        const response = await modApi.add.enable.post(reqForm)

        if (response?.message) {
          messages.push(response.message)
        }
      } catch {
        allSuccess = false
        showSnackbar(`${mod.name} ${t('game.mod.add.enableMultiFail')}`, 'error')
      }
    }

    if (allSuccess) {
      selectedMods.value = []

      // 单个模组的提示可能包含“已被全局屏蔽”等额外信息，去重后合并成一条
      const uniqueMessages = [...new Set(messages)]

      showSnackbar(uniqueMessages.length > 0 ? uniqueMessages.join('；') : t('game.mod.add.enableMultiSuccess'))
    }

    await getEnabledMods()
  } finally {
    multiEnableLoading.value = false
  }
}

const multiDisableLoading = ref(false)

const multiDisable = async () => {
  if (!selectedMods.value.length) return

  let allSuccess = true

  multiDisableLoading.value = true
  try {
    for (const mod of selectedMods.value) {
      try {
        await modApi.setting.disableMod.post({
          roomID: globalStore.room.id,
          worldID: requestWorldID(),
          id: mod.id,
        })
      } catch {
        allSuccess = false
        showSnackbar(`${mod.name} ${t('game.mod.add.disableMultiFail')}`, 'error')
      }
    }

    if (allSuccess) {
      selectedMods.value = []
      showSnackbar(t('game.mod.add.multiDisableSuccess'))
    }

    await getEnabledMods()
  } finally {
    multiDisableLoading.value = false
  }
}

const preDownloadLoading = ref(false)
const preDownloadProgress = ref(0)

const preDownload = async () => {
  preDownloadLoading.value = true

  for (let i = 0; i < modList.value.length; i++) {
    const reqFrom = {
      roomID: globalStore.room.id,
      id: modList.value[i].id,
      // eslint-disable-next-line camelcase
      file_url: modList.value[i].file_url,
      update: false,
      name: modList.value[i].name,
      size: modList.value[i].size,
      sync: true,
    }

    try {
      await modApi.download.post(reqFrom)

      modList.value[i].color = 'success'
      preDownloadProgress.value = ((i+1) / modList.value.length) * 100
    } catch {
      showSnackbar(`${modList.value[i].name} ${t('game.mod.add.preDownloadFail')}`, 'error')
    }
  }

  preDownloadProgress.value = 100
  preDownloadLoading.value = false
}

const preDownloadDialog = ref(false)

const preDownloadFetchInfoLoading = ref(false)

const modList = ref([])

const openPreDownloadDialog = () => {
  preDownloadDialog.value = true
  preDownloadFetchInfoLoading.value = true
  modList.value = []
  fetchEnabledMods().then(responseData => {
    for (const mod of responseData) {
      if (mod.id <= 0) continue

      modList.value.push({
        id: mod.id,
        name: mod.name,
        // eslint-disable-next-line camelcase
        file_url: mod.file_url,
        size: mod.serverSize,
        color: 'default',
      })
    }
  }).finally(() => {
    preDownloadFetchInfoLoading.value = false
  })
}

const deleteModLoading = ref(false)

const handleDeleteMod = mod => {
  deleteModLoading.value = true

  const reqFrom = {
    roomID: globalStore.room.id,
    id: mod.id,
    // eslint-disable-next-line camelcase
    file_url: mod.file_url,
  }

  modApi.delete.post(reqFrom).then(response => {
    showSnackbar(response.message)
    getDownloadedMods()
  }).finally(() => {
    deleteModLoading.value = false
  })
}

const deleteAcfLoading = ref(false)
const deleteAcfDialog = ref(false)

const handleDeleteAcf = () => {
  deleteAcfLoading.value = true

  const reqForm = {
    roomID: globalStore.room.id,
  }

  modApi.delete.acf.delete(reqForm).then(response => {
    deleteAcfDialog.value = false
    showSnackbar(response.message)
    getDownloadedMods()
  }).finally(() => {
    deleteAcfLoading.value = false
  })
}

const multiDeleteLoading = ref(false)

const multiDelete = () => {
  multiDeleteLoading.value = true

  const reqForm = {
    roomID: globalStore.room.id,
    mods: [],
  }

  for (const mod of selectedMods.value) {
    if (mod.id <= 0) continue

    reqForm.mods.push({
      id: mod.id,
      // eslint-disable-next-line camelcase
      file_url: mod.file_url,
    })
  }

  modApi.delete.multi.post(reqForm).then(response => {
    showSnackbar(response.message)
    selectedMods.value = []
    getDownloadedMods()
  }).finally(() => {
    multiDeleteLoading.value = false
  })
}

onMounted(async () => {
  await getRoomTotalInfo()
  await Promise.all([getDownloadedMods(), getEnabledMods()])
})
</script>
