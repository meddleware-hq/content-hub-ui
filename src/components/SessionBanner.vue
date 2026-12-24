<script setup lang="ts">
// The banner shown when a request finds no session. Two cases, because they need different words: a session that ended while the person worked (composer drafts stay on this
// device, sign in again), and a page load that was never signed in, such as the first visit after signing out, where "expired" would be wrong (FU-0334).
// Related: console.ts (the `expired` flag, `signedOut` and `reload`), ContentHubView.vue (shows it first).
// The shared notice and button.
import { UiButton, UiNotice } from '@meddleware/ui'
// The console context, which says whether the session ended.
import { useConsole } from '../console.js'

// The context.
const c = useConsole()
</script>

<template>
  <!-- Never signed in on this page: an ordinary sign-in, not an error. -->
  <UiNotice v-if="c.signedOut.value" type="info" class="session-banner">
    <strong>You are not signed in.</strong>
    Sign in to use the content hub.
    <!-- Opens the sign-in the service named, else reloads the top window so the access gateway asks. -->
    <UiButton variant="primary" @click="c.reload()">Sign in</UiButton>
  </UiNotice>
  <UiNotice v-else-if="c.expired.value" type="error" class="session-banner">
    <!-- What happened, then what is safe and what to do next. -->
    <strong>Your session has expired.</strong>
    Nothing you were doing is lost: composer drafts stay on this device. Sign in again to continue.
    <!-- Opens the sign-in the service named, else reloads the top window so the access gateway signs the person in again. -->
    <UiButton variant="primary" @click="c.reload()">Sign in again</UiButton>
  </UiNotice>
</template>

<style scoped>
/* The notice lays its text and button out in a wrapping row. */
.session-banner {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-xs);
  align-items: center;
}
</style>
