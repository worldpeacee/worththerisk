<script>
    import { createEventDispatcher } from "svelte";
    import { bottleSelected, animalSelected } from "$stores/misc.js";
    
    export let bottleIndex;
    export let wineData;
    export let bottlePosLeft;
    export let bottleSize;
    export let scrollyContainer;

    const bottleImages = {
        farleft: "/assets/images/spins/lionspin.png",
        centerleft: "/assets/images/spins/birdspin.png",
        centerright: "/assets/images/spins/pigspin.png",
        farright: "/assets/images/spins/frogspin.png",
        "center-lone": "/assets/images/spins/fishtailspin.png",
    };
    $: bottleImage = bottleImages[wineData.bottleSlot];

    const dispatch = createEventDispatcher();

    export function handleClick(data) {
        animalSelected.set(data.animal);
        bottleSelected.set(true);

        const products = document.querySelectorAll("#intro .product");

        products.forEach((product) => {
            const prodAnimal = product.getAttribute("data-animal");
            if (prodAnimal !== $animalSelected && bottleIndex !== 4) {
                product.classList.add("faded");
                product.style.left = data.startingPos;
            } else {
                product.classList.remove("faded");
                product.style.left = "50%";
            }
        });

        scrollToStep($animalSelected); 

        // Emit event to parent component
        dispatch("bottleClicked", data);
    }

    // Scrolls to second step once wine is selected
    function scrollToStep($animalSelected) {
        if ($bottleSelected) {
            setTimeout(() => {
                const stepElements = scrollyContainer.querySelectorAll('.step');
                if (stepElements[1]) {
                    const elementTop = stepElements[1].getBoundingClientRect().top + window.pageYOffset;
                    const offset = elementTop - (window.innerHeight * 0.10);
                    window.scrollTo({ top: offset, behavior: 'smooth' });
                }
            }, 500);
        }
    }
    $: transitionDelay = $bottleSelected == false 
        ? (3 - 1 - bottleIndex) * 50 
        : bottleIndex == 4 
        ? 0  
        : bottleIndex * 50;
</script>


<button aria-label="wine bottle" class="product product-{wineData.bottleSlot}" 
    data-animal={wineData.animal}
    style="--transition-delay: {transitionDelay}ms;
        width: {bottleSize?.width}px;
        height: {bottleSize?.height}px;
        left: {bottlePosLeft};"
        on:click={() => {
            if (wineData.bottleSlot !== "center-lone") {
                handleClick(wineData)
            }
        }}>
    <div class="shadows">

    </div>
    <img class="wine" src={bottleImage} alt="" aria-hidden="true" />
</button>



<style>
    button {
        background: transparent;
        z-index: 999;
    }
    .range-wrapper {
        position: absolute;
        width: 100%;
        left: 0rem;
        bottom: 0rem;
        padding: 0 1rem;
        opacity: 0;
        transition: opacity var(--500ms) ease-in;
    }

    .range-wrapper.visible {
        opacity: 1;
        transition: opacity var(--500ms) ease-in;
    }
    .product {
        height: 100%;
        aspect-ratio: 1/3.5;
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1;
        transition: left calc(var(--1000ms) * 2) ease-in var(--transition-delay), opacity var(--500ms) ease-in;
        pointer-events: auto;
        position: absolute;
        bottom: 0;
        left: -50%;
        transform: translate(-50%, 0);
        padding: 0;
    }

    .product-farleft.faded, .product-farright.faded, .product-centerleft.faded, .product-centerright.faded {
        opacity: 0.25;
    }

    #outro .product.faded {
        opacity: 1 !important;
    }
    .product .wine {
        height: calc(100% - 150px);
        aspect-ratio: 1/3.5;
        cursor: pointer;
        object-fit: contain;
        object-position: center;
        filter: drop-shadow(0 0 1px var(--wine-tan));
    }

    .product-farright .wine {
        transform: scale(1.2);
    }

    .shadows {
        position: absolute;
        bottom: 90px;
        left: 0;
        width: 100%;
        height: 50px;
        background: black;
        filter: blur(30px);
        z-index: 1;
        border-radius: 400px / 100px;
    }

    @media(max-width: 700px) {
        .shadows {
            bottom: 45px;
            height: 25px;
            filter: blur(15px);
            border-radius: 200px / 50px;
        }
    }
</style>