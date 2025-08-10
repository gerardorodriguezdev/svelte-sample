<script lang="ts">
    let count: number = $state(0)
    const increment = () => {
        count += 1
    }
    const decrement = () => {
        if (count > 0) {
            count -= 1
        }
    }
</script>

<p class="counter-text">Count: {count}</p>

<div>
    <button class="cta-button" onclick={increment}>
        Increment
    </button>

    <button class="cta-button" onclick={decrement}>
        Decrement
    </button>
</div>

<style>
    div {
        display: flex;
        flex-direction: row;
        gap: 8px;
    }

    .counter-text {
        font-weight: bold;
    }

    .cta-button {
        border-radius: 8px;
        border: 1px solid transparent;
        padding: 0.6em 1.2em;
        font-size: 1em;
        font-weight: 500;
        font-family: inherit;
        background-color: #1a1a1a;
        cursor: pointer;
        transition: border-color 0.25s;
    }

    button:hover {
        border-color: #646cff;
    }

    button:focus,
    button:focus-visible {
        outline: 4px auto -webkit-focus-ring-color;
    }
</style>