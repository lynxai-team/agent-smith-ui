<template>
  <div class="flex flex-row h-main">
    <div class="flex flex-col grow h-full overflow-y-auto">
      <div v-if="question?.length == 0 && isReady">
        <ViewAgent :agent="srv.agentSpec.value"></ViewAgent>
      </div>
      <div id="main-output" class="flex flex-col grow overflow-y-auto p-3">
        <template v-if="state.uihistory.length > 0">
          <TurnView v-for="(turn, i) in state.uihistory" :key="i" :turn="turn" :index="i"
            :prev-from="i > 0 ? state.uihistory[i - 1].from : ''" :top-level-agent="topLevelAgent" :is-busy="isBusy"
            :custom-html-tags="customHtmlTags" @restart="confirmRestartAtTurn($event)" />
        </template>
        <div v-if="state.isLoadingModel" class="pl-6 text-semilight">
          Loading {{ state.currentModel.id }} model ...
        </div>
        <div v-if="state.isProcessingPrompt" class="pb-3 pl-3">
          <PromptProcessingProgress :prompt-processing-stats="state.promptProcessingProgress">
          </PromptProcessingProgress>
        </div>
        <div v-if="stream.length > 0">
          <TurnTitle :name="currentAgent" v-if="state.uihistory[state.uihistory.length - 1].from != currentAgent"
            class="pt-3">
          </TurnTitle>
          <template v-if="hasThinking">
            <ThinkingNode :content="stream" custom-id="think" :is-strict="true" :from="currentAgent" class="pl-3">
            </ThinkingNode>
          </template>
          <template v-else>
            <MarkdownRender v-if="uistate.viewMode == 'markdown'" :content="stream" custom-id="main" :typewriter="true"
              :custom-html-tags="customHtmlTags" class="pl-3 mdr" :final="true" :batch-rendering="true"
              :defer-nodes-until-visible="true" :max-live-nodes="320" :live-node-buffer="60" smooth-streaming="auto"
              fade />
            <div v-else-if="uistate.viewMode == 'text'" v-html="stream.replaceAll('\n', '<br />')" class="pl-3"></div>
            <div v-else class="pl-3">
              <pre>{{ stream }}</pre>
            </div>
          </template>
        </div>
        <div v-if="toolCallsState.tcs.length > 0" class="flex flex-col pt-2 pl-4">
          <div v-for="tc in toolCallsState.tcs" class="pb-2">
            <FormatedToolCallInProgress :from="toolCallsState.from" :tool-call-spec="tc" :stream="stream">
            </FormatedToolCallInProgress>
          </div>
        </div>
        <a id="bottom-output" class="mt-3"></a>
      </div>
      <div id="prompt-input" class="px-3 pb-5 flex flex-col z-20">
        <div class="flex flex-wrap gap-3 mb-3" v-if="srv.isReady">
          <div v-for="(v, k) in srv.variables?.required" class="w-[49%] success">
            <SwIftaLabel v-if="k != 'workspace'" :label-for="k" :label="v.description">
              <SwInputText :id="k" v-model="srv.variables.values.required[k]" class="w-full pt-6" />
            </SwIftaLabel>
          </div>
          <div v-for="(v, k) in srv.variables?.optional" class="w-[49%] success">
            <SwIftaLabel v-if="k != 'workspace'" :label-for="k" :label="v.description">
              <SwInputText :id="k" v-model="srv.variables.values.optional[k]" class="w-full pt-6" />
            </SwIftaLabel>
          </div>
          <div v-for="(v, k) in srv?.mcp.servers" class="w-[49%] success">
            <SwIftaLabel v-if="k != 'workspace'" :label-for="k" label="Mcp arguments">
              <SwInputText :id="k" v-model="mcpArgs" class="w-full pt-6" />
            </SwIftaLabel>
          </div>
        </div>
        <div class="flex flex-col" v-if="isReady">
          <!-- div>tps={{ taskEvents.perf.tps }}</div -->
          <AutoTextarea :data="prompt" @update="prompt = $event;" @run="exec()" class="w-full">
          </AutoTextarea>
          <div class="flex flex-row">
            <PromptNavbarLeft></PromptNavbarLeft>
            <div class="flex flex-row justify-end items-center grow">
              <!-- div v-if="prompt.length > 0">
                <button class="btn" @click="applyTemplateToPrompt(prompt, srv, inferOptions)">T</button>
              </div -->
              <div class="text-semilight text-sm mr-2" v-if="srv.isReady">
                <SwPopover ref="modelsPopover">
                  <AgentParamsPicker :agent-spec="srv.agentSpec.value" @end="useAgentSettings($event);">
                  </AgentParamsPicker>
                </SwPopover>
                <button class="btn p-0 hover:sec" @click="modelsPopover.toggle($event);">{{
                  inferOptions.model != "" ?
                    inferOptions.model :
                    srv.agentSpec.value?.model
                }}</button>
              </div>
              <button class="btn flex justify-end p-3" :disabled="state.uihistory.length == 0"
                @click="confirmDelHistory(); toolCallsState.from = ''; toolCallsState.tcs = []"
                :class="(state.uihistory.length == 0 || stream.length > 0) ? 'text-light' : 'text-semilight'">
                <ResetIcon width="24" height="24"></ResetIcon>
              </button>
              <button class="btn flex justify-end p-3"
                :disabled="!taskEvents.isStreaming && toolCallsState.tcs.length == 0"
                @click="srv.cancel(); toolCallsState.from = ''; toolCallsState.tcs = []; taskEvents.isStreaming.value = false"
                :class="stream.length == 0 && toolCallsState.tcs.length == 0 ? 'text-semilight' : ''">
                <StopIcon width="24" height="24"></StopIcon>
              </button>
              <button class="btn flex justify-end p-3" v-if="!srv.isPaused.value" @click="srv.pause()"
                :disabled="!taskEvents.isStreaming && toolCallsState.tcs.length == 0">
                <PauseIcon width="24" height="24"></PauseIcon>
              </button>
              <button class="btn flex justify-end p-3" v-else @click="srv.endPause()">
                <PlayIcon width="24" height="24"></PlayIcon>
              </button>
              <button class="btn flex justify-end p-3" @click="exec()"
                :class="prompt?.length == 0 ? 'text-semilight' : ''">
                <SendIcon width="24" height="24"></SendIcon>
              </button>
            </div>
          </div>
        </div>
      </div>
      <!-- div>
        <pre>{{ state.uihistory }}</pre>
      </div -->
    </div>
    <div id="sidebar-task2" name="sidebar1" class="z-30 flex flex-col h-full 
    border border-l border-r-0 border-y-0 border-lighter" :class="inferenceSidebarWidth">
      <SidebarRightDispatch @goto-turn="jumpToTurn($event)" />
    </div>
  </div>
</template>

<script setup lang="ts">
import type { AgentInferenceOptions, InferenceParams } from '@agent-smith/types';
import { ToolCallSpec, UiHistoryTurn } from '@agent-smith/types';
import { useClientFeatures } from '@agent-smith/wscli';
import type { ParsedNode } from 'markstream-vue';
import MarkdownRender, { CodeBlockNode, createMermaidWorkerFromCDN, enableMermaid, HtmlBlockNode, setCustomComponents, setMermaidWorker } from 'markstream-vue';
import { computed, nextTick, onBeforeMount, onBeforeUnmount, reactive, ref, toRaw, watch } from 'vue';
import AgentParamsPicker from '../components/AgentParamsPicker.vue';
import FormatedToolCallInProgress from '../components/FormatedToolCallInProgress.vue';
import PromptNavbarLeft from '../components/navbars/PromptNavbarLeft.vue';
import PromptProcessingProgress from '../components/PromptProcessingProgress.vue';
import SidebarRightDispatch from '../components/sidebars/SidebarRightDispatch.vue';
import ThinkingNode from '../components/ThinkingNode.vue';
import SwIftaLabel from '../components/vibe/iftalabel/SwIftaLabel.vue';
import SwInputText from '../components/vibe/inputtext/SwInputText.vue';
import SwPopover from '../components/vibe/popover/SwPopover.vue';
import ViewAgent from '../components/ViewAgent.vue';
import { defaultInferenceParams } from '../conf.js';
import { confirm, msg } from '../services/notify.js';
import { useTaskEvents } from '../services/task_events.js';
import { agentHistoryManager, debugInference, inferOptions, onModelsReady, resetCurrentFeature, setCurrentFeature, state, uihistoryManager, uistate } from '../state.js';
import AutoTextarea from '../widgets/AutoTextarea.vue';
import ResetIcon from '../widgets/icons/ResetIcon.vue';
import SendIcon from '../widgets/icons/SendIcon.vue';
import StopIcon from '../widgets/icons/StopIcon.vue';
import TurnTitle from '../widgets/TurnTitle.vue';
import TurnView from '../widgets/TurnView.vue';
import ChartNode from '../components/ChartNode.vue';
import EditorLinkNode from '../components/EditorLinkNode.vue';
import PauseIcon from '../widgets/icons/PauseIcon.vue';
import PlayIcon from '../widgets/icons/PlayIcon.vue';

const props = defineProps({
  name: {
    type: String,
    required: true,
  },
  isAgent: {
    type: Boolean,
    default: false,
  }
});

const customHtmlTags = new Array<string>("chart", "editor");
setCustomComponents("main", {
  code_block: CodeBlockNode, html_block: HtmlBlockNode, chart: ChartNode, editor: EditorLinkNode,
});
setCustomComponents("assistant", {
  code_block: CodeBlockNode, html_block: HtmlBlockNode, chart: ChartNode, editor: EditorLinkNode,
});
enableMermaid();

const isReady = ref(false);
const confirmRestart = ref<number | null>(null);
const modelsPopover = ref();
let maino: HTMLElement | null = null;

const nodes = ref<ParsedNode[]>([]);
const thinkingNodes = ref<ParsedNode[]>([]);
const hasThinking = ref(false);
const currentAgent = ref(props.name);
const topLevelAgent = props.name;
//const customHtmlTags = new Array<string>("think");
//const toolCallRequest = ref(false);
const toolCallsState = reactive<{ tcs: Array<ToolCallSpec>, from: string }>({
  tcs: [],
  from: "",
});

const stream = ref("");
const taskEvents = useTaskEvents(
  // @ts-ignore
  stream, scrollOutput, nodes, thinkingNodes, toolCallsState, hasThinking, currentAgent
);
const mcpArgs = ref("");
//const tps = ref(0);

const srv = useClientFeatures({
  ...taskEvents.events,
  defaultInferenceParams: defaultInferenceParams,
});

const prompt = ref("");
const question = ref("");
const nUserInteraction = ref(0);

async function exec() {
  //console.log("EXEC");
  currentAgent.value = props.name;
  //view.value = "conversation";
  state.isLoadingModel = true;
  nUserInteraction.value++;
  const p = prompt.value;
  //console.log("Infer options:", inferOptions);
  const opts: AgentInferenceOptions & Record<string, any> = toRaw(inferOptions);
  //console.log("OPTS", opts);
  prompt.value = "";
  let pr = p;
  if (uistate.value.saveLastPrompt) {
    uistate.value.lastPrompt = p ?? "";
  }
  //state.history = state.uihistory;
  if (nUserInteraction.value < 2) {
    // conversation starts
    question.value = p;
    pr = srv.agentSpec.value.prompt.replace("{prompt}", p);
    agentHistoryManager.reset();
    uihistoryManager.newTurn("user", props.name, 0, { user: pr });
    agentHistoryManager.newTurn("user", props.name, { user: pr });
    opts.history = [];
  } else {
    if (srv.agentSpec.value?.workflow) {
      // remove inline workflows for agentic turns
      delete srv.agentSpec.value.workflow
    }
    // conversation continues
    opts.history = [...toRaw(agentHistoryManager.mainAgent.history)];
    uihistoryManager.newTurn("user", props.name, state.history.length - 1, { user: pr });
    agentHistoryManager.newTurn("user", props.name, { user: pr });
  }
  //state.history.push({ user: pr });
  nodes.value = [];
  thinkingNodes.value = [];
  nextTick(() => {
    setMainHeight();
    scrollOutput(true, 50);
  });
  //console.log("HIST", toRaw(opts.history));
  //taskEvents.onTaskStart();
  /*const tid = setInterval(() => {
    tps.value = taskEvents.perf.tps.value;
    console.log("TPS", tps.value)
  }, 500);*/
  if (debugInference.value) {
    opts.debug = true
  } else {
    opts.verbose = true
  }
  if (mcpArgs.value.length > 0) {
    opts.mcpArgs = [mcpArgs.value]
  }
  // builtin var
  if (srv?.variables?.required) {
    for (const k of Object.keys(toRaw(srv.variables.required))) {
      //console.log("K", k, srv?.agentSpec?.value?.name)
      if (k == "workspace") {
        if (!state?.currentWorkspace?.name) {
          msg.warn("Workspace required", `To run ${srv.agentSpec.value.name} a workspace must be set`)
          prompt.value = question.value;
          uihistoryManager.reset();
          state.isLoadingModel = false;
          return
        }
        srv.variables.values.required[k] = state.currentWorkspace.path;
      }
    }
  }
  if (!opts?.params) {
    opts.params = {}
  } else {
    for (const [k, v] of Object.entries(opts.params)) {
      if (v === undefined || v === null) {
        delete opts.params[k]
      }
    }
  }
  //console.log("OPTS PARAMS", opts.params);
  //if (state.backends[inferOptions.backend].type == "llamacpp") {
  opts.return_progress = true;
  //} else {
  if (opts.params?.chat_template_kwargs) {
    /*if (opts.params.extra?.reasoning_effort) {
      opts.reasoning = {
        "effort": opts.params.extra.reasoning_effort,
      }
    }*/
    if (!opts.params.chat_template_kwargs?.enable_thinking) {
      opts.reasoning = {
        "effort": "xhigh",
      }
    }
    if (opts.params.chat_template_kwargs?.reasoning_effort) {
      opts.reasoning = {
        "effort": opts.params.chat_template_kwargs.reasoning_effort,
      }
    }
    //delete opts.params.chat_template_kwargs
  }
  //}
  //console.log("RUN", opts);
  await srv.executeAgent(p, opts);
  //taskEvents.onTaskEnd();
  //clearInterval(tid);
  nUserInteraction.value++;
  scrollOutput(true, 50);
}

async function loadTask() {
  // reset opts
  inferOptions.params = defaultInferenceParams;
  inferOptions.model = "";
  inferOptions.backend = "";
  inferOptions.propagateBackend = false;
  inferOptions.propagateModel = false;
  inferOptions.propagateInferParams = false;
  inferOptions.useAgentSettings = false;
  //console.log("Load task", props.name);
  await srv.load(props.name, props.isAgent);
  //console.log("AS", toRaw(srv.agentSpec.value));
  let hasSettings = props.name in state.agentsSettings;
  let m = "";
  //console.log("LOAD T OPTS", inferOptions.params);
  if (hasSettings) {
    for (const [k, v] of Object.entries(state.agentsSettings[props.name])) {
      //console.log("S", k, v)
      if (k == "model") {
        inferOptions.model = v;
        state.currentModel = v;
        m = v;
      } else if (k == "backend") {
        inferOptions.backend = v
      } else if (k == "props") {
        if (v?.propagateModel) {
          inferOptions.propagateModel = v.propagateModel
        }
        if (v?.propagateBackend) {
          inferOptions.propagateBackend = v.propagateBackend
        }
        if (v?.propagateInferParams) {
          inferOptions.propagateInferParams = v.propagateInferParams
        }
        if (v?.useAgentSettings) {
          inferOptions.useAgentSettings = v.useAgentSettings
        }
      } else {
        inferOptions.params[k] = v
      }
    }
  }
  else if (srv.agentSpec.value?.inferParams) {
    for (const [k, v] of Object.entries(srv.agentSpec.value.inferParams)) {
      inferOptions.params[k] = v
    }
  }
  //console.log("LOAD T OPTS END", inferOptions.params);
  const b = inferOptions?.backend ?? uistate.value.backend;
  state.onReady.then(() => {
    //console.log("B", b);
    //console.log("M", state.models)
    onModelsReady.then(() => {
      if (b in state.models) {
        if (m.length > 0) {
          inferOptions.model = state.models[b][m].id;
          state.currentModel = state.models[b][m];
        }
        if (state.currentModel?.id == "") {
          state.currentModel = state.models[b][srv.agentSpec.value.model];
        }
      } else {
        console.log(`Backend ${b} is down, can't load models`)
      }
    })
  });
  setCurrentFeature(props.name, "agent");
  if (uistate.value.saveLastPrompt) {
    prompt.value = uistate.value?.lastPrompt ?? "";
  }
  isReady.value = true;
};

function restartAtTurn(n: number) {
  //console.log("Restart at", n);
  taskEvents.resetStream();
  if (n <= 1) {
    prompt.value = n == 1 ? question.value : "";
    question.value = "";
    state.uihistory = [];
    state.history = [];
    confirmRestart.value = null;
    nUserInteraction.value = 0;
    return
  }
  prompt.value = state.uihistory[n - 1].user ?? "";
  const at = state.uihistory[n - 1].agentTurn;
  state.uihistory = state.uihistory.slice(0, n - 1);
  agentHistoryManager.mainAgent.history = agentHistoryManager.mainAgent.history.slice(0, n - 1);
  console.log("Restart n", n - 1, "at", at);
  if (at > 0) {
    state.history = state.history.slice(0, n - 1);
  } else {
    state.history = [state.history[0]];
  }
  confirmRestart.value = null;
  nUserInteraction.value = n;
}

function useAgentSettings(data: {
  params: InferenceParams,
  model: string,
  backend: string,
  propagateModel: boolean,
  propagateBackend: boolean,
  propagateInferParams: boolean;
}) {
  //console.log("AGENT SETTINGS PARAMS", data.params);
  inferOptions.params = data.params;
  inferOptions.model = data.model;
  inferOptions.backend = data.backend;
  inferOptions.propagateBackend = data.propagateBackend;
  inferOptions.propagateModel = data.propagateModel;
  inferOptions.propagateInferParams = data.propagateInferParams;
  state.currentModel = state.backends[data.backend]?.type == "openai" ? { id: data.model, ctx: 8192, status: "", hasVision: false } :
    state.models[data.backend][data.model];
  modelsPopover.value.toggle();
}

function confirmDelHistory() {
  confirm("Start a new conversation?", "Remove this conversation history and start a new one",
    async () => {
      taskEvents.resetStream();
      state.history = [];
      state.uihistory = [];
      agentHistoryManager.reset();
      restartAtTurn(-1)
    }
  )
}

function confirmRestartAtTurn(i: number) {
  confirm(`Restart at turn ${i}?`, `This will reset conversation history to turn ${i}`,
    async () => {
      taskEvents.resetStream();
      restartAtTurn(i)
    }
  )
}

function scrollOutput(nosmooth: boolean = true, delay = 0) {
  if (!uistate.value.autoscroll) { return }
  if (!maino) {
    maino = document.getElementById('bottom-output')!;
  }
  const p: ScrollIntoViewOptions = { block: "end", inline: "nearest" };
  if (nosmooth) {
    p.behavior = "instant"
  } else {
    p.behavior = "smooth"
  }
  if (delay > 0) {
    setTimeout(() => {
      // @ts-ignore
      maino.scrollIntoView(p);
    }, delay);
  } else {
    maino.scrollIntoView(p);
  }
}

function load() {
  if (state.isReady) {
    loadTask()
  } else {
    state.onReady.then(r => loadTask())
  }
}

function setMainHeight() {
  // @ts-ignore
  const offsetHeight = document.getElementById('prompt-input').offsetHeight
  const maino = document.getElementById('main-output')!;
  maino.style.height = `calc(100% - ${offsetHeight}px)`;
}

function jumpToTurn(i: number) {
  //console.log("GOTO", i);
  const o: ScrollIntoViewOptions = { block: "start", inline: "nearest", behavior: "smooth" };
  const a = `turn-${i}`;
  const el = document.getElementById(a)!;
  el.scrollIntoView(o)
}

const isBusy = computed(() => taskEvents.isStreaming.value || state.isProcessingPrompt);

const inferenceSidebarWidth = computed(() => {
  if (uistate.value.inferenceSidebar == 'full') {
    return 'min-w-[20rem]'
  } else if (uistate.value.inferenceSidebar == 'mini') {
    return 'min-w-[5rem]'
  }
  return 'hidden'
})

onBeforeMount(() => {
  load();
});

onBeforeUnmount(() => resetCurrentFeature())

watch(props, () => {
  if (props.name != srv.agentSpec.value?.name) {
    //console.log("W", props.name, srv.agentSpec.value?.name)
    isReady.value = false;
    resetCurrentFeature();
    taskEvents.resetStream();
    srv.isReady.value = false;
    load()
  };
});
/*watch(prompt, () => {
  setMainHeight();
  //console.log("PR", offsetHeight, "/", maino.offsetHeight)
})*/
</script>

<style lang="sass" scoped>
.opened.sw-sidebar
  width: 20rem

.paragraph-node
  margin: 0 !important
</style>