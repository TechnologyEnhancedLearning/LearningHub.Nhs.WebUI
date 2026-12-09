<template>
    <div ref="scormPlayerContainer"
         class="scorm-player-container"
         :class="{ 'scorm-player-container--fullscreen': isFullScreen }">
        <div class="scorm-player-toolbar">
            <div class="scorm-player-toolbar__left">
                <Button color="grey"
                        :disabled="isClosing"
                        @click="closePlayer">
                    Exit elearning resource
                </Button>
            </div>
            <div class="scorm-player-toolbar__right">
                <a v-if="useTraceWindow"
                   href="/LearningSessions/TraceWindow"
                   class="scorm-trace-link"
                   @click.prevent="launchTraceWindow">
                    Launch Trace
                </a>
                <Button color="grey"
                        :disabled="isClosing"
                        @click="toggleFullScreen">
                    {{ isFullScreen ? 'Exit Full Screen' : 'Full Screen' }}
                </Button>
            </div>
        </div>
        <div class="scorm-player-viewer">
            <iframe id="tree"
                    ref="scormFrame"
                    name="tree"
                    title="Scorm Resource Viewer"
                    :src="contentUrl"
                    frameborder="0"
                    marginheight="0"
                    marginwidth="0"
                    width="100%"
                    height="100%"
                    scrolling="auto"
                    webkitallowfullscreen
                    mozallowfullscreen
                    allowfullscreen></iframe>
        </div>
    </div>
</template>

<script lang="ts">
    import Vue from 'vue';
    import Button from '../globalcomponents/Button.vue';
    import { userData } from '../data/user';
    import { ScormApiModel } from '../models/learningsessions/scormApiModel';
    import {
        addListenerToDocument,
        requestFullscreen,
        exitFullscreen,
        isNotFullscreenMode,
    } from '../helpers/fullScreenListenerHelper';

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
            keepUserSessionAliveIntervalMs: {
                type: Number,
                default: 0,
            },
            useTraceWindow: {
                type: Boolean,
                default: false,
            },
        },
        data() {
            return {
                isClosing: false,
                isDestroyed: false,
                isFullScreen: false,
                closeFallbackTimer: null as number | null,
                keepAliveTimer: null as number | null,
            };
        },
        created() {
            window.API = new ScormApiModel(this.resourceReferenceId);
        },
        async mounted() {
            const fullscreenChangeEventListener = (_element: string) => () => {
                if (!this.isDestroyed) {
                    this.isFullScreen = !isNotFullscreenMode();
                }
            };
            addListenerToDocument(fullscreenChangeEventListener);
            await this.startKeepUserSessionAlive();
        },
        beforeDestroy() {
            this.isDestroyed = true;
            this.stopKeepUserSessionAlive();
            if (this.closeFallbackTimer !== null) {
                window.clearTimeout(this.closeFallbackTimer);
                this.closeFallbackTimer = null;
            }
            this.cleanupScormApi();
        },
        methods: {
            async startKeepUserSessionAlive() {
                let intervalMs = this.keepUserSessionAliveIntervalMs;
                if (!intervalMs || intervalMs <= 0) {
                    try {
                        intervalMs = await userData.getkeepUserSessionAliveInterval();
                    } catch {
                        intervalMs = 0;
                    }
                }

                if (this.isClosing || this.isDestroyed) {
                    return;
                }

                if (intervalMs && intervalMs > 0) {
                    this.keepAliveTimer = window.setInterval(() => {
                        userData.keepUserSessionAlive().catch(() => { });
                    }, intervalMs);
                }
            },
            stopKeepUserSessionAlive() {
                if (this.keepAliveTimer !== null) {
                    window.clearInterval(this.keepAliveTimer);
                    this.keepAliveTimer = null;
                }
            },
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
                this.stopKeepUserSessionAlive();

                if (!isNotFullscreenMode()) {
                    exitFullscreen().catch(() => { });
                }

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
            launchTraceWindow() {
                window.open(
                    '/LearningSessions/TraceWindow',
                    'scormDebugWindow',
                    'resizable=no,status=no,location=no,toolbar=no,menubar=no,fullscreen=no,scrollbars=no,dependent=no,width=1024,height=768'
                );
            },
            async toggleFullScreen() {
                if (isNotFullscreenMode()) {
                    const container = this.$refs.scormPlayerContainer as HTMLElement | undefined;
                    if (container) {
                        await requestFullscreen(container);
                    }
                } else {
                    await exitFullscreen();
                }
            },
        },
    });
</script>

<style lang="scss" scoped>
    @use "../../../Styles/abstracts/all" as *;

    .scorm-player-container {
        display: flex;
        flex-direction: column;
        width: 100%;
        border: 1px solid $nhsuk-grey-light;
        background-color: $nhsuk-white;

        &.scorm-player-container--fullscreen {
            width: 100vw;
            height: 100vh;
            border: none;

            .scorm-player-viewer {
                flex: 1 1 auto;
                height: auto;
                min-height: 0;
            }
        }
    }

    .scorm-player-toolbar {
        display: flex;
        align-items: center;
        justify-content: space-between;
        flex-wrap: wrap;
        gap: 12px;
        padding: 12px 16px;
        background-color: $nhsuk-grey-lighter;
        border-bottom: 1px solid $nhsuk-grey-light;
    }

    .scorm-player-toolbar__left,
    .scorm-player-toolbar__right {
        display: flex;
        align-items: center;
        gap: 12px;
    }

    .scorm-trace-link {
        font-size: 1.6rem;
        white-space: nowrap;
    }

    .scorm-player-viewer {
        width: 100%;
        height: 75vh;
        min-height: 540px;
        background-color: $nhsuk-white;

        iframe {
            display: block;
            width: 100%;
            height: 100%;
            border: none;
        }
    }
</style>
