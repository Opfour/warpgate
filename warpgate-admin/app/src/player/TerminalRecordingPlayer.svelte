<script lang="ts">
import { onDestroy, onMount } from 'svelte'
import { Terminal } from 'xterm'
import { SerializeAddon } from 'xterm-addon-serialize'

export let url: string

let containerElement: HTMLDivElement

const COLOR_NAMES = [
    'black', 'red', 'green', 'yellow', 'blue', 'magenta', 'cyan', 'white',
    'brightBlack', 'brightRed', 'brightGreen', 'brightYellow', 'brightBlue', 'brightMagenta', 'brightCyan', 'brightWhite',
]

const theme = {
    foreground: '#ffcb83',
    background: '#262626',
    cursor: '#fc531d',
}
const colors = [
    '#000000',
    '#c13900',
    '#a4a900',
    '#caaf00',
    '#bd6d00',
    '#fc5e00',
    '#f79500',
    '#ffc88a',
    '#6a4f2a',
    '#ff8c68',
    '#f6ff40',
    '#ffe36e',
    '#ffbe55',
    '#fc874f',
    '#c69752',
    '#fafaff',
]
for (let i = 0; i < COLOR_NAMES.length; i++) {
    theme[COLOR_NAMES[i]] = colors[i]
}

interface SizeEvent { time: number, cols: number, rows: number }
interface DataEvent { time: number, data: string }
interface SnapshotEvent { time: number, snapshot: string }

let seekInputPosition = 0
let duration = 0
let resizeObserver: ResizeObserver
let events: (SizeEvent | DataEvent | SnapshotEvent)[] = []
const term = new Terminal()
const serializeAddon = new SerializeAddon()

onMount(async () => {
    term.loadAddon(serializeAddon)
    term.open(containerElement)
    term.write('Hello from \x1B[1;3;31mxterm.js\x1B[0m $ ')

    term.options.theme = theme
    term.options.scrollback = 0

    fitSize()
    resizeObserver = new ResizeObserver(fitSize)
    resizeObserver.observe(containerElement)

    const data = await fetch(url).then(r => r.text())
    for (const line of data.split('\n')) {
        addData(JSON.parse(line))
    }
})

function addData (data) {
    if (data.version) {
        duration = Math.max(duration, data.time)
        events.push({
            time: data.time,
            cols: data.width,
            rows: data.height,
        })
    }
    if (data instanceof Array) {
        duration = Math.max(duration, data[0])
        events.push({
            time: data[0],
            data: data[2],
        })
    }
}

let metricsCanvas: HTMLCanvasElement
function fitSize () {
    metricsCanvas ??= document.createElement('canvas')
    const context = metricsCanvas.getContext('2d')!
    context.font = '10px ' + term.options.fontFamily ?? 'monospace'
    const metrics = context.measureText('abcdef')

    const fontWidth = containerElement.clientWidth / term.cols
    term.options.fontSize = fontWidth / (metrics.width / 6) * 10
}

let seekPromise = Promise.resolve()

async function seek (time) {
    seekPromise = seekPromise.then(() => _seekInternal(time))
    await seekPromise
}

async function _seekInternal (time) {
    let nearestSnapshot: SnapshotEvent|null = null

    for (const event of events) {
        if (event.time > time) {
            break
        }
        if ('snapshot' in event) {
            nearestSnapshot = event
        }
    }

    let index = nearestSnapshot ? events.indexOf(nearestSnapshot) : 0
    let lastSize = { cols: term.cols, rows: term.rows }

    for (let i = 0; i <= index; i++) {
        let event = events[i]
        if ('cols' in event) {
            lastSize = { cols: event.cols, rows: event.rows }
        }
    }

    resize(lastSize.cols, lastSize.rows)

    let output = ''

    async function flush () {
        await new Promise<void>(r => term.write(output, r))
        output = ''
    }

    for (let i = index; i < events.length; i++) {
        let shouldSnapshot = false
        let event = events[i]
        if (event.time > time) {
            break
        }
        if ('snapshot' in event) {
            output += '\x1bc' + event.snapshot
        }
        if ('cols' in event) {
            await flush()
            resize(event.cols, event.rows)
            shouldSnapshot = true
        }
        if ('data' in event) {
            output += event.data
        }

        shouldSnapshot ||= output.length > 1000

        if (shouldSnapshot) {
            await flush()
            events.splice(i + 1, 0, {
                time: event.time,
                snapshot: serializeAddon.serialize(),
            })
            i++
        }
    }

    await flush()
}

function resize (cols, rows) {
    if (term.cols === cols && term.rows === rows) {
        return
    }
    term.resize(cols, rows)
    fitSize()
}

onDestroy(() => resizeObserver?.disconnect())
</script>

<div
    class="container"
    style="background-color: {theme.background}"
    bind:this={containerElement}
></div>

<input
    class="w-100"
    type="range"
    min="0" max="100" step="0.001"
    bind:value={seekInputPosition}
    on:input={() => seek(duration * seekInputPosition / 100)} />

<style lang="scss">
    @import "../../node_modules/xterm/css/xterm.css";

    .container {
        padding: 5px;
        border-radius: 3px;
        overflow: hidden;
    }
</style>
