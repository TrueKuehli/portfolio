<script lang="ts" module>
    const YOUTUBE_ID_PATTERN =
        /^(?:https?:\/\/)?(?:www\.|m\.)?(?:youtube(?:-nocookie)?\.com\/(?:watch\?(?:.*&)?v=|embed\/|shorts\/)|youtu\.be\/)([\w-]{11})/;

    /** Returns the video ID of a YouTube URL, or null if the URL does not point to a YouTube video. */
    export function youTubeId(url: string | null | undefined): string | null {
        return url?.match(YOUTUBE_ID_PATTERN)?.[1] ?? null;
    }
</script>

<script lang="ts">
    import Play from "@lucide/svelte/icons/play";

    let { videoId, title = "YouTube video" }: { videoId: string; title?: string } = $props();

    // The iframe is only created after explicit consent, so no request is sent to YouTube before that
    let loaded = $state(false);
</script>

<div class="not-prose w-full aspect-video my-6 rounded-box overflow-hidden shadow-md shadow-base-content/20">
    {#if loaded}
        <iframe class="w-full h-full"
                src={`https://www.youtube-nocookie.com/embed/${videoId}?autoplay=1`}
                {title}
                allow="autoplay; encrypted-media; web-share"
                referrerpolicy="strict-origin-when-cross-origin"
                allowfullscreen></iframe>
    {:else}
        <div class="w-full h-full bg-base-300 flex flex-col items-center justify-center gap-4 p-6 text-center">
            <button class="btn btn-md lg:btn-lg btn-secondary" onclick={() => (loaded = true)}>
                <Play/> Load YouTube Video
            </button>
            <p class="text-sm max-w-md text-base-content/70">
                Loading the video will transmit data to YouTube (Google) and may store cookies on your device.
                Alternatively, <a class="link" href={`https://www.youtube.com/watch?v=${videoId}`} target="_blank"
                                  rel="noopener noreferrer">watch it directly on YouTube</a>.
            </p>
        </div>
    {/if}
</div>
