<script>
  // Campos de Login e Cadastro
  let email = '';
  let password = '';
  let confirmPassword = '';
  let recoveryEmail = '';
  
  // Estados visuais
  let showPassword = false;
  let isDarkMode = true;
  
  // Controle de navegação de telas: 'login', 'forgot', 'signup' ou 'dashboard'
  let currentScreen = 'login';

  function handleSignIn() {
    console.log('Tentativa de login com:', email);
    // Após logar, redireciona para a página em branco
    currentScreen = 'dashboard';
  }

  function handleSignUp() {
    if (password !== confirmPassword) {
      alert('As senhas não coincidem!');
      return;
    }
    console.log('Tentativa de cadastro com:', email);
    alert('Conta criada com sucesso! Redirecionando...');
    // Após cadastrar, também entra direto na página em branco
    currentScreen = 'dashboard'; 
  }

  function handleRecovery() {
    console.log('Solicitada recuperação para o email:', recoveryEmail);
    alert('Se o email existir em nossa base, um link de recuperação será enviado!');
    currentScreen = 'login';
  }

  function toggleTheme() {
    isDarkMode = !isDarkMode;
  }

  function handleLogout() {
    // Função opcional caso queira voltar para o login depois
    currentScreen = 'login';
    email = '';
    password = '';
    confirmPassword = '';
  }
</script>

{#if currentScreen === 'dashboard'}
  <main class="dashboard-blank {isDarkMode ? 'dark-blank' : 'light-blank'}">
    <button on:click={handleLogout} class="logout-test-btn">Sair</button>
  </main>
{:else}
  <main class="login-wrapper {isDarkMode ? 'dark-mode' : 'light-mode'}">
    
    <div class="left-panel"></div>

    <div class="right-panel">
      
      <button type="button" on:click={toggleTheme} class="theme-switch">
        <span class="theme-emoji">{isDarkMode ? '🌙' : '☀️'}</span>
        <div class="switch-track {isDarkMode ? 'track-dark' : 'track-light'}">
          <div class="switch-thumb {isDarkMode ? 'thumb-dark' : 'thumb-light'}"></div>
        </div>
      </button>

      {#if currentScreen === 'login'}
        <div class="form-container">
          <div class="form-header">
            <h2>Sign in</h2>
            <p>Welcome back. Enter your credentials to continue.</p>
          </div>

          <form on:submit|preventDefault={handleSignIn} class="login-form">
            <div class="input-group">
              <label for="email">Email</label>
              <input type="email" id="email" bind:value={email} placeholder="you@company.com" required />
            </div>

            <div class="input-group">
              <label for="password">Password</label>
              <div class="password-wrapper">
                <input type={showPassword ? "text" : "password"} id="password" bind:value={password} placeholder="••••••••" required />
                <button type="button" on:click={() => showPassword = !showPassword} class="toggle-visible">
                  {showPassword ? '👁️‍🗨️' : '👁️'}
                </button>
              </div>
              <div class="forgot-wrapper">
                <button type="button" on:click={() => currentScreen = 'forgot'} class="link-btn forgot-link">Forgot password?</button>
              </div>
            </div>

            <button type="submit" class="submit-button">
              <span>➔</span>
              <span>Sign in</span>
            </button>
          </form>

          <div class="signup-redirect">
            <span>Don't have an account?</span>
            <button type="button" on:click={() => currentScreen = 'signup'} class="link-btn inline-link">Sign up</button>
          </div>

          <div class="divider">
            <span class="divider-text">or</span>
          </div>

          <div class="sso-section">
            <span class="sso-title">Enterprise SSO</span>
            <button type="button" class="sso-button">
              <div class="sso-left">
                <span class="lock-icon">🔒</span>
                <span>Sign in with SSO</span>
              </div>
              <div class="sso-badges">
                <span class="badge">SAML</span>
                <span class="badge">OIDC</span>
              </div>
            </button>
          </div>
        </div>

      {:else if currentScreen === 'signup'}
        <div class="form-container">
          <div class="form-header">
            <h2>Create an account</h2>
            <p>Get started with your free account today.</p>
          </div>

          <form on:submit|preventDefault={handleSignUp} class="login-form">
            <div class="input-group">
              <label for="signUpEmail">Email address</label>
              <input type="email" id="signUpEmail" bind:value={email} placeholder="you@company.com" required />
            </div>

            <div class="input-group">
              <label for="signUpPassword">Password</label>
              <input type="password" id="signUpPassword" bind:value={password} placeholder="Minimum 8 characters" required />
            </div>

            <div class="input-group">
              <label for="confirmPassword">Confirm Password</label>
              <input type="password" id="confirmPassword" bind:value={confirmPassword} placeholder="••••••••" required />
            </div>

            <button type="submit" class="submit-button">
              <span>➔</span>
              <span>Get started</span>
            </button>
          </form>

          <div class="signup-redirect">
            <span>Already have an account?</span>
            <button type="button" on:click={() => currentScreen = 'login'} class="link-btn inline-link">Sign in</button>
          </div>
        </div>

      {:else if currentScreen === 'forgot'}
        <div class="form-container">
          <div class="form-header">
            <h2>Forgot Password</h2>
            <p>Enter your email address and we'll send you a link to reset your password.</p>
          </div>

          <form on:submit|preventDefault={handleRecovery} class="login-form">
            <div class="input-group">
              <label for="recoveryEmail">Email address</label>
              <input type="email" id="recoveryEmail" bind:value={recoveryEmail} placeholder="you@company.com" required />
            </div>

            <button type="submit" class="submit-button">
              <span>Send reset link</span>
            </button>

            <div class="back-to-login-wrapper">
              <button type="button" on:click={() => currentScreen = 'login'} class="link-btn back-link">
                ← Back to Sign in
            </button>
          </div>
        </form>
      </div>
    {/if}

  </div>
</main>
{/if}

<style>
  /* CSS Nativo Unificado e Responsivo */
  :global(body) {
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background-color: #0c1017;
  }

  /* Estilos da Página em Branco */
  .dashboard-blank {
    width: 100vw;
    height: 100vh;
    display: flex;
    justify-content: flex-end;
    align-items: flex-end;
    padding: 2rem;
    box-sizing: border-box;
  }
  .dark-blank { background-color: #0c1017; }
  .light-blank { background-color: #f6f8fa; }

  .logout-test-btn {
    padding: 0.5rem 1rem;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    color: inherit;
    border-radius: 4px;
    cursor: pointer;
    font-size: 0.75rem;
  }
  .logout-test-btn:hover {
    background: rgba(255, 255, 255, 0.1);
  }

  /* Estrutura do Login */
  .login-wrapper {
    display: flex;
    height: 100vh;
    width: 100vw;
    overflow: hidden;
    transition: background-color 0.3s, color 0.3s;
  }

  .dark-mode { background-color: #0c1017; color: #e6edf3; }
  .light-mode { background-color: #f6f8fa; color: #24292f; }

  .left-panel {
    display: none;
    flex: 1;
    height: 100vh;
    position: relative;
    background-image: url('/imagembaleia.png');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
  }
  
  @media (min-width: 1024px) {
    .left-panel { display: flex; }
  }

  .right-panel {
    width: 100%;
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
    padding: 2rem;
    box-sizing: border-box;
    flex-shrink: 0;
  }
  @media (min-width: 1024px) {
    .right-panel { width: 450px; }
  }
  .dark-mode .right-panel { background-color: #090d14; border-left: 1px solid rgba(22, 27, 34, 0.6); }
  .light-mode .right-panel { background-color: #ffffff; border-left: 1px solid #d0d7de; }

  /* Switch de Tema */
  .theme-switch {
    position: absolute;
    top: 1.5rem;
    right: 2rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    background: none;
    border: none;
    cursor: pointer;
    opacity: 0.8;
  }
  .theme-emoji { font-size: 0.75rem; }
  .switch-track {
    width: 2rem;
    height: 1rem;
    border-radius: 9999px;
    padding: 2px;
    transition: background-color 0.3s;
    display: flex;
    align-items: center;
  }
  .track-dark { background-color: #2563eb; }
  .track-light { background-color: #cbd5e1; }
  .switch-thumb {
    width: 0.75rem;
    height: 0.75rem;
    background-color: white;
    border-radius: 50%;
    transition: transform 0.3s;
    box-shadow: 0 1px 2px rgba(0,0,0,0.1);
  }
  .thumb-dark { transform: translateX(14px); }
  .thumb-light { transform: translateX(0); }

  /* Formulários */
  .form-container {
    width: 100%;
    max-width: 320px;
    margin: 0 auto;
  }
  
  .form-header {
    text-align: left;
    margin-bottom: 1.5rem;
  }
  .form-header h2 {
    font-size: 1.5rem;
    font-weight: 500;
    margin: 0;
  }
  .dark-mode .form-header h2 { color: #ffffff; }
  .light-mode .form-header h2 { color: #24292f; }
  .form-header p {
    font-size: 0.875rem;
    margin: 0.25rem 0 0 0;
    opacity: 0.8;
    line-height: 1.4;
  }
  .dark-mode .form-header p { color: #8b949e; }
  .light-mode .form-header p { color: #57606a; }

  .login-form {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 0.375rem;
    text-align: left;
  }
  .input-group label { font-size: 0.75rem; }
  .dark-mode .input-group label { color: #c9d1d9; }
  .light-mode .input-group label { color: #24292f; }

  .input-group input {
    width: 100%;
    box-sizing: border-box;
    padding: 0.625rem 0.75rem;
    font-size: 0.875rem;
    border-radius: 6px;
    border: 1px solid;
    outline: none;
    transition: border-color 0.2s;
  }
  .dark-mode .input-group input { background-color: #10141b; border-color: #30363d; color: #ffffff; }
  .light-mode .input-group input { background-color: #f6f8fa; border-color: #d0d7de; color: #24292f; }
  .input-group input:focus { border-color: #2563eb; }

  .password-wrapper { position: relative; width: 100%; }
  .password-wrapper input { padding-right: 2.5rem; }
  
  .toggle-visible {
    position: absolute;
    right: 0.75rem;
    top: 50%;
    transform: translateY(-50%);
    background: none;
    border: none;
    cursor: pointer;
    font-size: 0.875rem;
  }
  .dark-mode .toggle-visible { color: #484f58; }
  .light-mode .toggle-visible { color: #8c959f; }

  /* Links e Redirecionamentos */
  .link-btn {
    background: none;
    border: none;
    padding: 0;
    font-size: 0.75rem;
    color: #2563eb;
    cursor: pointer;
    text-decoration: none;
    font-family: inherit;
  }
  .link-btn:hover { text-decoration: underline; }

  .forgot-wrapper { text-align: right; margin-top: 0.25rem; }
  
  .signup-redirect {
    text-align: left;
    font-size: 0.75rem;
    margin-top: 1rem;
  }
  .dark-mode .signup-redirect { color: #8b949e; }
  .light-mode .signup-redirect { color: #57606a; }
  .inline-link {
    margin-left: 0.25rem;
    font-weight: 500;
  }

  .back-to-login-wrapper {
    text-align: center;
    margin-top: 0.5rem;
  }
  .back-link { font-size: 0.875rem; }
  .dark-mode .back-link { color: #8b949e; }
  .light-mode .back-link { color: #57606a; }
  .back-link:hover { color: #2563eb; }

  .submit-button {
    width: 100%;
    background-color: #2563eb;
    color: white;
    border: none;
    padding: 0.625rem;
    font-size: 0.875rem;
    font-weight: 500;
    border-radius: 6px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    transition: background-color 0.2s;
  }
  .submit-button:hover { background-color: #1d4ed8; }

  /* Divisor */
  .divider {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 1.25rem 0;
  }
  .divider::before {
    content: "";
    position: absolute;
    width: 100%;
    height: 1px;
    top: 50%;
    z-index: 1;
  }
  .dark-mode .divider::before { background-color: rgba(33, 38, 45, 0.6); }
  .light-mode .divider::before { background-color: #d0d7de; }
  
  .divider-text {
    position: relative;
    z-index: 2;
    padding: 0 0.75rem;
    font-size: 0.75rem;
    font-family: monospace;
  }
  .dark-mode .divider-text { background-color: #090d14; color: #484f58; }
  .light-mode .divider-text { background-color: #ffffff; color: #8c959f; }

  /* SSO Section */
  .sso-section {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    text-align: left;
  }
  .sso-title {
    font-size: 10px;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }
  .dark-mode .sso-title { color: #484f58; }
  .light-mode .sso-title { color: #8c959f; }

  .sso-button {
    width: 100%;
    border: 1px solid;
    padding: 0.625rem 0.75rem;
    border-radius: 6px;
    font-size: 0.75rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    cursor: pointer;
    transition: background-color 0.2s;
  }
  .dark-mode .sso-button { background-color: #0d1117; border-color: #30363d; color: #c9d1d9; }
  .light-mode .sso-button { background-color: #f6f8fa; border-color: #d0d7de; color: #24292f; }
  .dark-mode .sso-button:hover { background-color: #161b22; }
  .light-mode .sso-button:hover { background-color: #eaeef2; }

  .sso-left { display: flex; align-items: center; gap: 0.5rem; }
  .sso-badges { display: flex; gap: 0.25rem; }
  .badge {
    font-size: 9px;
    font-family: monospace;
    padding: 1px 4px;
    border-radius: 3px;
    border: 1px solid;
  }
  .dark-mode .badge { background-color: #161b22; color: #8b949e; border-color: #30363d; }
  .light-mode .badge { background-color: #eaeef2; color: #57606a; border-color: #d0d7de; }
</style>