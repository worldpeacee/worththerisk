<script>
    import { getContext } from "svelte";
    const copy = getContext("copy");
</script>

<section id='outro'>
    <div id="references">
        <h3>References</h3>
        <p>
            Bird, Rebecca, Smith Eric, and Bird Douglas W. (2001). The hunting handicap: Costly signaling in human foraging strategies. Behavioral Ecology and Sociobiology, 50(1), 96.
            <a href="https://doi.org/10.1007/s002650100375">https://doi.org/10.1007/s002650100375</a>
        <p>
            Brymer, Eric, and Robert Schweitzer. (2013). The Search for Freedom in Extreme Sports: A Phenomenological Exploration. <em>Psychology of Sport and Exercise</em>, vol. 14, no. 6, pp. 865-873.
            <a href="https://doi.org/10.1016/j.psychsport.2013.07.004">https://doi.org/10.1016/j.psychsport.2013.07.004</a>
        <p>
            Cornell, Samuel, and Amy Peden. (2025). Social Media Use, Influencer Status, and Outdoor Risk-Taking in Australian Adults: Cross-Sectional Survey. <em>JMIR Public Health and Surveillance</em>, vol. 11, e73089. 
            <a href="https://publichealth.jmir.org/2025/1/e73089">https://publichealth.jmir.org/2025/1/e73089</a>
        <p>
            Cremer, Anna, Kalbe Felix, Muller Jana Christina, et al. (2023). Disentangling the Roles of Dopamine and Noradrenaline in the Exploration-Exploitation Tradeoff during Human Decision-Making. <em>Neuropsychopharmacology</em>, vol. 48, no.7, pp. 1078-1086.
            <a href="https://doi.org/10.1038/s41386-022-01517-9">https://doi.org/10.1038/s41386-022-01517-9</a>
        <p>
            Dutton, Donald, and Arthur Aron. (1974). Some Evidence for Heightened Sexual Attraction Under Conditions of High Anxiety. <em>Journal of Personality and Social Psychology</em>, vol. 30, pp. 510-517.
            <a href="https://doi.org/10.1037/h0037031">https://doi.org/10.1037/h0037031</a>
        <p>
            Ferry, David. (2017). Why Do We Love Extreme Sports? <em>Outside</em>.
            <a href="https://www.outsideonline.com/health/training-performance/why-do-we-love-extreme-sports/">https://www.outsideonline.com/health/training-performance/why-do-we-love-extreme-sports/</a>
        <p>
            Global Summit Guide (2026). <em>K2 Death Rate and Historial Statistics</em>. 
            <a href="https://globalsummitguide.com/k2-death-rate/">https://globalsummitguide.com/k2-death-rate/</a>
        <p>
            Goobiebilly. (2008, August 7). Capilano Suspension Bridge [Photograph]. <em>Wikimedia Commons</em>. 
            <a href="https://commons.wikimedia.org/wiki/File:Capilano_suspension_bridge_-g.jpg">https://commons.wikimedia.org/wiki/File:Capilano_suspension_bridge_-g.jpg</a>
        <p>
            Haynes, Stephie. (2012). The Man Who Could Fly: Exclusive Interview with Jeb Corliss. <em>SB Nation</em>.
            <a href="https://www.sbnation.com/2012/11/5/3585070/jeb-corliss-interview-wingsuit-video">https://www.sbnation.com/2012/11/5/3585070/jeb-corliss-interview-wingsuit-video</a>
        <p>
            Laaksonen, Juho, Vaajala Matias, Liukkonen Rasmus, Pakarinen Oskari, Mattila Ville M, and Kuitunen Ilari (2026). Epidemiology of Alpine Skiing and Snowboarding Injuries: A Systematic Review and Meta-Analysis. <em>Health science reports</em>, 9(9), e73252. 
            <a href="https://doi.org/10.1002/hsr2.73252">https://doi.org/10.1002/hsr2.73252</a>
        <p>
            Lull, Julia. (2015). This Is What It’s Like to Surf the Biggest Waves in the World. <em>TIME</em>. 
            <a href="https://time.com/4084978/laird-hamilton-big-wave-surfing/">https://time.com/4084978/laird-hamilton-big-wave-surfing/</a>
        <p>
            Marie, Angie, Stembridge Jeni. (2024). How Getting Diagnosed with Breast Cancer Motivated Lisa Thompson to Climb the Seven Summits. <em>For The Love Of: Trade-offs we make in pursuit of our passions</em>.
            <a href="https://fortheloveofpod.com/episodes/lisathompson/">https://fortheloveofpod.com/episodes/lisathompson/</a>
        <p>
            Reddinger, Paige. (2021). The Quest for Adrenaline: What Drives Extreme Athletes to Climb Mountains, Kayak Waterfalls and More. Robb Report. 
            <a href="https://robbreport.com/lifestyle/sports-leisure/what-drives-extreme-athletes-1234608433/">https://robbreport.com/lifestyle/sports-leisure/what-drives-extreme-athletes-1234608433/</a>
        <p>
            Stone, David, Harding Anna, Hope Bruce, and Slaughter-Mason Samantha. (2008). Exposure Assessment and Risk of Gastrointestinal Illness Among Surfers. <em>Journal of Toxicology and Environmental Health</em>, Part A, 71(24), 1603-1615.
            <a href="https://doi.org/10.1080/15287390802414406">https://doi.org/10.1080/15287390802414406</a>
        <p>
            Thompson, Lisa. (2018, October 17). K2 [Photograph]. <em>LisaClimbs</em>. <a href="https://www./lisaclimbs.com">https://www./lisaclimbs.com</a>
        </p>
    </div>
    <div id="methods">
        <h3>The Spark</h3>
        {#each copy?.methodsA || [] as graf, i}
            <p>{@html graf.value}</p>
        {/each}
        {#each copy?.methodsB || []  as graf, i}
            <p>{@html graf.value}</p>
        {/each}
    </div>
</section>

<style>
    #outro {
        width: 100%;
        display: flex;
        flex-direction: column;
        align-items: center;
        color: var(--wine-tan);
        padding: 0 1rem 1rem;
        position: relative;
        z-index: 1000;
    }

    #methods,
    #references {
        width: 100%;
        max-width: 720px;
    }

    #methods {
        margin-top: 2rem;
    }

    h3 {
        font-weight: 700;
        font-size: var(--20px);
    }

    ul {
        list-style: none;
        margin: 0;
        padding: 0;
    }

    #methods p,
    #references p,
    li {
        font-family: var(--sans);
        font-size: var(--14px);
        line-height: 1.65;
    }

    li {
        padding: 0 0 0.5rem 0;
    }

    li:not(:last-of-type) {
        border-bottom: 1px solid var(--wine-med-gray);
    }

    :global(#methods li svg) {
        width: 18px;
        position: relative;
        top: 7px;
    }

    :global(#methods a, #references a) {
        color: var(--wine-tan);
    }

    :global(#methods a:hover, #references a:hover) {
        color: var(--wine-red);
    }

    .examples {
        display: flex;
        flex-direction: row;
        gap: 4rem;
        margin: 2rem 0rem 3rem 0rem;
    }

    .change, .same {
        min-width: 200px;
    }

    h5 {
        text-transform: uppercase;
        font-family: var(--sans);
        font-weight: 700;
        font-size: var(--16px);
        margin: 0;
    }

    :global(#methods span.code, #methods li span) {
        background: var(--wine-dark-tan);
        color: var(--wine-black);
        font-family: var(--mono);
        border-radius: 3px;
        padding: 0.125rem 0.25rem;
        font-size: var(--12px);
    }

    @media(max-width: 600px) {
        .examples {
            flex-direction: column;
            gap: 2rem;
            margin: 2rem 0;
        }
    }
</style>
