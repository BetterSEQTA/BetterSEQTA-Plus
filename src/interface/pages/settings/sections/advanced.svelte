<script lang="ts">
  import { delay } from "@/seqta/utils/delay";
  import Switch from "@/interface/components/Switch.svelte";
  import Button from "@/interface/components/Button.svelte";
  import { settingsState } from "@/seqta/utils/listeners/settingsState";
  import { openTermsOfServicePopup } from "@/seqta/utils/openers/openTermsOfServicePopup";
  import { showThemeOfTheMonthPopupNow } from "@/seqta/utils/openers/openThemeOfTheMonthPopup";
  import { closeExtensionPopup } from "@/seqta/utils/closers/closeExtensionPopup";
  import { getSnapshotForUpload } from "@/seqta/utils/cloudSettingsSync";

  import { matchesSearch, type SettingsSectionSharedProps } from "../shared";

  let { searchQuery = "" }: SettingsSectionSharedProps = $props();

  async function exportCloudSettingsJsonToFile() {
    const payload = await getSnapshotForUpload();
    const blob = new Blob([JSON.stringify(payload, null, 2)], {
      type: "application/json",
    });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `betterseqta-plus-settings-export-${new Date().toISOString().replace(/[:.]/g, "-")}.json`;
    a.click();
    URL.revokeObjectURL(url);
  }
</script>

{#if $settingsState.devMode && matchesSearch(searchQuery, "Developer mode", "Verbose logging", "Delay loading screen", "Sensitive hider", "Mock notices", "Show privacy notification", "Show theme of the month", "Export cloud settings JSON", "API base URL", "GitHub latest version override")}
  <div
    class="my-1 flex-col rounded-xl border border-zinc-200/80 bg-white p-1 shadow-sm dark:border-zinc-700/60 dark:bg-zinc-900/40"
  >
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Developer mode</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Enables developer mode, allowing you to test new features and changes.
        </p>
      </div>
      <div>
        <Switch
          state={$settingsState.devMode}
          onChange={(isOn: boolean) => (settingsState.devMode = isOn)}
        />
      </div>
    </div>
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Verbose logging</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Show diagnostic console output (indexer, theme manager, timetable colour patch, etc.)
        </p>
      </div>
      <div>
        <Switch
          state={$settingsState.verboseLogging ?? false}
          onChange={(isOn: boolean) => (settingsState.verboseLogging = isOn)}
        />
      </div>
    </div>
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Delay loading screen</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Keep the loading overlay visible for 5 extra seconds so you can preview canvas variants.
        </p>
      </div>
      <div>
        <Switch
          state={$settingsState.devDelayLoadingScreen ?? false}
          onChange={(isOn: boolean) => (settingsState.devDelayLoadingScreen = isOn)}
        />
      </div>
    </div>
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Sensitive hider</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Replace sensitive content with mock data
        </p>
      </div>
      <div>
        <Switch
          state={$settingsState.hideSensitiveContent ?? false}
          onChange={(isOn: boolean) => (settingsState.hideSensitiveContent = isOn)}
        />
      </div>
    </div>
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Mock notices</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Use fake notice data on homepage instead of real data
        </p>
      </div>
      <div>
        <Switch
          state={$settingsState.mockNotices ?? false}
          onChange={(isOn: boolean) => (settingsState.mockNotices = isOn)}
        />
      </div>
    </div>
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Show terms of service</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Show the terms of service acceptance popup (same as startup queue)
        </p>
      </div>
      <div>
        <Button
          onClick={async () => {
            settingsState.termsOfServiceLastAccepted = undefined;
            settingsState.privacyStatementShown = false;
            settingsState.privacyStatementLastUpdated = undefined;
            closeExtensionPopup();
            await delay(100);
            await openTermsOfServicePopup(undefined, { force: true });
          }}
          text="Show Now"
        />
      </div>
    </div>
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Show theme of the month</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Fetch and show the current month's popup now (ignores dismissed state)
        </p>
      </div>
      <div>
        <Button
          onClick={async () => {
            closeExtensionPopup();
            await delay(100);
            await showThemeOfTheMonthPopupNow();
          }}
          text="Show Now"
        />
      </div>
    </div>
    <div class="flex justify-between items-center px-4 py-3">
      <div class="pr-4">
        <h2 class="text-sm font-medium">Export cloud settings JSON</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Download the same payload as cloud sync (OAuth tokens stripped). For debugging and server
          testing.
        </p>
      </div>
      <div>
        <Button onClick={exportCloudSettingsJsonToFile} text="Export to file" />
      </div>
    </div>
    <div class="flex flex-col gap-2 px-4 py-3">
      <div>
        <h2 class="text-sm font-medium">GitHub latest version override</h2>
        <p class="text-xs text-zinc-600 dark:text-zinc-300">
          Pretend a newer GitHub release exists to test the update badge. Only applies when dev mode
          is on.
        </p>
      </div>
      <input
        type="text"
        placeholder="e.g. 9.9.9"
        value={$settingsState.devGhReleaseVersionOverride ?? ""}
        oninput={(e) => {
          settingsState.devGhReleaseVersionOverride = e.currentTarget.value;
        }}
        class="px-2 py-1 text-xs rounded-sm border bg-white dark:bg-zinc-800 border-zinc-300 dark:border-zinc-700 text-zinc-900 dark:text-zinc-100"
      />
    </div>
  </div>
{/if}
