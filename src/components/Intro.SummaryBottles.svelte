<script>
import { onMount } from "svelte";
import { fade } from "svelte/transition";
import { register } from "swiper/element/bundle";

// Props & state from your existing scroll setup
export let scrollIndex = 0;
export let innerWidth = 0;
export let reduceMotion = false;

// Replace or pass in your lineup card data array
export let cards = [
{
id: "wing-suit",
name: "Wingsuit Pilot",
img: "/assets/cards/wing-suit.png",
alt: "Baseball card of Wing Suit",
caption: "",
text: "Jeb Corliss actively dislikes the physical feeling of adrenaline. In an interview with SB Nation, Corliss explained that he jumps off cliffs not for the scare, but to experience human flight:",
quote: "“Wingsuit flying is just about flying, and the feeling you get while doing it is much closer to that dream you had as a child” (Haynes, 2012)."
},
{
id: "free-climb",
name: "Solo Free Climber",
img: "/assets/cards/free-climb.png",
alt: "Baseball card of Free Climb",
caption: "",
text: "Alex Honnold, known for scaling Yosemite's El Capitan, pushes back against the idea that he is addicted to danger in an interview with Outside Online:",
quote: "“Ten years ago I’d just say because it’s rad or badass to sound like a hero, but now I can give a slightly subtler interpretation. I typically define it as deep satisfaction. A sense of well-being” (Ferry, 2017)."
},
{
id: "big-wave",
name: "Big Wave Surfer",
img: "/assets/cards/big-wave.png",
alt: "Baseball card of Big Wave",
caption: "",
text: "Laird Hamilton is famous for riding 80-foot waves and spoke with TIME about how massive waves force him into a flow state:",
quote: "“When you understand the energy that’s packed into a big wave and you see one coming… there’s very few things that you will do on this planet that demand the kind of attention that that demands... There's just nothing like it. It's magic” (Lull, 2015)."
}
];

const cardBackStyles = [
		{ edge: "#FAFCAF", fg: "#181A1F", name: "#FFFFFF", bg: "#FFFFFF" },
		{ edge: "#FCAFC3", fg: "#181A1F", name: "#FFFFFF", bg: "#FFFFFF" },
		{ edge: "#FB8535", fg: "#181A1F", name: "#FFFFFF", bg: "#FFFFFF" },
];

let activeIndex = 1;
let flippedCards = {};
let isSwiping = false;

onMount(() => {
register();
});

function toggleCard(id) {
flippedCards = { ...flippedCards, [id]: !flippedCards[id] };
}

function handleSlideChange(e) {
const [swiper] = e.detail;
activeIndex = swiper.activeIndex;
if (isSwiping) flippedCards = {};
}

function handleTouchMove(e) {
const [swiper] = e.detail;
if (Math.abs(swiper.touches.diff) > 8) isSwiping = true;
}

function handleTouchEnd() {
setTimeout(() => {
	isSwiping = false;
}, 0);
}
</script>

<svelte:window bind:innerWidth />

{#if scrollIndex >= 5 && scrollIndex <= 7}
<div
class="summary-bottles"
transition:fade={{ duration: reduceMotion ? 0 : 250 }}
>
{#if innerWidth > 700}
<div class="cards-wrapper">
<div class="title">

</div>

<swiper-container
initial-slide="1"
effect="coverflow"
speed="300"
slides-per-view="auto"
centered-slides="true"
coverflow-effect-rotate="50"
coverflow-effect-stretch="0"
coverflow-effect-depth="100"
coverflow-effect-modifier="1"
coverflow-effect-slide-shadows="true"
on:swiperslidechange={handleSlideChange}
on:swipertouchmove={handleTouchMove}
on:swipertouchend={handleTouchEnd}
>
{#each cards as card, i (card.id)}
<swiper-slide>
<button
tabindex="0"
class="card"
class:active={i === activeIndex}
class:flipped={flippedCards[card.id]}
aria-label={flippedCards[card.id] ? `Show front of ${card.name}` : `Flip ${card.name} card`}
aria-pressed={Boolean(flippedCards[card.id])}
on:click|stopPropagation={() => toggleCard(card.id)}
id={card.id}
>
<div class="front" aria-hidden={Boolean(flippedCards[card.id])}>
<img
src={card.img}
alt=""
loading="lazy"
/>
</div>
<div
class="back"
aria-hidden={!flippedCards[card.id]}
style={`--card-edge: ${cardBackStyles[i % cardBackStyles.length].edge}; --card-fg: ${cardBackStyles[i % cardBackStyles.length].fg}; --card-name: ${cardBackStyles[i % cardBackStyles.length].name}; --card-bg: ${cardBackStyles[i % cardBackStyles.length].bg}`}
>
<div class="back-header">{card.heading || card.name}</div>
<div class="back-main">
{#if card.text}<p>{card.text}</p>{/if}
{#if card.quote}<blockquote>{card.quote}</blockquote>{/if}
</div>
</div>
</button>
</swiper-slide>
{/each}
</swiper-container>
<p class="subcaption">Click on each <span class=bold>card</span> to flip! Scroll left or right to navigate through each interview.</p>
<p class="summary-prose">This pattern also appears in research. Psychologists Eric Brymer and Robert Schweitzer (2013) interviewed 15 extreme-sport participants across activities including BASE jumping, big-wave surfing, extreme skiing, kayaking, mountaineering, and solo climbing. Their research identified recurring experiences of feeling invigorated, struggling to put the experience into words, and feeling a sense of transcendence. This study was small and qualitative, so it doesn’t represent every extreme athlete. Still, it offers another explanation for why these people return to these sports, as the experience can reach beyond the physical rush itself.</p>

</div>
{/if}
</div>
{/if}

<style>
.summary-bottles {
width: 100%;
height: 100svh;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
}

.cards-wrapper {
width: 100%;
max-width: 900px;
height: 100%;
min-height: 0;
margin: 0 auto;
padding: 6svh 0;
box-sizing: border-box;
display: flex;
flex-direction: column;
align-items: center;
text-align: center;
}

.title h3 {
margin-bottom: 1rem;
font-weight: 700;
text-transform: uppercase;
letter-spacing: 0.05em;
}

swiper-container {
width: 100%;
height: 42svh;
max-height: 400px;
flex: 0 0 auto;
padding: 0;
}

:global(.summary-bottles swiper-container::part(wrapper)) {
pointer-events: none;
}

swiper-slide {
width: min(286px, 30svh);
height: 100%;
display: flex;
justify-content: center;
align-items: center;
pointer-events: auto;
}

.subcaption {
flex: 0 0 auto;
max-width: 32rem;
margin: 0.5rem auto 0;
padding: 0 1rem;
font-family: var(--sans);
color: #CFCABF;
font-size: var(--14px);
line-height: 1.4;
text-align: center;
}

.summary-prose {
width: 100%;
flex: 1 1 auto;
min-height: 0;
max-width: 720px;
margin: 1rem auto 0;
padding: 0 1rem;
color: var(--wine-tan);
font-family: var(--font-body);
font-size: var(--18px);
line-height: 1.65;
text-align: left;
overflow-y: auto;
}

button.card {
position: relative;
width: 100%;
height: 100%;
pointer-events: auto;
transform-style: preserve-3d;
transition: transform 500ms;
padding: 0;
border: none;
background: transparent;
cursor: pointer;
border-radius: 12px;
}

.card.flipped {
transform: rotateY(180deg);
}

.front,
.back {
position: absolute;
inset: 0;
width: 100%;
height: 100%;
border-radius: 12px;
backface-visibility: hidden;
overflow: hidden;
}

.front img {
width: 100%;
height: 100%;
object-fit: cover;
display: block;
border-radius: 12px;
}

.back {
transform: rotateY(180deg);
display: flex;
flex-direction: column;
padding: 10px;
background: var(--card-edge);
}

.back-header {
display: flex;
align-items: center;
justify-content: center;
height: 32px;
flex: 0 0 32px;
background: var(--card-fg);
color: var(--card-name);
font-size: 0.8rem;
font-weight: 700;
text-transform: uppercase;
}

.back-main {
flex: 1;
background: var(--card-bg);
border: 2px solid var(--card-fg);
border-top: 0;
padding: 1rem;
color: var(--card-fg);
font-size: 0.9rem;
line-height: 1.4;
overflow-y: auto;
}

.back-main p,
.back-main blockquote {
margin: 0;
}

.back-main blockquote {
margin-top: 0.75rem;
padding-left: 0.75rem;
border-left: 2px solid var(--card-fg);
font-style: italic;
}

.hint {
font-size: 0.85rem;
color: #CFCABF;
margin-top: 0.5rem;
}
</style>