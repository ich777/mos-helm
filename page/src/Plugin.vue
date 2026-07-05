<template>
  <div>
    <h2 class="mb-4">{{ $t('plugin_helm.title') }}</h2>

    <v-skeleton-loader v-if="loading" :loading="true" type="card" />

    <div v-else style="margin-bottom: 80px">
      <!-- Status Card -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-helm</v-icon>
          <span>{{ $t('plugin_helm.status') }}</span>
        </v-card-title>
        <v-card-text>
          <v-row>
            <v-col cols="12" md="4">
              <span class="text-subtitle-1 font-weight-medium">
                {{ $t('plugin_helm.version') }} {{ currentVersion || $t('plugin_helm.not_installed') }}
              </span>
            </v-col>
            <v-col cols="12" md="4">
              <span class="text-subtitle-1 font-weight-medium">
                {{ $t('plugin_helm.latest_version') }} {{ latestVersion || '-' }}
              </span>
            </v-col>
            <v-col cols="12" md="auto" class="d-flex ga-2 flex-nowrap flex-md-row">
              <v-btn size="small" variant="tonal" color="secondary" @click="checkForUpdates" :loading="checkingUpdates">
                {{ $t('plugin_helm.check_updates') }}
              </v-btn>
              <v-btn
                v-if="!currentVersion"
                size="small" variant="tonal" color="primary"
                @click="doInstall" :loading="installing"
              >
                {{ $t('plugin_helm.install') }}
              </v-btn>
              <v-btn
                v-else-if="updateAvailable"
                size="small" variant="tonal" color="primary"
                @click="doUpdate" :loading="updating"
              >
                {{ $t('plugin_helm.update') }}
              </v-btn>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>

      <!-- Settings Card -->
      <v-card class="mb-4 pa-0">
        <v-card-title class="d-flex align-center">
          <v-icon class="mr-2">mdi-cog</v-icon>
          <span>{{ $t('plugin_helm.settings') }}</span>
        </v-card-title>
        <v-card-text>
          <v-alert
            type="info"
            variant="tonal"
            density="compact"
            class="mb-3"
            :text="$t('plugin_helm.kubeconfig_hint')"
          />
          <v-switch
            v-model="settings.auto_update"
            :label="$t('plugin_helm.auto_update')"
            inset color="green" hide-details
            class="mt-2"
          />
          <v-btn color="primary" class="mt-4" @click="saveSettings" :loading="saving">
            <v-icon start>mdi-content-save</v-icon>
            {{ $t('plugin_helm.save_settings') }}
          </v-btn>
        </v-card-text>
      </v-card>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue';

const PLUGIN_NAME = 'helm';

const loading = ref(true);
const saving = ref(false);
const checkingUpdates = ref(false);
const updating = ref(false);
const installing = ref(false);

const currentVersion = ref('');
const latestVersion = ref('');
const updateAvailable = ref(false);

const settings = reactive({
  auto_update: false,
  version: '',
});

const getAuthHeaders = () => ({
  Authorization: 'Bearer ' + localStorage.getItem('authToken'),
});

const queryHelm = async (args, timeout = 30, parse_json = false) => {
  return fetch('/api/v1/mos/plugins/query', {
    method: 'POST',
    headers: {
      ...getAuthHeaders(),
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      command: 'helm',
      args,
      timeout,
      parse_json,
    }),
  });
};

const fetchSettings = async () => {
  try {
    const res = await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, {
      headers: getAuthHeaders(),
    });
    if (res.ok) {
      const data = await res.json();
      if (data.auto_update !== undefined) {
        settings.auto_update = data.auto_update;
      }
      if (data.version) {
        currentVersion.value = data.version;
      }
    }
  } catch (e) {
    console.error('Failed to fetch settings:', e);
  }
};

const saveSettings = async () => {
  saving.value = true;
  try {
    await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, {
      method: 'POST',
      headers: {
        ...getAuthHeaders(),
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        auto_update: settings.auto_update,
        version: currentVersion.value,
      }),
    });
  } catch (e) {
    console.error('Failed to save settings:', e);
  } finally {
    saving.value = false;
  }
};

const checkForUpdates = async () => {
  checkingUpdates.value = true;
  try {
    const res = await queryHelm(['check_version'], 15, true);
    if (res.ok) {
      const data = await res.json();
      if (data.success && data.output) {
        latestVersion.value = data.output.latest || '';
        updateAvailable.value = !!currentVersion.value && data.output.update_available === true;
      }
    }
  } catch (e) {
    console.error('Failed to check updates:', e);
  } finally {
    checkingUpdates.value = false;
  }
};

const doInstall = async () => {
  installing.value = true;
  try {
    const res = await queryHelm(['install_binary'], 120);
    if (!res.ok) {
      throw new Error('Install failed');
    }
    await fetchSettings();
    await checkForUpdates();
  } catch (e) {
    console.error('Failed to install:', e);
    alert('Failed to install helm. Check logs for details.');
  } finally {
    installing.value = false;
  }
};

const doUpdate = async () => {
  updating.value = true;
  try {
    const res = await queryHelm(['install_binary'], 120);
    if (!res.ok) {
      throw new Error('Update failed');
    }
    await fetchSettings();
    await checkForUpdates();
  } catch (e) {
    console.error('Failed to update:', e);
    alert('Failed to update helm. Check logs for details.');
  } finally {
    updating.value = false;
  }
};

onMounted(async () => {
  try {
    await fetchSettings();
    // Only auto-check the version when not installed yet
    if (!currentVersion.value) {
      checkForUpdates();
    }
  } catch (e) {
    console.error('Failed to initialize:', e);
  } finally {
    loading.value = false;
  }
});
</script>
