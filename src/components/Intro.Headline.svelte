<script>
    // SVELTE
    import { getContext } from "svelte";

    // EXPORTS
    export let scrollIndex;

    //VARIABLES
    const copy = getContext("copy");
</script>

<div class="headline-wrapper">
    <div class="head-container" class:hidden={scrollIndex == "exit"}>
        <h1 class:highlight={scrollIndex == 8}>Worth The<br> Risk</h1>
    </div>
    <div class="byline" style="opacity: {scrollIndex == 8 ? 1 : 0}">
        <p>By {@html copy.byline}</p>
    </div>
</div>

<style>
    .headline-wrapper {
        position: absolute;
        width: 100%;
        height: 100%;
        max-height: 80svh;
        display: flex;
        flex-direction: column;
        justify-content: center;
        gap: 2rem;
        margin: 4rem auto;
        z-index: 1;
    }
    
    .head-container {
        height: 50svh;
        pointer-events: none;
    }

    h1 {
        width: 100%;
        font-size: 260px;
        position: absolute;
        left: 50%;
        top: 50%;
        transform: translate(-50%, -50%);
        font-family: "Manuka";
        text-transform: uppercase;
        color: var(--wine-red);
        line-height: 0.8;
        text-align: center;
        opacity: 0;
        transition: opacity var(--1000ms) linear;
        pointer-events: none;
    }

    h1.highlight {
        opacity: 1;
    }

    .byline {
        display: flex;
        flex-direction: column;
        align-items: center;
        color: var(--wine-tan);
        font-family: var(--sans);
        padding-top: 4rem;
        transition: opacity var(--500ms) ease-in;
    }

    .byline p {
        font-size: var(--18px);
        margin: 0;
        padding: 0;
        position: relative;
    }

    :global(.byline p a) {
        color: var(--wine-tan);
    }

    :global(.byline p a:hover) {
        color: var(--wine-red);
    }

    .strike-line {
        position: absolute;
        top: 50%;
        left: -5%;
        border-top: 3px solid var(--wine-red);
        width: 0;
        transform: rotate(-1deg);
        transition: width var(--500ms) ease-out var(--1000ms);
    }

    .strike-line.animate {
        width: 175px;
    }

    .hidden {
        opacity: 0;
        transition: opacity var(--500ms) ease-in;
    }

    @media(max-width: 1000px) {
        h1 {
            font-size: 200px;
        }
    }

    @media(max-width: 800px) {
        h1 {
            font-size: 160px;
        }
    }

    @media(max-width: 620px) {
        h1 {
            font-size: 120px;
        }
    }

    @media(max-width: 460px) {
        h1 {
            font-size: 80px;
        }
    }
</style>