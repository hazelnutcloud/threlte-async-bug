<script lang="ts">
    import { T } from "@threlte/core";

    const { number }: { number: number } = $props();

    $effect(() => {
        console.log(number);
    });
</script>

<T.PerspectiveCamera makeDefault fov={40}></T.PerspectiveCamera>
