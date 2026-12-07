<template>
    <div>
        <iframe id="tree"
                ref="scormFrame"
                name="tree"
                title="Scorm Resource Viewer"
                :src="contentUrl"
                allowfullscreen></iframe>
    </div>
</template>

<script lang="ts">
    import Vue from 'vue';

    export default Vue.extend({
        name: 'ScormPlayer',
        props: {
            resourceReferenceId: {
                type: Number,
                required: true,
            },
            contentUrl: {
                type: String,
                required: true,
            },
        },
    });
</script>
