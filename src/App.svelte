<script lang="ts">
  import SpeedInput from "./lib/input-fields/SpeedInput.svelte";
  import DistanceInput from "./lib/input-fields/DistanceInput.svelte";
  import TimeInput from "./lib/input-fields/TimeInput.svelte";
  import { Option } from "./options";
  import Settings from "./lib/Settings.svelte";
  import { tick } from "svelte";

  let selected = $state(Option.TIME);
  const options = Object.values(Option);

  async function selectOption(option: Option) {
    if (selected === option) return;
    
    
    document.startViewTransition(async () => {
      selected = option;
    });
  }

</script>

<div class="transparent">
  <div class="selector">
    {#each options as option}
      <button
        class={`selection-button ${selected === option ? 'selected' : ''}`}
        onclick={() => selectOption(option)}
      >
        {option}
      </button>
    {/each}
  </div>
  

  <div class="calculation-menu">
    {#each options.filter(option => option !== selected) as option}
      {#if option === Option.SPEED}
        <SpeedInput />
      {:else if option === Option.DISTANCE}
        <DistanceInput />
      {:else if option === Option.TIME}
        <TimeInput />
      {/if}
    {/each}

    <hr />

    {#if selected === Option.SPEED}
      <SpeedInput />
    {:else if selected === Option.DISTANCE}
      <DistanceInput />
    {:else if selected === Option.TIME}
      <TimeInput />
    {/if}
  </div>

  <Settings />
</div>

