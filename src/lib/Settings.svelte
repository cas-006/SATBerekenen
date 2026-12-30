<script lang="ts">
    import settingsIcon from '../assets/icons/settings.svg';

    let settingsDialog: HTMLDialogElement;

    function openSettings() {
        settingsDialog.showModal();
    }

    function closeSettings() {
        settingsDialog.close();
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
        <p>Hier komen je instellingen.</p>
    </div>
</dialog>