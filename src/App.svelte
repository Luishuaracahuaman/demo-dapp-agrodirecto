<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { BrowserProvider, formatEther } from 'ethers';

  let account = '';
  let balance = '';
  let errorMsg = '';
  let isConnecting = false;
  let networkName = '';
  let currencySymbol = '';
  let currentChainHex = '';

  async function refreshData() {
    if (!account) return;
    try {
      const ethProvider = (window as any)['ethereum'];
      const provider = new BrowserProvider(ethProvider);

      const network = await provider.getNetwork();
      const id = Number(network.chainId);
      currentChainHex = '0x' + id.toString(16);
      let isAllowed = false;

      if (id === 11155111) {
        networkName = 'Ethereum Sepolia';
        currencySymbol = 'ETH';
        isAllowed = true;
      } else if (id === 560048 || id === 17000) {
        networkName = 'Ethereum Hoodi';
        currencySymbol = 'ETH';
        isAllowed = true;
      } else if (id === 57) {
        networkName = 'Syscoin NEVM';
        currencySymbol = 'SYS';
        isAllowed = true;
      } else if (id === 5700 || id === 57000) {
        networkName = 'Syscoin NEVM Testnet';
        currencySymbol = 'tSYS';
        isAllowed = true;
      } else if (id === 570) {
        networkName = 'Rollux';
        currencySymbol = 'SYS';
        isAllowed = true;
      } else if (id === 1) {
        networkName = 'Ethereum Mainnet';
        currencySymbol = 'ETH';
        isAllowed = true;
      } else if (id === 137) {
        networkName = 'Polygon Mainnet';
        currencySymbol = 'POL';
        isAllowed = true;
      } else if (id === 57057 || network.name.toLowerCase().includes('testnet')) {
        networkName = 'Testnet';
        currencySymbol = 'tSYS';
        isAllowed = true;
      } else {
        networkName = `Red no admitida (${id})`;
        currencySymbol = 'Tokens';
      }

      if (!isAllowed) {
        try {
          await ethProvider.request({
            method: 'wallet_switchEthereumChain',
            params: [{ chainId: '0xaa36a7' }],
          });
          return; // Esperamos a que se dispare el evento chainChanged
        } catch (switchError) {
          errorMsg = `Estás en "${networkName}". Por favor cambia manualmente a Sepolia, Hoodi o Testnet en tu Wallet.`;
          account = '';
          return;
        }
      }

      const rawBalance = await provider.getBalance(account);
      balance = formatEther(rawBalance);
      errorMsg = '';
    } catch (err: any) {
      console.error(err);
    }
  }

  async function connectWallet() {
    errorMsg = '';
    isConnecting = true;

    try {
      const ethProvider = (window as any)['ethereum'];
      if (!ethProvider)
        throw new Error('No se detectó una billetera compatible. Por favor instala tu Wallet (ej. MetaMask).');

      const provider = new BrowserProvider(ethProvider);
      const accounts = await provider.send('eth_requestAccounts', []);

      if (accounts.length > 0) {
        account = accounts[0];
        await refreshData();
      }
    } catch (err: any) {
      console.error(err);
      const errorString = err?.message || '';

      if (err?.code === 4001 || errorString.includes('4001')) {
        errorMsg = 'Conexión rechazada. Necesitas aceptar la solicitud en tu Wallet.';
      } else if (
        err?.code === 4100 ||
        errorString.includes('4100') ||
        errorString.includes('Connection required')
      ) {
        errorMsg =
          'Tu Wallet está bloqueada o necesita autorización. Abre la extensión en tu navegador (arriba a la derecha), desbloquéala y vuelve a intentar.';
      } else {
        errorMsg =
          'Ocurrió un error de conexión. Asegúrate de que tu Wallet esté instalada y desbloqueada.';
      }
    } finally {
      isConnecting = false;
    }
  }

  function disconnectWallet() {
    account = '';
    balance = '';
    errorMsg = '';
    networkName = '';
    currencySymbol = '';
    currentChainHex = '';
  }

  let isDropdownOpen = false;

  const NETWORK_ICONS: Record<string, string> = {
    '0xaa36a7': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#627EEA"/><path d="M11.75 4L7 11.5l4.75 2.5L16.5 11.5 11.75 4z" fill="#fff" fill-opacity="0.8"/><path d="M11.75 18L7 12.5l4.75 2.5 4.75-2.5L11.75 18z" fill="#fff" fill-opacity="0.8"/></svg>`,
    '0x88bb0': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#E8EAEF"/><path d="M11.75 4L7 11.5l4.75 2.5L16.5 11.5 11.75 4z" fill="#343434"/><path d="M11.75 18L7 12.5l4.75 2.5 4.75-2.5L11.75 18z" fill="#343434"/></svg>`,
    '0x39': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#0082C6"/><path d="M12 6.5C8.96 6.5 6.5 8.96 6.5 12c0 3.04 2.46 5.5 5.5 5.5 3.04 0 5.5-2.46 5.5-5.5 0-3.04-2.46-5.5-5.5-5.5zm1.5 9c-2.48 0-4.5-2.02-4.5-4.5 0-.58.11-1.12.31-1.62l4.81 4.81c-.19.19-.4.31-.62.31zm2.69-1.69l-4.81-4.81c.19-.19.4-.31.62-.31 2.48 0 4.5 2.02 4.5 4.5 0 .58-.11 1.12-.31 1.62z" fill="#fff"/></svg>`,
    '0x1644': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#4B215E"/><path d="M12 6.5C8.96 6.5 6.5 8.96 6.5 12c0 3.04 2.46 5.5 5.5 5.5 3.04 0 5.5-2.46 5.5-5.5 0-3.04-2.46-5.5-5.5-5.5zm1.5 9c-2.48 0-4.5-2.02-4.5-4.5 0-.58.11-1.12.31-1.62l4.81 4.81c-.19.19-.4.31-.62.31zm2.69-1.69l-4.81-4.81c.19-.19.4-.31.62-.31 2.48 0 4.5 2.02 4.5 4.5 0 .58-.11 1.12-.31 1.62z" fill="#fff"/></svg>`,
    '0x23a': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#D6F926"/><path d="M15 8l-6 4 6 4V8z" fill="#000"/></svg>`,
    '0x1': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#627EEA"/><path d="M11.75 4L7 11.5l4.75 2.5L16.5 11.5 11.75 4z" fill="#fff" fill-opacity="0.8"/><path d="M11.75 18L7 12.5l4.75 2.5 4.75-2.5L11.75 18z" fill="#fff" fill-opacity="0.8"/></svg>`,
    '0x89': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#8247E5"/><path d="M16 13l-4 2.5L8 13V8l4-2.5L16 8v5z" fill="#fff"/></svg>`,
    '0xdee1': `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><defs><linearGradient id="testnet-grad" x1="0" y1="0" x2="24" y2="24" gradientUnits="userSpaceOnUse"><stop stop-color="#4B215E"/><stop offset="0.5" stop-color="#9C2A59"/><stop offset="1" stop-color="#F25B5B"/></linearGradient></defs><circle cx="12" cy="12" r="12" fill="url(#testnet-grad)"/><path d="M12 5.5c-1.5 0-3 1.5-3 4 0 2.5 1.5 3.5 3 4.5 1.5-1 3-2 3-4.5C15 7 13.5 5.5 12 5.5zM8 15h8v2H8z" fill="#fff"/></svg>`,
    unknown: `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#999"/><circle cx="12" cy="12" r="6" fill="#fff"/></svg>`
  };

  $: currentNetworkName =
    currentChainHex === '0xaa36a7' ? 'Ethereum Sepolia' :
    currentChainHex === '0x88bb0' ? 'Ethereum Hoodi' :
    currentChainHex === '0x39' ? 'Syscoin NEVM' :
    currentChainHex === '0x1644' ? 'Syscoin NEVM Testnet' :
    currentChainHex === '0x23a' ? 'Rollux' :
    currentChainHex === '0x1' ? 'Ethereum Mainnet' :
    currentChainHex === '0x89' ? 'Polygon Mainnet' :
    currentChainHex === '0xdee1' ? 'Testnet' : 'Red Desconocida';

  $: currentNetworkIcon = NETWORK_ICONS[currentChainHex] || NETWORK_ICONS['unknown'];

  async function switchNetwork(targetChainId: string) {
    isDropdownOpen = false;
    if (!targetChainId || targetChainId === currentChainHex) return;

    try {
      const ethProvider = (window as any)['ethereum'];
      await ethProvider.request({
        method: 'wallet_switchEthereumChain',
        params: [{ chainId: targetChainId }],
      });
      // La red cambiará y el evento chainChanged actualizará los datos automáticamente
    } catch (switchError: any) {
      console.error(switchError);
      if (switchError.code === 4902) {
        errorMsg = "Esta red no está en tu Wallet. Por favor, añádela primero.";
      } else {
        errorMsg = "No se pudo cambiar de red. Verifica tu Wallet.";
      }
    }
  }

  function toggleDropdown() {
    isDropdownOpen = !isDropdownOpen;
  }

  function handleChainChanged() {
    if (account) refreshData();
  }

  function handleAccountsChanged(accounts: string[]) {
    if (accounts.length === 0) {
      disconnectWallet();
    } else {
      account = accounts[0];
      refreshData();
    }
  }

  onMount(() => {
    const ethProvider = (window as any)['ethereum'];
    if (ethProvider) {
      ethProvider.on('chainChanged', handleChainChanged);
      ethProvider.on('accountsChanged', handleAccountsChanged);
    }
  });

  onDestroy(() => {
    const ethProvider = (window as any)['ethereum'];
    if (ethProvider) {
      ethProvider.removeListener('chainChanged', handleChainChanged);
      ethProvider.removeListener('accountsChanged', handleAccountsChanged);
    }
  });
</script>

<main class="app-container">
  <div class="card animate-slide-up">
    <h1 class="brand-title">Conexión</h1>

    {#if !account}
      <div class="action-section">
        <button
          class="connect-btn {isConnecting ? 'loading' : ''}"
          on:click={connectWallet}
          disabled={isConnecting}
        >
          {#if isConnecting}
            <span class="spinner"></span> Conectando...
          {:else}
            Conectar Wallet
          {/if}
        </button>
      </div>
    {:else}
      <div class="dashboard animate-slide-up">
        <div class="info-card">
          <div class="info-icon">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="20"
              height="20"
              viewBox="0 0 24 24"
              fill="none"
              stroke="var(--tierra-fertil)"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              ><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path><circle
                cx="12"
                cy="7"
                r="4"
              ></circle></svg
            >
          </div>
          <div class="info-content">
            <span class="info-label">Dirección Pública</span>
            <span class="info-value address" title={account}>{account}</span>
          </div>
        </div>

        <div class="info-card" style="z-index: 10; position: relative;">
          <div class="info-icon">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="20"
              height="20"
              viewBox="0 0 24 24"
              fill="none"
              stroke="var(--tierra-fertil)"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              ><circle cx="12" cy="12" r="10"></circle><line x1="2" y1="12" x2="22" y2="12"
              ></line><path
                d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"
              ></path></svg
            >
          </div>
          <div class="info-content">
            <span class="info-label">Red Actual</span>
            <div class="custom-dropdown-container">
              <button
                type="button"
                class="custom-dropdown-button"
                on:click|preventDefault={toggleDropdown}
              >
                <div class="dropdown-item-content">
                  {@html currentNetworkIcon}
                  <span>{currentNetworkName}</span>
                </div>
                <svg
                  class="chevron"
                  class:open={isDropdownOpen}
                  xmlns="http://www.w3.org/2000/svg"
                  width="16"
                  height="16"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"><polyline points="6 9 12 15 18 9"></polyline></svg
                >
              </button>
              {#if isDropdownOpen}
                <div class="custom-dropdown-menu animate-slide-up">
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0x23a')}
                  >
                    {@html NETWORK_ICONS['0x23a']}
                    <span>Rollux</span>
                  </button>
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0x39')}
                  >
                    {@html NETWORK_ICONS['0x39']}
                    <span>Syscoin NEVM</span>
                  </button>
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0x1')}
                  >
                    {@html NETWORK_ICONS['0x1']}
                    <span>Ethereum Mainnet</span>
                  </button>
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0x89')}
                  >
                    {@html NETWORK_ICONS['0x89']}
                    <span>Polygon Mainnet</span>
                  </button>
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0x1644')}
                  >
                    {@html NETWORK_ICONS['0x1644']}
                    <span>Syscoin NEVM Testnet</span>
                  </button>
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0xdee1')}
                  >
                    {@html NETWORK_ICONS['0xdee1']}
                    <span>Testnet</span>
                  </button>
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0x88bb0')}
                  >
                    {@html NETWORK_ICONS['0x88bb0']}
                    <span>Ethereum Hoodi</span>
                  </button>
                  <button
                    type="button"
                    class="dropdown-option"
                    on:click|preventDefault={() => switchNetwork('0xaa36a7')}
                  >
                    {@html NETWORK_ICONS['0xaa36a7']}
                    <span>Ethereum Sepolia</span>
                  </button>
                </div>
              {/if}
            </div>
          </div>
        </div>

        <div class="info-card">
          <div class="info-icon">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="22"
              height="22"
              viewBox="0 0 24 24"
              fill="none"
              stroke="var(--tierra-fertil)"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              ><circle cx="12" cy="12" r="10"></circle><path
                d="M16 8h-6a2 2 0 1 0 0 4h4a2 2 0 1 1 0 4H8"
              ></path><line x1="12" y1="18" x2="12" y2="22"></line><line
                x1="12"
                y1="2"
                x2="12"
                y2="6"
              ></line></svg
            >
          </div>
          <div class="info-content">
            <span class="info-label">Saldo Actual</span>
            <span class="info-value balance"
              >{balance} <span class="currency">{currencySymbol}</span></span
            >
          </div>
        </div>



        <div class="action-section" style="margin-top: 1.5rem;">
          <button class="disconnect-btn" on:click={disconnectWallet}>
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="18"
              height="18"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              style="margin-right: 6px; vertical-align: text-bottom;"
              ><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path><polyline
                points="16 17 21 12 16 7"
              ></polyline><line x1="21" y1="12" x2="9" y2="12"></line></svg
            >
            Cerrar Sesión
          </button>
        </div>
      </div>
    {/if}

    {#if errorMsg}
      <div class="error-msg animate-slide-up">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="20"
          height="20"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          class="error-icon"
          ><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line
            x1="12"
            y1="16"
            x2="12.01"
            y2="16"
          ></line></svg
        >
        <span>{errorMsg}</span>
      </div>
    {/if}
  </div>
</main>

<style>
  .app-container {
    width: 100%;
    padding: 20px;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  .card {
    background-color: var(--blanco-nube);
    border-radius: 24px;
    padding: 3rem 2rem;
    width: 100%;
    max-width: 420px;
    box-shadow: var(--card-shadow);
    text-align: center;
    position: relative;
    /* overflow: hidden removido para no cortar el dropdown */
  }

  /* Un sutil acento en el borde superior para darle vida */
  .card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 6px;
    background: linear-gradient(90deg, var(--verde-cosecha), var(--naranja-accion));
    border-top-left-radius: 24px;
    border-top-right-radius: 24px;
  }

  .animate-slide-up {
    animation: slideUpFade 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
  }

  .logo-container {
    display: flex;
    justify-content: center;
    margin-bottom: 1.5rem;
  }

  .logo-circle {
    width: 80px;
    height: 80px;
    border-radius: 50%;
    background-color: rgba(46, 125, 50, 0.1);
    display: flex;
    justify-content: center;
    align-items: center;
    color: var(--verde-cosecha);
    animation: pulseSoft 3s infinite ease-in-out;
  }

  .brand-title {
    color: var(--verde-cosecha);
    font-size: 2.2rem;
    font-weight: 700;
    margin-bottom: 0.25rem;
    letter-spacing: -0.5px;
  }

  .subtitle {
    color: var(--tierra-fertil);
    font-size: 1.05rem;
    margin-bottom: 2.5rem;
    font-weight: 400;
  }

  .action-section {
    margin-top: 1rem;
  }

  .connect-btn {
    background-color: var(--naranja-accion);
    color: white;
    border: none;
    border-radius: 14px;
    padding: 1.1rem 1.5rem;
    font-size: 1.15rem;
    font-weight: 600;
    font-family: inherit;
    cursor: pointer;
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 10px;
    transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
    box-shadow: var(--btn-shadow);
  }

  .connect-btn:hover:not(:disabled) {
    background-color: var(--naranja-hover);
    transform: translateY(-3px);
    box-shadow: 0 12px 20px rgba(255, 152, 0, 0.4);
  }

  .connect-btn:active:not(:disabled) {
    transform: translateY(1px);
    box-shadow: 0 4px 8px rgba(255, 152, 0, 0.3);
  }

  .connect-btn:disabled {
    opacity: 0.7;
    cursor: not-allowed;
    transform: none;
    box-shadow: none;
  }

  .disconnect-btn {
    background-color: transparent;
    color: #dc2626;
    border: 2px solid rgba(220, 38, 38, 0.2);
    border-radius: 14px;
    padding: 0.8rem 1.5rem;
    font-size: 1rem;
    font-weight: 600;
    font-family: inherit;
    cursor: pointer;
    width: 100%;
    transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .disconnect-btn:hover {
    background-color: #fef2f2;
    border-color: #dc2626;
    transform: translateY(-2px);
  }

  .disconnect-btn:active {
    transform: translateY(1px);
  }

  .spinner {
    width: 20px;
    height: 20px;
    border: 3px solid rgba(255, 255, 255, 0.3);
    border-top: 3px solid white;
    border-radius: 50%;
    animation: spin 1s linear infinite;
  }

  .dashboard {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-top: 1rem;
  }

  .info-card {
    background-color: white;
    border: 1px solid rgba(141, 110, 99, 0.2);
    border-radius: 16px;
    padding: 1.2rem;
    display: flex;
    align-items: center;
    gap: 1.2rem;
    text-align: left;
    transition:
      transform 0.2s ease,
      box-shadow 0.2s ease;
  }

  .info-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 16px rgba(0, 0, 0, 0.04);
    border-color: rgba(46, 125, 50, 0.3);
  }

  .info-icon {
    width: 48px;
    height: 48px;
    border-radius: 14px;
    background-color: rgba(141, 110, 99, 0.08);
    display: flex;
    justify-content: center;
    align-items: center;
    flex-shrink: 0;
  }

  .info-content {
    display: flex;
    flex-direction: column;
    width: 100%;
  }

  .info-label {
    color: var(--tierra-fertil);
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.8px;
    margin-bottom: 0.3rem;
  }

  .info-value {
    color: #1a1a1a;
    font-weight: 500;
  }

  .custom-dropdown-container {
    position: relative;
    width: 100%;
    z-index: 50;
  }

  .custom-dropdown-button {
    width: 100%;
    padding: 8px 12px;
    border-radius: 8px;
    border: 1px solid rgba(141, 110, 99, 0.2);
    background-color: #f8f9fa;
    font-family: inherit;
    font-size: 0.95rem;
    font-weight: 600;
    color: #333;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: space-between;
    transition: all 0.2s ease;
  }

  .custom-dropdown-button:hover,
  .custom-dropdown-button:focus {
    border-color: var(--verde-cosecha);
    background-color: #fff;
  }

  .dropdown-item-content {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .chevron {
    transition: transform 0.3s ease;
  }
  .chevron.open {
    transform: rotate(180deg);
  }

  .custom-dropdown-menu {
    position: absolute;
    top: calc(100% + 4px);
    left: 0;
    width: 100%;
    background: #ffffff;
    border: 1px solid rgba(141, 110, 99, 0.2);
    border-radius: 8px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
    z-index: 9999;
    overflow: hidden;
  }

  .dropdown-option {
    width: 100%;
    padding: 10px 12px;
    border: none;
    background: none;
    text-align: left;
    font-family: inherit;
    font-size: 0.95rem;
    font-weight: 500;
    color: #333;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: background-color 0.2s ease;
  }

  .dropdown-option:hover {
    background-color: #f0fdf4;
    color: var(--verde-cosecha);
  }

  .info-value.address {
    font-family: 'ui-monospace', 'SFMono-Regular', 'Menlo', 'Monaco', monospace;
    font-size: 0.95rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    background: #f1f3f5;
    padding: 4px 8px;
    border-radius: 6px;
    border: 1px solid #e9ecef;
  }

  .info-value.balance {
    font-size: 1.6rem;
    font-weight: 700;
    color: var(--verde-cosecha);
    display: flex;
    align-items: baseline;
    gap: 6px;
  }

  .currency {
    font-size: 1rem;
    font-weight: 600;
    color: var(--tierra-fertil);
  }

  .error-msg {
    margin-top: 1.5rem;
    background-color: #fef2f2;
    color: #dc2626;
    border: 1px solid #f87171;
    padding: 1rem;
    border-radius: 12px;
    font-size: 0.95rem;
    display: flex;
    align-items: center;
    gap: 10px;
    text-align: left;
  }

  .error-icon {
    flex-shrink: 0;
  }


</style>
