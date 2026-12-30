<script>

  import Counter from './lib/Counter.svelte'
</script>

<div class="transparent">
  <div class="selector">
    <button class="selection-button">Snelheid</button>
    <button class="selection-button">Afstand</button>
    <button class="selection-button">Tijd</button>
  </div>

  <div class="calculation-menu">
    <div class="input-field">
      <span class="type-label">Snelheid</span>
      <span class="unit-label">km/u</span>
      <input type="number" value="12">
    </div>

    <div class="input-field">
      <span class="type-label">Afstand</span>
      <span class="unit-label">km</span>
      <input type="number" value="6">
    </div>

    <hr />

    <div class="input-field">
      <span class="type-label">Tijd</span>
      <span class="unit-label">uur:min:sec</span>
      <input type="number" value="30">
    </div>
  </div>
</div>

