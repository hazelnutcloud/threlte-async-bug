<script lang="ts">
    import Scene from "$lib/components/scene.svelte";
    import { Canvas } from "@threlte/core";

    const number = $derived(
        await new Promise<number>((resolve) => {
            setTimeout(() => resolve(0), 1000);
        }),
    );
</script>

<Canvas>
    <Scene {number} />
</Canvas>
