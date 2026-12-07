<script lang="ts">
  import SettingsCard from "../SettingsCard.svelte";
  import Switch from "@/interface/components/Switch.svelte";
  import ConnectMobileApp from "@/interface/components/ConnectMobileApp.svelte";
  import CloudSettingsSync from "@/interface/components/CloudSettingsSync.svelte";
  import CloudHeader from "@/interface/components/store/CloudHeader.svelte";
  import SettingRow from "../SettingRow.svelte";
  import PluginSettingsBlocks from "../PluginSettingsBlocks.svelte";
  import { settingsState } from "@/seqta/utils/listeners/settingsState";
  import { cloudAuth } from "@/seqta/utils/cloudAuth";
  import { matchesSearch, type SettingsSectionSharedProps } from "../shared";
  import { toMountableComponent } from "@/types/mountableComponent";

  let { showDisclaimer, showCloudPanel, searchQuery = "" }: SettingsSectionSharedProps = $props();

  let cloudState = $state(cloudAuth.state);
  $effect(() => {
    const unsub = cloudAuth.subscribe((s) => {
      cloudState = s;
    });
    return unsub;
  });

  const founderBadgeSetting = {
    title: "Titlebar cloud badges",
    description: "Show your Cloud badges in the SEQTA titlebar",
  } as const;

  const showCloudCardHeader = $derived(
    matchesSearch(searchQuery, "BetterSEQTA cloud", "Account & sync"),
  );

  const showFounderBadgeSetting = $derived(
    matchesSearch(
      searchQuery,
      founderBadgeSetting.title,
      founderBadgeSetting.description,
      "founder badge",
      "titlebar",
      "founder",
    ),
  );

  const showCloudAccountCard = $derived(showCloudCardHeader || showFounderBadgeSetting);
</script>

{#if matchesSearch(searchQuery, "Connect mobile app", "Link your SEQTA session to DesQTA — the modern desktop and mobile app for SEQTA Learn")}
  <SettingsCard>
    <SettingRow
      title="Connect mobile app"
      description="Link your SEQTA session to DesQTA — the modern desktop and mobile app for SEQTA Learn"
      id={0}
      Component={toMountableComponent(ConnectMobileApp)}
      {searchQuery}
      props={{}}
    />
  </SettingsCard>
{/if}

{#if showCloudAccountCard}
  <SettingsCard>
    {#if showCloudCardHeader}
      <div class="flex justify-between items-center px-4 py-3">
        <div class="pr-4">
          <h2 class="text-sm font-medium">BetterSEQTA cloud</h2>
          <p class="text-xs text-zinc-600 dark:text-zinc-300">Account & sync</p>
        </div>
        <div>
          <CloudHeader compact alwaysShowUserName onClick={showCloudPanel} />
        </div>
      </div>
    {/if}
    {#if cloudState.isLoggedIn}
      <div class="px-3 pb-3" class:pt-3={!showCloudCardHeader}>
        {#if showCloudCardHeader}
          <CloudSettingsSync
            showDisclaimer={(onConfirm, onCancel) =>
              showDisclaimer(
                onConfirm,
                onCancel,
                "Restore from cloud?",
                "This will replace your local settings with the cloud backup. Continue?",
              )}
          />
        {/if}
        {#if showFounderBadgeSetting}
          <SettingRow
            title={founderBadgeSetting.title}
            description={founderBadgeSetting.description}
            id={17}
            Component={toMountableComponent(Switch)}
            {searchQuery}
            props={{
              state: $settingsState.showTitlebarFounderBadge !== false,
              onChange: (isOn: boolean) => (settingsState.showTitlebarFounderBadge = isOn),
            }}
          />
        {/if}
      </div>
    {:else if showFounderBadgeSetting}
      <div class="px-5 pb-4 text-sm text-zinc-600 dark:text-zinc-400">Sign in to Cloud first.</div>
    {/if}
  </SettingsCard>
{/if}

<PluginSettingsBlocks section="account" {showDisclaimer} {searchQuery} />
