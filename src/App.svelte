<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import { BrowserProvider, formatEther } from 'ethers';

  let account = '';
  let balance = '';
  let isConnecting = false;
  let errorMsg = '';
  let networkName = '';
  let currencySymbol = '';
  let currentChainHex = '';

  async function refreshData() {
    if (!account) return;
    try {
      const ethProvider = (window as any)['ethereum'];
      if (!ethProvider)
        throw new Error(
          'No se detectó una billetera compatible. Por favor instala tu Wallet (ej. MetaMask).',
        );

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
        errorMsg = `Estás en una red no soportada. Por favor cambia la red usando el menú de abajo o en tu Wallet.`;
        // Ya no forzamos el cambio automático aquí para evitar la ventana molesta
      }

      const rawBalance = await provider.getBalance(account);
      balance = parseFloat(formatEther(rawBalance)).toFixed(4);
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
        throw new Error(
          'No se detectó una billetera compatible. Por favor instala tu Wallet (ej. MetaMask).',
        );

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
          'Tu Wallet está bloqueada o necesita autorización. Abre la extensión en tu navegador, desbloquéala y vuelve a intentar.';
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
    unknown: `<svg viewBox="0 0 24 24" width="20" height="20" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="12" fill="#999"/><circle cx="12" cy="12" r="6" fill="#fff"/></svg>`,
  };

  $: currentNetworkName =
    currentChainHex === '0xaa36a7'
      ? 'Ethereum Sepolia'
      : currentChainHex === '0x88bb0'
        ? 'Ethereum Hoodi'
        : currentChainHex === '0x39'
          ? 'Syscoin NEVM'
          : currentChainHex === '0x1644'
            ? 'Syscoin NEVM Testnet'
            : currentChainHex === '0x23a'
              ? 'Rollux'
              : currentChainHex === '0x1'
                ? 'Ethereum Mainnet'
                : currentChainHex === '0x89'
                  ? 'Polygon Mainnet'
                  : currentChainHex === '0xdee1'
                    ? 'Testnet'
                    : 'Red Desconocida';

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
    } catch (switchError: any) {
      console.error(switchError);
      if (switchError.code === 4902) {
        errorMsg = 'Esta red no está en tu Wallet. Por favor, añádela primero.';
      } else {
        errorMsg = 'No se pudo cambiar de red. Verifica tu Wallet.';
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

<div class="radial-glow"></div>
<div class="retro-grid-container">
  <div class="retro-grid-plane">
    <div class="retro-grid-lines"></div>
  </div>
  <div class="retro-grid-fade"></div>
</div>

<main class="app-container">
  <div class="card glass-card animate-slide-up">
    <div class="brand-header">
      <div class="logo-container">
        <div class="logo-circle">
          <svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/>
          </svg>
        </div>
      </div>
      <h1 class="brand-title gradient-text">Conexión con la Wallet</h1>
      <p class="subtitle">Conecta tu cuenta de forma segura a la red descentralizada.</p>
    </div>

    {#if !account}
      <div class="action-section">
        <span style="position: relative; display: inline-block; overflow: hidden; border-radius: 9999px; padding: 1.5px; width: 100%;">
          <span style="position: absolute; inset: -1000%; animation: spin 2s linear infinite; background: conic-gradient(from 90deg at 50% 50%, #E2CBFF 0%, #393BB2 50%, #E2CBFF 100%); z-index: 0;"></span>
          <div style="position: relative; display: inline-flex; height: 100%; width: 100%; align-items: center; justify-content: center; border-radius: 9999px; background-color: #09090b; z-index: 1;">
            <button class="connect-btn" on:click={connectWallet} disabled={isConnecting} style="background: linear-gradient(to top right, rgba(255,255,255,0.05), rgba(192,132,252,0.15), transparent); color: white; border: none; padding: 1.1rem 1.5rem; width: 100%; cursor: pointer; border-radius: 9999px; display: flex; justify-content: center; align-items: center; gap: 10px; font-weight: 600; font-family: inherit;">
              {#if isConnecting}
                <span class="spinner"></span> Conectando...
              {:else}
                <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M20 12V8H6a2 2 0 0 1-2-2c0-1.1.9-2 2-2h12v4"></path>
                  <path d="M4 6v12c0 1.1.9 2 2 2h14v-4"></path>
                  <path d="M18 12a2 2 0 0 0-2 2c0 1.1.9 2 2 2h4v-4h-4z"></path>
                </svg>
                Conectar Wallet
              {/if}
            </button>
          </div>
        </span>
      </div>
    {:else}
      <div class="dashboard animate-slide-up">
        <!-- Dirección Pública -->
        <div class="info-card">
          <div class="info-icon">
            <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
              <circle cx="12" cy="7" r="4"></circle>
            </svg>
          </div>
          <div class="info-content">
            <span class="info-label">Dirección Pública</span>
            <span class="info-value address">{account}</span>
          </div>
        </div>

        <!-- Selector de Red -->
        <div class="info-card" style="padding: 0.8rem 1.2rem;">
          <div class="info-icon" style="background-color: transparent;">
            {@html currentNetworkIcon}
          </div>
          <div class="info-content" style="position: relative;">
            <span class="info-label">Red Actual</span>
            <div class="custom-dropdown-container">
              <button type="button" class="custom-dropdown-button" on:click={toggleDropdown}>
                <div class="dropdown-item-content">
                  <span>{currentNetworkName}</span>
                </div>
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="chevron {isDropdownOpen ? 'open' : ''}">
                  <polyline points="6 9 12 15 18 9"></polyline>
                </svg>
              </button>
              {#if isDropdownOpen}
                <div class="custom-dropdown-menu">
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0x23a')}>
                    {@html NETWORK_ICONS['0x23a']}
                    <span>Rollux</span>
                  </button>
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0x39')}>
                    {@html NETWORK_ICONS['0x39']}
                    <span>Syscoin NEVM</span>
                  </button>
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0x1')}>
                    {@html NETWORK_ICONS['0x1']}
                    <span>Ethereum Mainnet</span>
                  </button>
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0x89')}>
                    {@html NETWORK_ICONS['0x89']}
                    <span>Polygon Mainnet</span>
                  </button>
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0x1644')}>
                    {@html NETWORK_ICONS['0x1644']}
                    <span>Syscoin NEVM Testnet</span>
                  </button>
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0xdee1')}>
                    {@html NETWORK_ICONS['0xdee1']}
                    <span>Testnet</span>
                  </button>
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0x88bb0')}>
                    {@html NETWORK_ICONS['0x88bb0']}
                    <span>Ethereum Hoodi</span>
                  </button>
                  <button type="button" class="dropdown-option" on:click|preventDefault={() => switchNetwork('0xaa36a7')}>
                    {@html NETWORK_ICONS['0xaa36a7']}
                    <span>Ethereum Sepolia</span>
                  </button>
                </div>
              {/if}
            </div>
          </div>
        </div>

        <!-- Saldo -->
        <div class="info-card">
          <div class="info-icon" style="color: #4ade80;">
            <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="10"></circle>
              <path d="M16 8h-6a2 2 0 1 0 0 4h4a2 2 0 1 1 0 4H8"></path>
              <line x1="12" y1="18" x2="12" y2="22"></line>
              <line x1="12" y1="2" x2="12" y2="6"></line>
            </svg>
          </div>
          <div class="info-content">
            <span class="info-label">Saldo Actual</span>
            <span class="info-value balance" style="color: #4ade80;">{balance} <span class="currency">{currencySymbol}</span></span>
          </div>
        </div>

        <div class="action-section" style="margin-top: 1.5rem;">
          <button class="disconnect-btn" on:click={disconnectWallet}>
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="margin-right: 6px; vertical-align: text-bottom;">
              <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path>
              <polyline points="16 17 21 12 16 7"></polyline>
              <line x1="21" y1="12" x2="9" y2="12"></line>
            </svg>
            Cerrar Sesión
          </button>
        </div>
      </div>
    {/if}

    {#if errorMsg}
      <div class="error-msg animate-slide-up">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="error-icon">
          <circle cx="12" cy="12" r="10"></circle>
          <line x1="12" y1="8" x2="12" y2="12"></line>
          <line x1="12" y1="16" x2="12.01" y2="16"></line>
        </svg>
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
    position: relative;
    z-index: 10;
  }

  .card {
    min-width: 480px;
    background: rgba(15, 15, 17, 0.6);
    backdrop-filter: blur(24px);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 24px;
    padding: 2.5rem 2rem;
    width: 100%;
    max-width: 480px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
    text-align: center;
    position: relative;
  }

  .card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, rgba(147, 51, 234, 0), rgba(147, 51, 234, 0.5), rgba(147, 51, 234, 0));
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
    background-color: rgba(147, 51, 234, 0.1);
    display: flex;
    justify-content: center;
    align-items: center;
    color: #e9d5ff;
  }

  .brand-title {
    font-size: 2.1rem;
    font-weight: 700;
    margin-bottom: 0.25rem;
    letter-spacing: -0.5px;
    background: linear-gradient(to right, #e9d5ff, #f9a8d4);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .subtitle {
    color: #a1a1aa;
    font-size: 1.05rem;
    margin-bottom: 2.5rem;
    font-weight: 400;
  }

  .action-section {
    margin-top: 1rem;
  }

  .disconnect-btn {
    background-color: transparent;
    color: #f87171;
    border: 1px solid rgba(248, 113, 113, 0.2);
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
    background-color: rgba(248, 113, 113, 0.1);
    border-color: #f87171;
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
    background-color: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 16px;
    padding: 1.2rem;
    display: flex;
    align-items: center;
    gap: 1.2rem;
    text-align: left;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }

  .info-icon {
    width: 48px;
    height: 48px;
    border-radius: 14px;
    background-color: rgba(255, 255, 255, 0.05);
    display: flex;
    justify-content: center;
    align-items: center;
    flex-shrink: 0;
    color: white;
  }

  .info-content {
    display: flex;
    flex-direction: column;
    width: 100%;
    min-width: 0;
  }

  .info-label {
    color: #a1a1aa;
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.8px;
    margin-bottom: 0.3rem;
  }

  .info-value {
    color: white;
    font-weight: 500;
  }

  .info-value.address {
    display: block;
    width: 100%;
    font-family: 'ui-monospace', 'SFMono-Regular', 'Menlo', 'Monaco', monospace;
    font-size: 0.95rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    background: rgba(0,0,0,0.4);
    padding: 4px 8px;
    border-radius: 6px;
    border: 1px solid rgba(255,255,255,0.1);
  }

  .info-value.balance {
    font-size: 1.6rem;
    font-weight: 700;
    display: flex;
    align-items: baseline;
    gap: 6px;
  }

  .currency {
    font-size: 1rem;
    font-weight: 600;
    color: #a1a1aa;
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
    border: 1px solid rgba(255,255,255,0.1);
    background-color: rgba(0,0,0,0.4);
    font-family: inherit;
    font-size: 0.95rem;
    font-weight: 600;
    color: white;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: space-between;
    transition: all 0.2s ease;
  }

  .custom-dropdown-button:hover {
    border-color: rgba(147,51,234,0.5);
    background-color: rgba(255,255,255,0.05);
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
    background: #18181b;
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 8px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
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
    color: #e4e4e7;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: background-color 0.2s ease;
  }

  .dropdown-option:hover {
    background-color: rgba(255,255,255,0.05);
    color: white;
  }

  .error-msg {
    margin-top: 1.5rem;
    background-color: rgba(239, 68, 68, 0.1);
    color: #fca5a5;
    border: 1px solid rgba(239, 68, 68, 0.2);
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


