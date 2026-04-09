<script>
    import { writable } from 'svelte/store';
    export let estimatedCost = writable(0);

    let calculatorType = 'assessment'; // calculate assessment or consultation

    let mainSquareFootage = 1000;
    let hasBasement = false;
    let basementSquareFootage = 500;
    let fuelType = 'electric'; // electric or gas

    let consultationMinutes = 120;

    function handleFormSubmission() {
        if (calculatorType === 'assessment') {
            const totalSquareFootage = mainSquareFootage + (hasBasement ? basementSquareFootage : 0);


            // Homes up to 2,000 square feet: $600 (electric)
            // Homes up to 2,000 square feet: $700 (gas)
            const basePrice = fuelType === 'gas' ? 700 : 600;
            let cost = basePrice;

            if (totalSquareFootage > 2000) {
                cost += (totalSquareFootage - 2000) * 0.10;
            }
            estimatedCost.set(cost); // Update the store
        }
        else {
            // 250 for 2 hours, with an additional $25 per 15 minutes
            const baseFee = 250;
            const baseMinutes = 120;
            const extraMinutes = Math.max(0, consultationMinutes - baseMinutes);
            const extra15MinBlocks = Math.ceil(extraMinutes / 15);
            const cost = baseFee + extra15MinBlocks * 25;
            estimatedCost.set(cost);
        }

    }
    function formatConsultationTime(minutes) {
        const hrs = Math.floor(minutes / 60);
        const mins = minutes % 60;
        if (mins === 0) return `${hrs} hr${hrs !== 1 ? 's' : ''}`;
        return `${hrs} hr${hrs !== 1 ? 's' : ''} ${mins} min`;
    }
</script>

<style>
    .component-container {
        background-color: #fff;
        padding: 2rem;
        border-radius: 15px;
        width: 300px;
        transform: translateY(20px);
        opacity: 0;
        animation: fadeInUp 0.5s ease forwards;
        overflow: hidden;
        transition: height 0.4s ease;
        color: #545444;
        border: 2px solid #edf5fd;
    }

    @keyframes fadeInUp {
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .form-group {
        margin-bottom: 1.5rem;
        transition: all 0.3s ease;
    }

    .form-title {
        font-size: 1.1rem;
        margin-bottom: 0.5rem;
        font-weight: bold;
    }

    .slider-input-group {
        display: flex;
        align-items: center;
        gap: 1rem;
    }

    input[type="number"] {
        width: 100%;
        padding: 0.5rem;
        border: 2px solid #edf5fd;
        border-radius: 8px;
        outline: none;
        font-size: 1rem;
        transition: 250ms;
        font-family: Poppins;
    }

    input[type="number"]:hover {
        border-color: #ffd15c;
    }

    input[type="range"] {
        -webkit-appearance: none;
        appearance: none; 
        width: 100%;
        cursor: pointer;
        outline: none;
        overflow: hidden;
        border-radius: 16px;
    }

    input[type="range"]::-webkit-slider-runnable-track {
        height: 12px;
        background: #ccc;
        border-radius: 16px;
    }

    input[type="range"]::-moz-range-track {
        height: 12px;
        background: #ccc;
        border-radius: 16px;
    }

    input[type="range"]::-webkit-slider-thumb {
        -webkit-appearance: none;
        appearance: none; 
        height: 12px;
        width: 12px;
        background-color: #fff;
        border-radius: 50%;
        border: 2px solid #ffd15c;
        box-shadow: -407px 0 0 400px #ffd15c;
    }

    input[type="range"]::-moz-range-thumb {
        height: 12px;
        width: 12px;
        background-color: #fff;
        border-radius: 50%;
        border: 1px solid #ffd15c;
        box-shadow: -407px 0 0 400px #ffd15c;
    }

    .checkbox-group {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 0.5rem;
        transition: all 0.3s ease;
        flex-direction: row;
    }
    .checkbox-container {
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .checkbox-label {
        font-size: 1rem;
        color: #545444;
        transition: color 0.3s ease;
        cursor: pointer;
    }

    .submit-btn {
        width: 100%;
        padding: 0.75rem;
        font-size: 1rem;
        font-weight: bold;
        color: white;
        background-color: #ffd15c;
        border: none;
        border-radius: 8px;
        cursor: pointer;
        transition: 250ms;
        text-align: center;
        outline: none;
        font-family: Poppins;
    }

    .submit-btn:hover {
        filter: brightness(0.95);
    }

    .basement-group {
        opacity: 0;
        transform: translateY(-10px);
        transition: opacity 0.3s ease, transform 0.3s ease;
        cursor: default;
    }

    .has-basement .basement-group {
        opacity: 1;
        transform: translateY(0);
        transition: 250ms;
    }

    .component-container.has-basement {
        height: auto;
    }

    .type-toggle {
        display: flex;
        border: 2px solid #edf5fd;
        border-radius: 8px;
        overflow: hidden;
        margin-bottom: 1.5rem;
    }

    .type-toggle button {
        flex: 1;
        padding: 0.5rem 0.25rem;
        border: none;
        background: #fff;
        cursor: pointer;
        font-family: Poppins;
        font-size: 0.8rem;
        color: #545444;
        transition: 250ms;
    }

    .type-toggle button.active {
        background-color: #ffd15c;
        color: white;
        font-weight: bold;
    }

    .fuel-group {
        display: flex;
        gap: 1.5rem;
        margin-top: 0.5rem;
    }

    .fuel-option {
        display: flex;
        align-items: center;
        gap: 0.4rem;
        cursor: pointer;
        font-size: 1rem;
    }

    .fuel-option input[type="radio"] {
        accent-color: #ffd15c;
        cursor: pointer;
    }

    .time-display {
        font-size: 0.95rem;
        color: #545444;
        margin-top: 0.4rem;
        font-style: italic;
    }

    .hint-text {
        font-size: 0.8rem;
        color: #888;
        margin-top: 0.4rem;
    }
</style>

<div class="component-container {hasBasement && calculatorType === 'assessment' ? 'has-basement' : ''}">
    <!-- calculator type -->
    <div class="type-toggle" role="group" aria-label="Calculator Type">
        <button
            class:active={calculatorType === 'assessment'}
            on:click={() => calculatorType = 'assessment'}
            aria-pressed={calculatorType === 'assessment'}
        >
            Home Energy Assessment
        </button>
        <button
            class:active={calculatorType === 'consultation'}
            on:click={() => calculatorType = 'consultation'}
            aria-pressed={calculatorType === 'consultation'}
        >
            Consultation
        </button>
    </div>

    {#if calculatorType === 'assessment'}
        <!-- fuel type -->
        <div class="form-group">
            <h1 class="form-title">Fuel Type</h1>
            <div class="fuel-group">
                <label class="fuel-option">
                    <input type="radio" bind:group={fuelType} value="electric" aria-label="Electric" />
                    Electric ($600)
                </label>
                <label class="fuel-option">
                    <input type="radio" bind:group={fuelType} value="gas" aria-label="Gas" />
                    Gas ($700)
                </label>
            </div>
        </div>

    <div class="form-group">
        <h1 class="form-title">Main Square Footage</h1>
        <div class="slider-input-group">
            <input
                type="number"
                bind:value={mainSquareFootage}
                min="100"
                max="10000"
                aria-label="Main Square Footage"
            />
        </div>
        <br />
        <input
                type="range"
                min="100"
                max="10000"
                bind:value={mainSquareFootage}
                aria-label="Main Square Footage Slider"
        />
    </div>

    <div class="form-group checkbox-group">
        <label for="hasBasement" class="checkbox-label">Has Basement?</label>
        <div class="checkbox-container">
            <input type="checkbox" bind:checked={hasBasement} id="hasBasement" aria-describedby="basementDescription"/>
        </div>
    </div>

        <div class="form-group basement-group">
            <div class="form-title">Basement Square Footage</div>
            <div class="slider-input-group">
                <input disabled={!hasBasement} type="number" bind:value={basementSquareFootage} min="100" max="5000" aria-label="Basement Square Footage"/>
            </div>
            <br />
            <input disabled={!hasBasement} type="range" min="100" max="5000" bind:value={basementSquareFootage} aria-label="Basement Square Footage Slider"/>
        </div>
    {:else}
        <!-- consultation duration -->
        <div class="form-group">
            <h1 class="form-title">Consultation Duration</h1>
            <div class="slider-input-group">
                <input
                    type="number"
                    value={consultationMinutes}
                    on:input={(e) => {
                        const raw = parseInt(e.target.value) || 120;
                        consultationMinutes = Math.max(120, Math.round(raw / 15) * 15);
                    }}
                    min="120"
                    step="15"
                    aria-label="Consultation Duration in Minutes"
                />
            </div>
            <br />
            <input
                type="range"
                min="120"
                max="480"
                step="15"
                bind:value={consultationMinutes}
                aria-label="Consultation Duration Slider"
            />
            <div class="time-display">{formatConsultationTime(consultationMinutes)}</div>
            <div class="hint-text">Base: $250 for 2 hrs · +$25 per additional 15 min</div>
        </div>

    {/if}
<button on:click={handleFormSubmission} class="submit-btn">Submit</button>
</div>