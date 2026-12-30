<script lang="ts">
    import settingsIcon from '../assets/icons/settings.svg';

    let settingsDialog: HTMLDialogElement;

    function openSettings() {
        settingsDialog.showModal();
    }

    function closeSettings() {
        settingsDialog.close();
    }

    let theme = $state(
        document.documentElement.dataset.theme || 'light'
    );

    function setTheme(value: string) {
        theme = value;
        document.documentElement.dataset.theme = value;
        localStorage.setItem('theme', value);
    }
</script>

<button class="settings-button" aria-label="Instellingen" onclick={openSettings}>
    <img src={settingsIcon} alt="" />
</button>

<dialog bind:this={settingsDialog} class="settings-dialog">
    <div class="settings-header">
        <h2>Instellingen</h2>
        <button class="close-button" onclick={closeSettings} aria-label="Sluiten">
            &times;
        </button>
    </div>

    <div class="settings-content">
        <div class="theme-selector">
          <label>
              <input
                  type="radio"
                  name="theme"
                  value="light"
                  checked={theme === 'light'}
                  onchange={() => setTheme('light')}
              />
              Light
          </label>

          <label>
              <input
                  type="radio"
                  name="theme"
                  value="dark"
                  checked={theme === 'dark'}
                  onchange={() => setTheme('dark')}
              />
              Dark
          </label>
      </div>
    </div>
</dialog>