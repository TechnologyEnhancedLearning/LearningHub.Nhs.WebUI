<template>
    <div>
        <div>
            <Button color="grey"
                    :disabled="isClosing"
                    @click="closePlayer">
                Exit elearning resource
            </Button>
        </div>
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
    import Button from '../globalcomponents/Button.vue';
    import { ScormApiModel } from '../models/learningsessions/scormApiModel';

    declare global {
        interface Window {
            API?: ScormApiModel;
        }
    }

    export default Vue.extend({
        name: 'ScormPlayer',
        components: {
            Button,
        },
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
        data() {
            return {
                isClosing: false,
                closeFallbackTimer: null as number | null,
            };
        },
        created() {
            window.API = new ScormApiModel(this.resourceReferenceId);
        },
        beforeDestroy() {
            if (this.closeFallbackTimer !== null) {
                window.clearTimeout(this.closeFallbackTimer);
                this.closeFallbackTimer = null;
            }
            this.cleanupScormApi();
        },
        methods: {
            cleanupScormApi() {
                if (window.API) {
                    delete window.API;
                }
            },
            closePlayer() {
                if (this.isClosing) {
                    return;
                }
                this.isClosing = true;

                const finalizeClose = () => {
                    this.cleanupScormApi();
                    this.$emit('close');
                };

                const iframe = this.$refs.scormFrame as HTMLIFrameElement | undefined;
                if (!iframe) {
                    finalizeClose();
                    return;
                }

                let completed = false;
                const finishOnce = () => {
                    if (completed) {
                        return;
                    }
                    completed = true;
                    iframe.removeEventListener('load', finishOnce);
                    if (this.closeFallbackTimer !== null) {
                        window.clearTimeout(this.closeFallbackTimer);
                        this.closeFallbackTimer = null;
                    }
                    finalizeClose();
                };

                iframe.addEventListener('load', finishOnce);
                this.closeFallbackTimer = window.setTimeout(finishOnce, 500);
                iframe.src = 'about:blank';
            },
        },
    });
</script>
