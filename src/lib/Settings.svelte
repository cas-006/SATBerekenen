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
        document.documentElement.dataset.theme || 'dark'
    );

    function setTheme(value: string) {
        theme = value;
        document.documentElement.dataset.theme = value;
    }

    let background = $state(
      document.documentElement.dataset.background || 'forest'
    );

    function setBackground(value: string) {
        background = value;
        document.documentElement.dataset.background = value;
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

      <div>
        <label>
            <input
                type="radio"
                name="background"
                value="beach"
                checked={background === 'beach'}
                onchange={() => setBackground('beach')}
            />
            Strand
        </label>

        <label>
            <input
                type="radio"
                name="background"
                value="forest"
                checked={background === 'forest'}
                onchange={() => setBackground('forest')}
            />
            Bos
        </label>
      </div>
    </div>
</dialog>