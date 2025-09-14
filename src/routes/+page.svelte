<script>
  import { webTechnologies } from "../js/web-technologies";
  import { page } from "$app/stores";
  import { onMount } from "svelte";

  let selectedTechnology = webTechnologies[0];
  let sidebarOpen = false;
  let currentView = "explorer";

  let technologies = [...webTechnologies];
  let filteredTechnologies = [...technologies];

  let filters = {
    yearMin: "",
    yearMax: "",
    enterpriseAdoption: "all"
  };

  let sortOption = "name-asc";
  let searchTerm = "";

  let newTech = {
    name: "",
    type: "",
    description: "",
    users: "",
    yearCreated: "",
    enterpriseAdoption: false,
    features: [""]
  };

  let formErrors = {};

  function selectTechnology(technology) {
    selectedTechnology = technology;
    sidebarOpen = false;
    currentView = "explorer";
  }

  function toggleSidebar() {
    sidebarOpen = !sidebarOpen;
  }

  function setView(view) {
    currentView = view;
    sidebarOpen = false;
  }

  function applyFiltersAndSort() {
    let filtered = [...technologies];

    if (searchTerm.trim()) {
      const search = searchTerm.toLowerCase();
      filtered = filtered.filter(
        (tech) =>
          tech.name.toLowerCase().includes(search) ||
          tech.type.toLowerCase().includes(search) ||
          tech.description.toLowerCase().includes(search)
      );
    }

    if (filters.yearMin && filters.yearMax) {
      const minYear = parseInt(filters.yearMin);
      const maxYear = parseInt(filters.yearMax);
      filtered = filtered.filter(
        (tech) => tech.yearCreated >= minYear && tech.yearCreated <= maxYear
      );
    }

    if (filters.enterpriseAdoption !== "all") {
      const isEnterprise = filters.enterpriseAdoption === "true";
      filtered = filtered.filter((tech) => tech.enterpriseAdoption === isEnterprise);
    }

    const [field, direction] = sortOption.split("-");

    filtered.sort((a, b) => {
      let valueA, valueB;

      switch (field) {
        case "name":
          valueA = a.name.toLowerCase();
          valueB = b.name.toLowerCase();
          break;
        case "year":
          valueA = a.yearCreated;
          valueB = b.yearCreated;
          break;
        case "users":
          valueA = a.users || 0;
          valueB = b.users || 0;
          break;
      }

      if (direction === "asc") {
        return valueA > valueB ? 1 : -1;
      } else {
        return valueA < valueB ? 1 : -1;
      }
    });

    filteredTechnologies = [...filtered];
  }

  function resetFilters() {
    filters = {
      yearMin: "",
      yearMax: "",
      enterpriseAdoption: "all"
    };
    sortOption = "name-asc";
    searchTerm = "";
    applyFiltersAndSort();
  }

  function addFeature() {
    if (newTech.features.length < 10) {
      newTech.features = [...newTech.features, ""];
    }
  }

  function removeFeature(index) {
    if (newTech.features.length > 1) {
      newTech.features = newTech.features.filter((_, i) => i !== index);
    }
  }

  function validateForm() {
    formErrors = {};

    if (!newTech.name || newTech.name.length < 2) {
      formErrors.name = "Name must be at least 2 characters";
    }

    if (!newTech.type || newTech.type.length < 2) {
      formErrors.type = "Type must be at least 2 characters";
    }

    if (!newTech.description || newTech.description.length < 30) {
      formErrors.description = "Description must be at least 30 characters";
    }

    const users = parseInt(newTech.users);
    if (!newTech.users || isNaN(users) || users < 0) {
      formErrors.users = "Users must be a positive number";
    }

    const year = parseInt(newTech.yearCreated);
    if (!newTech.yearCreated || isNaN(year) || year < 1900 || year > 2050) {
      formErrors.yearCreated = "Year must be between 1900 and 2050";
    }

    const validFeatures = newTech.features.filter((f) => f.trim().length >= 2);
    if (validFeatures.length < 1) {
      formErrors.features = "At least 1 feature with 2+ characters required";
    }

    newTech.features.forEach((feature, index) => {
      if (feature.trim() && feature.trim().length < 2) {
        formErrors[`feature${index}`] = "Feature must be at least 2 characters";
      }
    });

    return Object.keys(formErrors).length === 0;
  }

  function submitForm() {
    if (validateForm()) {
      const newId = Math.max(...technologies.map((t) => t.id || 0)) + 1;
      const validFeatures = newTech.features.filter((f) => f.trim().length >= 2);

      const techToAdd = {
        id: newId,
        name: newTech.name,
        type: newTech.type,
        description: newTech.description,
        users: parseInt(newTech.users),
        yearCreated: parseInt(newTech.yearCreated),
        enterpriseAdoption: newTech.enterpriseAdoption,
        features: validFeatures
      };

      technologies = [...technologies, techToAdd];
      applyFiltersAndSort();

      newTech = {
        name: "",
        type: "",
        description: "",
        users: "",
        yearCreated: "",
        enterpriseAdoption: false,
        features: [""]
      };
      formErrors = {};

      alert("Technology added successfully!");
    }
  }

  $: if (searchTerm !== undefined || filters || sortOption) {
    applyFiltersAndSort();
  }

  onMount(() => {
    applyFiltersAndSort();
  });
</script>

<div class="app-container">
  <div class="header">
    <button class="mobile-menu-btn" on:click={toggleSidebar}>
      <span class="hamburger"></span>
      <span class="hamburger"></span>
      <span class="hamburger"></span>
    </button>
    <div class="header-content">
      <h1>Web Technologies Explorer</h1>
      <p>Explore the wonders of web technologies!</p>
    </div>
  </div>

  <div class="main-layout">
    <div class="sidebar" class:open={sidebarOpen}>
      <div class="sidebar-nav">
        <button
          class="nav-btn"
          class:active={currentView === "explorer"}
          on:click={() => setView("explorer")}
        >
          Technology Explorer
        </button>
        <button
          class="nav-btn"
          class:active={currentView === "add"}
          on:click={() => setView("add")}
        >
          Add Technology
        </button>
      </div>

      {#if currentView === "explorer"}
        <div class="search">
          <input type="text" placeholder="⌕ search technologies..." bind:value={searchTerm} />
        </div>

        <!-- Filter Controls -->
        <div class="filter-controls">
          <div class="filter-section">
            <label>Sort by:</label>
            <select bind:value={sortOption} class="filter-select">
              <option value="name-asc">Name (A-Z)</option>
              <option value="name-desc">Name (Z-A)</option>
              <option value="year-asc">Year (Oldest)</option>
              <option value="year-desc">Year (Newest)</option>
              <option value="users-asc">Users (Low-High)</option>
              <option value="users-desc">Users (High-Low)</option>
            </select>
          </div>

          <div class="filter-section">
            <label>Year Range:</label>
            <div class="year-inputs">
              <input
                type="number"
                placeholder="Min"
                bind:value={filters.yearMin}
                min="1900"
                max="2050"
                class="year-input"
              />
              <input
                type="number"
                placeholder="Max"
                bind:value={filters.yearMax}
                min="1900"
                max="2050"
                class="year-input"
              />
            </div>
          </div>

          <div class="filter-section">
            <label for="enterprise-select">Enterprise:</label>
            <select
              id="enterprise-select"
              bind:value={filters.enterpriseAdoption}
              class="filter-select"
            >
              <option value="all">All</option>
              <option value="true">Yes</option>
              <option value="false">No</option>
            </select>
          </div>

          <button class="reset-btn" on:click={resetFilters}>Reset</button>
        </div>

        <div class="results-count">
          Showing {filteredTechnologies.length} of {technologies.length} technologies
        </div>

        <div class="sidebar-content">
          {#each filteredTechnologies as webTechnology}
            <div class="sidebar-buttons-frame">
              <button
                class="sidebar-buttons"
                class:selected={selectedTechnology?.id === webTechnology.id}
                on:click={() => selectTechnology(webTechnology)}
              >
                <h3>{webTechnology.name}</h3>
                <p>{webTechnology.type}</p>
                <span>{webTechnology.yearCreated}</span>
              </button>
            </div>
          {/each}
        </div>
      {/if}
    </div>

    {#if sidebarOpen}
      <button
        type="button"
        class="sidebar-overlay"
        aria-label="Close sidebar"
        on:click={toggleSidebar}
      ></button>
    {/if}

    <main class="main-content">
      {#if currentView === "explorer"}
        {#if selectedTechnology}
          <div class="technology-details">
            <h2>{selectedTechnology.name}</h2>
            <div class="tech-info">
              <p class="tech-type"><strong>Type:</strong> {selectedTechnology.type}</p>
              <p class="tech-year">
                <strong>Year Created:</strong>
                {selectedTechnology.yearCreated}
              </p>
              <p class="tech-users">
                <strong>Users:</strong>
                {selectedTechnology.users?.toLocaleString()}
              </p>
              <p class="tech-adoption">
                <strong>Enterprise Adoption:</strong>
                {selectedTechnology.enterpriseAdoption}
              </p>
            </div>

            <div class="description">
              <h3>Description</h3>
              <p>{selectedTechnology.description}</p>
            </div>

            {#if selectedTechnology.features && selectedTechnology.features.length > 0}
              <div class="features">
                <h3>Key Features</h3>
                <ul>
                  {#each selectedTechnology.features as feature}
                    <li>{feature}</li>
                  {/each}
                </ul>
              </div>
            {/if}
          </div>
        {:else}
          <div class="placeholder">
            <h2>Welcome to Web Technologies Explorer</h2>
            <p>Select a technology from the sidebar to view its details.</p>
          </div>
        {/if}
      {:else if currentView === "add"}
        <div class="form-panel">
          <h2>Add New Technology</h2>

          <form on:submit|preventDefault={submitForm}>
            <div class="form-group">
              <label for="name">Name *</label>
              <input
                id="name"
                type="text"
                bind:value={newTech.name}
                class:error={formErrors.name}
                required
                minlength="2"
              />
              {#if formErrors.name}<span class="error-msg">{formErrors.name}</span>{/if}
            </div>

            <div class="form-group">
              <label for="type">Type *</label>
              <input
                id="type"
                type="text"
                bind:value={newTech.type}
                class:error={formErrors.type}
                required
                minlength="2"
              />
              {#if formErrors.type}<span class="error-msg">{formErrors.type}</span>{/if}
            </div>

            <div class="form-group">
              <label for="description">Description *</label>
              <textarea
                id="description"
                bind:value={newTech.description}
                class:error={formErrors.description}
                required
                minlength="30"
                rows="4"
              ></textarea>
              {#if formErrors.description}<span class="error-msg">{formErrors.description}</span
                >{/if}
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="users">Users *</label>
                <input
                  id="users"
                  type="number"
                  bind:value={newTech.users}
                  class:error={formErrors.users}
                  required
                  min="0"
                />
                {#if formErrors.users}<span class="error-msg">{formErrors.users}</span>{/if}
              </div>

              <div class="form-group">
                <label for="year">Year Created *</label>
                <input
                  id="year"
                  type="number"
                  bind:value={newTech.yearCreated}
                  class:error={formErrors.yearCreated}
                  required
                  min="1900"
                  max="2050"
                />
                {#if formErrors.yearCreated}<span class="error-msg">{formErrors.yearCreated}</span
                  >{/if}
              </div>
            </div>

            <div class="form-group">
              <label>
                <input type="checkbox" bind:checked={newTech.enterpriseAdoption} />
                Enterprise Adoption
              </label>
            </div>

            <div class="form-group">
              <label for="feature-0">Features * (at least 1 required)</label>
              {#each newTech.features as feature, index}
                <div class="feature-input">
                  <input
                    id={"feature-" + index}
                    type="text"
                    bind:value={newTech.features[index]}
                    class:error={formErrors[`feature${index}`]}
                    placeholder="Enter feature..."
                    minlength="2"
                  />
                  {#if newTech.features.length > 1}
                    <button type="button" on:click={() => removeFeature(index)}>Remove</button>
                  {/if}
                  {#if formErrors[`feature${index}`]}<span class="error-msg"
                      >{formErrors[`feature${index}`]}</span
                    >{/if}
                </div>
              {/each}
              {#if newTech.features.length < 10}
                <button type="button" on:click={addFeature}>Add Feature</button>
              {/if}
              {#if formErrors.features}<span class="error-msg">{formErrors.features}</span>{/if}
            </div>

            <div class="form-actions">
              <button type="submit">Add Technology</button>
            </div>
          </form>
        </div>
      {/if}
    </main>
  </div>

  <footer>
    <p>Written and styled by Ryan Martin</p>
  </footer>
</div>

<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  .app-container {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
  }

  .header {
    display: flex;
    align-items: center;
    gap: 15px;
    padding: 20px;
    border-bottom: 0.5px solid #e3e3e3;
    background-color: #d7f0f4;
    flex-shrink: 0;
    z-index: 100;
    position: relative;
  }

  .header-content {
    display: flex;
    flex-direction: column;
    flex: 1;
  }

  .mobile-menu-btn {
    display: none;
    flex-direction: column;
    background: none;
    border: none;
    cursor: pointer;
    padding: 5px;
    flex-shrink: 0;
  }

  .hamburger {
    width: 20px;
    height: 2px;
    background-color: #333;
    margin: 2px 0;
    transition: 0.3s;
  }

  .header h1 {
    font-size: clamp(18px, 4vw, 24px);
    margin: 0;
  }

  .header p {
    font-size: clamp(12px, 2.5vw, 14px);
    margin: 5px 0 0 0;
    color: #666;
  }

  .main-layout {
    display: flex;
    flex: 1;
    position: relative;
  }

  .sidebar {
    display: flex;
    flex-direction: column;
    width: 280px;
    height: 100%;
    background-color: #e5f2f4;
    border-right: 0.5px solid #e3e3e3;
    flex-shrink: 0;
    transition: transform 0.3s ease;
  }

  .sidebar-nav {
    padding: 20px 20px 0 20px;
    border-bottom: 1px solid #e3e3e3;
    flex-shrink: 0;
  }

  .nav-btn {
    width: 100%;
    padding: 10px;
    margin-bottom: 8px;
    background-color: transparent;
    border: 1px solid #ccc;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    transition: all 0.2s;
  }

  .nav-btn:hover {
    background-color: rgba(95, 191, 255, 0.1);
  }

  .nav-btn.active {
    background-color: #5fbfff;
    color: white;
    border-color: #5fbfff;
  }

  .search {
    padding: 20px 20px 10px 20px;
    flex-shrink: 0;
  }

  .search input {
    width: 100%;
    padding: 8px 12px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;
  }

  .filter-controls {
    padding: 0 20px 10px 20px;
    border-bottom: 1px solid #e3e3e3;
    flex-shrink: 0;
  }

  .filter-section {
    margin-bottom: 12px;
  }

  .filter-section label {
    display: block;
    font-size: 12px;
    font-weight: bold;
    color: #555;
    margin-bottom: 4px;
  }

  .filter-select {
    width: 100%;
    padding: 6px 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 12px;
    background-color: white;
  }

  .year-inputs {
    display: flex;
    gap: 8px;
  }

  .year-input {
    flex: 1;
    padding: 6px 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 12px;
  }

  .reset-btn {
    width: 100%;
    padding: 6px 12px;
    background-color: #666;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
    margin-top: 8px;
  }

  .reset-btn:hover {
    background-color: #555;
  }

  .results-count {
    padding: 8px 20px;
    font-size: 11px;
    color: #666;
    background-color: rgba(95, 191, 255, 0.1);
    border-bottom: 1px solid #e3e3e3;
    flex-shrink: 0;
  }

  .sidebar-content {
    flex: 1;
    padding: 0 20px 20px 20px;
    overflow-y: auto;
    max-height: calc(100vh - 280px);
  }

  .sidebar-overlay {
    display: none;
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    z-index: 98;
  }

  .sidebar-buttons {
    width: 100%;
    border: none;
    text-align: left;
    padding: 12px;
    background-color: transparent;
    transition: background-color 0.2s;
  }

  .sidebar-buttons:hover {
    background-color: rgba(0, 122, 204, 0.1);
  }

  .sidebar-buttons.selected {
    background-color: #5fbfff;
    color: white;
  }

  .sidebar-buttons h3 {
    font-size: 16px;
    margin-bottom: 4px;
  }

  .sidebar-buttons p {
    font-size: 12px;
    color: #666;
    margin-bottom: 2px;
  }

  .sidebar-buttons.selected p,
  .sidebar-buttons.selected span {
    color: #fff;
  }

  .sidebar-buttons span {
    font-size: 11px;
    color: #888;
  }

  .sidebar-buttons-frame {
    margin: 8px 0;
    border-radius: 6px;
    border: 1px solid #e3e3e3;
    cursor: pointer;
    overflow: hidden;
  }

  .main-content {
    flex: 1;
    padding: 30px;
    background-color: #fafafa;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
  }

  .technology-details {
    max-width: 100%;
    flex: 1;
  }

  .technology-details h2 {
    font-size: clamp(24px, 5vw, 32px);
    margin-bottom: 20px;
    color: #333;
  }

  .tech-info {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
    margin-bottom: 30px;
    padding: 20px;
    background-color: white;
    border-radius: 8px;
    border: 1px solid #e3e3e3;
  }

  .tech-info p {
    font-size: clamp(12px, 2.5vw, 14px);
  }

  .description {
    margin-bottom: 30px;
  }

  .description h3 {
    font-size: clamp(18px, 4vw, 20px);
    margin-bottom: 15px;
    color: #333;
  }

  .description p {
    line-height: 1.6;
    color: #555;
    background-color: white;
    padding: 20px;
    border-radius: 8px;
    border: 1px solid #e3e3e3;
    font-size: clamp(14px, 2.5vw, 16px);
  }

  .features h3 {
    font-size: clamp(18px, 4vw, 20px);
    margin-bottom: 15px;
    color: #333;
  }

  .features ul {
    background-color: white;
    padding: 20px;
    border-radius: 8px;
    border: 1px solid #e3e3e3;
    list-style-position: inside;
  }

  .features li {
    margin-bottom: 8px;
    color: #555;
    line-height: 1.5;
    font-size: clamp(14px, 2.5vw, 16px);
  }

  .placeholder {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    flex: 1;
    text-align: center;
    padding: 60px 20px;
    color: #666;
  }

  .placeholder h2 {
    font-size: clamp(24px, 5vw, 28px);
    margin-bottom: 15px;
  }

  .placeholder p {
    font-size: clamp(14px, 3vw, 16px);
  }

  .form-panel {
    max-width: 800px;
    width: 100%;
  }

  .form-panel h2 {
    font-size: 28px;
    margin-bottom: 30px;
    color: #333;
  }

  .form-group {
    margin-bottom: 20px;
  }

  .form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }

  .form-group label {
    display: block;
    font-weight: bold;
    margin-bottom: 5px;
    color: #333;
  }

  .form-group input,
  .form-group textarea {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;
    font-family: inherit;
  }

  .form-group input:focus,
  .form-group textarea:focus {
    outline: none;
    border-color: #5fbfff;
  }

  .form-group input.error,
  .form-group textarea.error {
    border-color: #ff4444;
  }

  .error-msg {
    color: #ff4444;
    font-size: 12px;
    margin-top: 5px;
    display: block;
  }

  .feature-input {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 10px;
  }

  .feature-input input {
    flex: 1;
  }

  .feature-input button {
    padding: 8px 12px;
    background-color: #ff4444;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
  }

  .form-actions {
    margin-top: 30px;
  }

  .form-actions button {
    padding: 12px 30px;
    background-color: #5fbfff;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
    font-weight: bold;
  }

  .form-actions button:hover {
    background-color: #4fa8d9;
  }

  footer {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 15px;
    border-top: 0.5px solid #e3e3e3;
    background-color: #d7f0f4;
    font-size: clamp(12px, 2.5vw, 14px);
    flex-shrink: 0;
  }

  @media (max-width: 1024px) {
    .sidebar {
      width: 250px;
    }

    .tech-info {
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 10px;
      padding: 15px;
    }

    .form-row {
      grid-template-columns: 1fr;
    }
  }

  @media (max-width: 768px) {
    .mobile-menu-btn {
      display: flex;
    }

    .header {
      padding: 15px;
    }

    .sidebar {
      position: absolute;
      top: 0;
      left: 0;
      height: 100%;
      transform: translateX(-100%);
      width: 300px;
      z-index: 99;
    }

    .sidebar.open {
      transform: translateX(0);
    }

    .sidebar-overlay {
      display: block;
    }

    .main-content {
      padding: 15px;
    }

    .tech-info {
      grid-template-columns: 1fr;
      gap: 10px;
      padding: 15px;
    }

    .description p,
    .features ul {
      padding: 15px;
    }

    .year-inputs {
      flex-direction: column;
      gap: 6px;
    }
  }

  @media (max-width: 480px) {
    .header {
      padding: 10px;
    }

    .sidebar {
      width: 100%;
    }

    .main-content {
      padding: 10px;
    }

    .tech-info,
    .description p,
    .features ul {
      padding: 10px;
    }

    .sidebar-buttons {
      padding: 10px;
    }

    .search input,
    .form-group input,
    .form-group textarea {
      font-size: 16px;
    }
  }
</style>
