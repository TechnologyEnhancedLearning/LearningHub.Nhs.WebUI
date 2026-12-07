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
    import { ScormApiModel } from '../models/learningsessions/scormApiModel';

    declare global {
        interface Window {
            API?: ScormApiModel;
        }
    }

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
        created() {
            window.API = new ScormApiModel(this.resourceReferenceId);
        },
        beforeDestroy() {
            this.cleanupScormApi();
        },
        methods: {
            cleanupScormApi() {
                if (window.API) {
                    delete window.API;
                }
            },
        },
    });
</script>
