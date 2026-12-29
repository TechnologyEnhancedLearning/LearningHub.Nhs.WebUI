<template>
    <div ref="scormPlayerContainer"
         class="scorm-player-container"
         :class="{ 'scorm-player-container--fullscreen': isFullScreen }">
        <div class="scorm-player-toolbar d-flex justify-content-between align-items-center">
            <div class="scorm-player-toolbar__left">
                <button type="button"
                        id="scorm-fullscreen-button"
                        class="nhsuk-button nhsuk-button--small nhsuk-button--secondary mb-0"
                        :disabled="isClosing"
                        @click="toggleFullScreen">
                    {{ isFullScreen ? 'Exit full screen' : 'Full screen' }}
                </button>
            </div>
            <div class="scorm-player-toolbar__right">
                <a v-if="useTraceWindow"
                   href="/LearningSessions/TraceWindow"
                   class="scorm-trace-link"
                   @click.prevent="launchTraceWindow">
                    Launch Trace
                </a>
                <button type="button"
                        class="nhsuk-button nhsuk-button--small nhsuk-button--secondary mb-0"
                        title="Exit activity"
                        :disabled="isClosing"
                        @click="closePlayer">
                    <svg xmlns="http://www.w3.org/2000/svg"
                         viewBox="0 0 512 512"
                         class="scorm-exit-icon"
                         aria-hidden="true">
                        <path d="M377.9 105.9L500.7 228.7c7.2 7.2 11.3 17.1 11.3 27.3s-4.1 20.1-11.3 27.3L377.9 406.1c-6.4 6.4-15 9.9-24 9.9c-18.7 0-33.9-15.2-33.9-33.9l0-62.1-128 0c-17.7 0-32-14.3-32-32l0-64c0-17.7 14.3-32 32-32l128 0 0-62.1c0-18.7 15.2-33.9 33.9-33.9c9 0 17.6 3.6 24 9.9zM160 96L96 96c-17.7 0-32 14.3-32 32l0 256c0 17.7 14.3 32 32 32l64 0c17.7 0 32 14.3 32 32s-14.3 32-32 32l-64 0c-53 0-96-43-96-96L0 128C0 75 43 32 96 32l64 0c17.7 0 32 14.3 32 32s-14.3 32-32 32z" />
                    </svg>Exit activity
                </button>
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
        background-color: $nhsuk-white;

        &.scorm-player-container--fullscreen {
            width: 100vw;
            height: 100vh;

            .scorm-player-toolbar {
                padding: 10px 20px;
                margin-bottom: 0 !important;
                background-color: $nhsuk-white;
            }

            .scorm-player-viewer {
                flex: 1 1 auto;
                height: auto;
                min-height: 0;
                border: none;
            }
        }
    }

    .scorm-player-toolbar {
        margin-bottom: 16px;
    }

    .scorm-player-toolbar__left,
    .scorm-player-toolbar__right {
        display: flex;
        align-items: center;
        gap: 12px;
    }

    .scorm-exit-icon {
        width: 1em;
        height: 1em;
        vertical-align: middle;
        margin-right: 0.5em;
        fill: currentColor;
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
            border: 0;
        }
    }
</style>
