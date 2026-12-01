<script>
   import { fade } from 'svelte/transition';
   import Icon from "$components/helpers/Icon.svelte";
   import { useLazyImage as lazyImage } from 'svelte-lazy-image';

   export let exampleType;
   export let scrollIndex;

   const correctData = [
       {
           img: "3216207",
           text: "The <span class=bold style='color: #EB5F69;'>amygdala</span>, blossoming from the Greek word for almond, helps process emotionally significant information, including potential threats. It straddles the brain's instinctual responses of the hypothalamus and the decision-making of the prefrontal cortex."
       },
       {
           img: "151590018",
           text: "When the amygdala senses a threat, it alerts the <span class=bold style='color: #EB5F69;'>hypothalamus</span> to trigger the autonomic nervous system (ANS). Your heart rate and breathing surge, while non-essential systems like digestion slow down."
       },
       {
           img: "155725899",
           text: "The <span class=bold style='color: #F9B347;'>prefrontal cortex</span> is responsible for planning, judgement, and decision-making. Under high arousal, the neural firing from the amygdala eclipses the prefrontal cortex. Because the logical brain can't keep up with the emotional surge, flight-or-flight takes control."
       },
       {
           img: "168501049",
           text: "Before you take a risk, the <span class=bold style='color: #EB5F69;'>ventral striatum</span> weighs the potential reward and drives the urge to go for it. Surviving the danger then triggers a rush of dopamine, it feels incredible. That learning can make an experience worth repeating."
       }
   ];

   const wrongData = [
       {
           img: "163091436",
           text: "Two fleshy peach balloons tucked in your ribs are your <span class=bold style='color: #FB8535;'>lungs</span>. Inside the thoracic cage, millions of microscopic alveoli execute a rapid gas trade, pulling sweet oxygen into the bloodstream while sweeping out carbon dioxide. During a stress response, breathing speeds up to help supply the body with oxygen."
       },
       {
           img: "165679460",
           text: "Lub-dub, lub-dup! Adrenaline binds to <span class=bold style='color: #FCAFC3;'>heart</span> receptors, accelerating your pulse from a normal rate to well over 100 beats per minute. Blood vessels constrict and dilate muscles to spike blood pressure and support rapid movement."
       },
       {
           img: "176113705",
           text: "Forget the romanticization of the heart; the <span class=bold style='color: #68ADF3;'>stomach</span> is much more emotional (I would even say my love language is food!). Once stress hits, blood supply gets instantly diverted to your limbs, stalling digestion and leaving you with that sudden, unmistakable drop in your gut."
       },
       {
           img: "167324613",
           text: "Haloing nearly your entire exterior, <span class=bold style='color: #6DDDF9;'>skin</span> protects your internal biology. Eccrine sweat glands burst clammy moisture across your palms and forehead, while tiny arrector pili muscles contract to raise goosebumps, an evolutionary leftover from when raising fur made us look bigger to predators."
       }
   ];
</script>

{#if exampleType == "correct"}
    <div class="example-wrapper">
        {#each correctData as example, i}
            {#if scrollIndex == 3}
            <div class="example" in:fade={{ duration: 250, delay: i * 250 }} out:fade={{duration: 250}}>
                <img src={`./assets/images/vivinoLabels/img_${example.img}.png`} alt="Wine label" use:lazyImage />
                <p>
                    {@html example.text}
                </p>
            </div>
            {/if}
        {/each}
    </div>
{:else}
    <div class="example-wrapper">
        {#each wrongData as example, i}
            {#if scrollIndex == 4}
            <div class="example" in:fade={{ duration: 250, delay: i * 250 }} out:fade={{duration: 250}}>
                <img src={`./assets/images/vivinoLabels/img_${example.img}.png`} alt="Wine label" use:lazyImage />
                <p>
                    {@html example.text}
                </p>
            </div>
            {/if}
        {/each}
    </div>
{/if}

<style>
    .example-wrapper {
        position: absolute;
        width: 100%;
        max-width: 1200px;
        max-height: 60svh;
        display: flex;
        flex-direction: row;
        justify-content: center;
        gap: 2rem;
        margin: 0 auto;
        padding: 2rem;
        flex-wrap: nowrap;
        z-index: 800;
    }

    .example {
        width: 25%;
        max-width: 170px;
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .example img {
        width: 100%;
        aspect-ratio: 1 / 1.5;
        object-fit: cover;
        border: 1px solid var(--wine-dark-gray);
    }

    .example p {
        font-family: var(--mono);
        font-size: var(--12px);
        color: var(--wine-tan);
        height: auto;
    }

    .correct-icon, .wrong-icon {
        width: 2.5rem;
        height: 2.5rem;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        color: var(--wine-tan);
        margin-top: -1.25rem;
    }

    .correct-icon {
        background: var(--wine-green);
    }

    .wrong-icon {
        background: var(--wine-red);
    }

    :global(.correct-icon span, .wrong-icon span) {
        margin-top: 0.25rem;
    }

    :global(.correct-prompt) {
        font-weight: 700;
        border-bottom: 2px solid var(--wine-green);
    }

    :global(.wrong-prompt) {
        font-weight: 700;
        border-bottom: 2px solid var(--wine-red);
    }

    @media(max-width:700px) {
        .example-wrapper {
            flex-wrap: wrap;
            gap: 2rem;
            max-width: 500px;
            max-height: none;
            align-items: flex-start;
            justify-content: center;
            padding: 1rem;
        }
        
        .example {
            width: calc(50% - 2rem);
            max-width: none;
            height: auto;
        }

        .example:nth-child(2) {
            clear: left; /* Forces a new row every 3 items */
        }

        .example img {
            aspect-ratio: 1 / 1.125;
        }

        .example p {
            font-size: 10px;
            margin: 0.25rem 0 0 0;
            height: auto;
        }

        .correct-icon, .wrong-icon {
            width: 2rem;
            height: 2rem;
        }
    }
</style>