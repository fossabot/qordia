<script setup lang="ts">
import { computed } from 'vue';

import type { DemoControls } from '../../src/demo/demo';
import { DESKS, WINDOWS, type Window } from '../../src/demo/desks';
import ChannelDot from './ChannelDot.vue';

const { controls } = defineProps<{ controls: DemoControls }>();
const { demo, open, pick, join } = controls;

const CHANNELS = [1, 2, 3];
const ROWS = DESKS.flatMap(({ rows, chart }) => rows.map((row) => ({ ...row, chart })));

/** The points of the chart of `past`, in a box of 300 by 78. */
function line(past: number[]): string {
  const low = Math.min(...past);
  const height = Math.max(...past) - low;
  const step = 300 / (past.length - 1);
  return past
    .map((value, at) => `${String(at * step)},${String(74 - ((value - low) / height) * 70)}`)
    .join(' ');
}

/** What a cord can join, from the top down. The third window's comes in above the second one. */
const ENDS = ['one', 'three', 'two', 'page'] as const;

/** The cords of each channel, each from something on it to the next thing down that is too. */
const cords = computed(() =>
  CHANNELS.flatMap((channel) => {
    const on = ENDS.filter((end) => (end === 'page' ? 1 : demo.on[end]) === channel);
    const said = demo.flash > 0 && demo.on.one === channel;
    return on.slice(1).map((to, at) => ({ from: on[at] ?? to, to, channel, said }));
  }),
);
/** The cord that joins the third window, if one does. */
const third = computed(() =>
  cords.value.find(({ from, to }) => from === 'three' || to === 'three'),
);

/** Brings `window` to the front, as its button in the dock does. */
function raise(window: Window): void {
  document.getElementById(`window-${window}`)?.focus();
}
</script>

<template>
  <section class="desk" aria-label="A desk to try">
    <div class="choice">
      <span class="soft">Try it as</span>
      <button
        v-for="desk in DESKS"
        :key="desk.name"
        type="button"
        :aria-pressed="desk.name === demo.desk.name"
        @click="open(desk)"
      >
        {{ desk.name }}
      </button>
    </div>

    <div class="stage">
      <div
        v-for="window in WINDOWS"
        :id="`window-${window}`"
        :key="window"
        class="window"
        :class="window"
        role="group"
        tabindex="-1"
        :aria-label="demo.desk.titles[window]"
      >
        <div class="title">
          <button
            type="button"
            class="channel"
            :popovertarget="`channels-${window}`"
            :aria-label="`${demo.desk.titles[window]} is on channel ${String(demo.on[window])}. Change channel`"
          >
            <ChannelDot :channel="demo.on[window]" />
          </button>
          {{ demo.desk.titles[window] }}
          <svg width="74" height="10" viewBox="0 0 74 10" aria-hidden="true">
            <path d="M0 5.5h10M32.5 .5h9v9h-9zM64 .5l9 9M73 .5l-9 9" />
          </svg>
          <div
            :id="`channels-${window}`"
            popover
            class="menu"
            role="group"
            :aria-label="`Channel of ${demo.desk.titles[window]}`"
          >
            <button
              v-for="channel in CHANNELS"
              :key="channel"
              type="button"
              :aria-pressed="demo.on[window] === channel"
              :popovertarget="`channels-${window}`"
              popovertargetaction="hide"
              @click="join(window, channel)"
            >
              <ChannelDot :channel="channel" aria-hidden="true" /> Channel {{ channel }}
            </button>
          </div>
        </div>
        <div v-if="window === 'one'" class="scroll">
          <table>
            <thead>
              <tr>
                <th v-for="column in demo.desk.columns" :key="column" scope="col">{{ column }}</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="{ id, cells } in demo.desk.rows" :key="id">
                <td>
                  <button type="button" :aria-pressed="id === demo.picked" @click="pick(id)">
                    {{ id }}
                  </button>
                </td>
                <td v-for="cell in cells" :key="cell">{{ cell }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        <!-- Each has the view of every row of both desks, so that a click never changes its height. -->
        <div v-else-if="window === 'two'" class="views">
          <div
            v-for="{ id, past, note, chart } in ROWS"
            :key="id"
            class="view chart"
            :class="{ away: id !== demo.shown.two }"
          >
            <p class="name">{{ id }}</p>
            <svg
              viewBox="0 0 300 78"
              preserveAspectRatio="none"
              role="img"
              :aria-label="`${id}, ${chart}`"
            >
              <polyline :points="line(past)" />
            </svg>
            <p class="note">{{ note }}</p>
          </div>
        </div>
        <div v-else class="views">
          <div
            v-for="{ id, lines } in ROWS"
            :key="id"
            class="view"
            :class="{ away: id !== demo.shown.three }"
          >
            <p class="name">{{ id }}</p>
            <ul :class="{ tight: lines.length > 4 }">
              <li v-for="{ left, right, tone } in lines" :key="left" :class="tone">
                <span>{{ left }}</span> <span>{{ right }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <p class="status" role="status">{{ demo.said }}</p>

      <p class="page"><ChannelDot :channel="1" /> This page</p>
      <div class="dock" role="group" aria-label="Dock">
        <button
          v-for="window in WINDOWS"
          :key="window"
          type="button"
          :aria-label="`${demo.desk.titles[window]}, open`"
          @click="raise(window)"
        >
          {{ demo.desk.titles[window].charAt(0) }}
        </button>
      </div>

      <i
        v-for="{ from, to, channel, said } in cords"
        :key="`${from} ${to} ${said ? String(demo.flash) : ''}`"
        class="cord"
        :class="[`from-${from}`, `to-${to}`, { said }]"
        :data-channel="channel"
        aria-hidden="true"
      />
      <i
        v-if="third"
        :key="third.said ? demo.flash : 0"
        class="cord across"
        :class="{ said: third.said }"
        :data-channel="third.channel"
        aria-hidden="true"
      />
      <!-- The page's own cord, which goes on down its margin to what listens there. -->
      <svg
        class="leaving"
        viewBox="0 0 100 100"
        preserveAspectRatio="none"
        aria-hidden="true"
        data-channel="1"
      >
        <path d="M100 0C100 80 0 20 0 100" />
        <path
          v-if="demo.flash > 0 && demo.on.one === 1"
          :key="demo.flash"
          class="said"
          d="M100 0C100 80 0 20 0 100"
        />
      </svg>
    </div>
  </section>
</template>

<style scoped>
.desk {
  container-type: inline-size;
}

button {
  padding: 0;
  border: 0;
  background: none;
  color: inherit;
  cursor: pointer;
}

.soft {
  color: var(--soft);
}

.choice {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0 14px;
  margin-bottom: 8px;
  font-size: 16px;
}

.choice button {
  min-height: 44px;
  font: 600 16px var(--sans);
}

.choice [aria-pressed='true'] {
  text-decoration: underline 2px;
  text-underline-offset: 5px;
}

/* The windows, with a row between them for the cord to the third, then what was said, and the dock. */
.stage {
  position: relative;
  display: grid;
  grid-template: auto 14px auto auto auto / repeat(2, minmax(0, 1fr));
  column-gap: 20px;
  isolation: isolate;
}

.window {
  display: flex;
  flex-direction: column;
  border-radius: 8px;
  overflow: hidden;
  background: #fff;
  color: #1b1f24;
  font:
    14px/1.4 'Segoe UI Variable Text',
    'Segoe UI',
    system-ui,
    sans-serif;
}

.one {
  grid-area: 1 / 1 / auto / -1;
}

.two {
  grid-area: 3 / 1;
}

.three {
  grid-area: 3 / 2;
}

/* The window in front. */
.window:focus {
  outline: 2px solid #6ea5ff;
  outline-offset: 2px;
}

.title {
  display: flex;
  align-items: center;
  box-sizing: border-box;
  height: 34px;
  padding-right: 12px;
  border-bottom: 1px solid #dfe5e6;
  background: #eef2f2;
  font-size: 13px;
  anchor-scope: --channel;
}

/* Bigger than the dot in it, which is as small as in a real title bar. */
.channel {
  position: relative;
  z-index: 2;
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  anchor-name: --channel;
}

.title svg {
  margin-left: auto;
  fill: none;
  stroke: currentcolor;
}

.menu {
  padding: 4px;
  border: 1px solid #c5cdd3;
  border-radius: 8px;
  background: #fff;
  color: inherit;
  box-shadow: 0 8px 24px rgb(0 0 0 / 28%);
  font-size: 14px;
}

/* Under its dot, or in the middle of the screen in a browser that cannot place it there. */
@supports (top: anchor(bottom)) {
  .menu {
    position: absolute;
    inset: auto;
    top: anchor(--channel bottom);
    left: anchor(--channel left);
    margin: 0 0 0 8px;
  }
}

.menu button {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  min-height: 44px;
  padding: 0 18px 0 10px;
  border-radius: 5px;
}

.menu button:hover {
  background: #eef2f2;
}

.menu [aria-pressed='true'] {
  background: #d8e7fb;
}

table {
  font-size: 14px;
  line-height: 1.4;
  font-variant-numeric: tabular-nums;
}

.window :is(th, td) {
  padding: 0 12px;
  border-bottom: 1px solid #e3e8ee;
  vertical-align: middle;
  white-space: nowrap;
}

.window thead th {
  padding: 8px 12px;
  border-bottom: 1px solid #d0d7de;
  font-weight: 600;
}

.window td {
  height: 45px;
}

tbody tr {
  position: relative;
}

tbody tr:has([aria-pressed='true']) {
  background: #d8e7fb;
}

td button {
  min-height: 44px;
  font: inherit;
}

/* The whole row picks it. */
td button::after {
  position: absolute;
  inset: 0;
  content: '';
}

.views {
  display: grid;
  flex: 1;
}

.views > * {
  grid-area: 1 / 1;
}

.away {
  visibility: hidden;
}

.view {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 12px 16px;
}

.chart {
  justify-content: space-between;
}

.chart svg {
  display: block;
  width: 100%;
  height: 112px;
}

polyline {
  fill: none;
  stroke: #2f7de1;
  stroke-width: 2;
  vector-effect: non-scaling-stroke;
}

.name {
  font-size: 24px;
  line-height: 1.2;
  font-weight: 600;
}

.note,
.dim {
  color: #5a6470;
}

ul {
  font-variant-numeric: tabular-nums;
}

li {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 5px 0;
}

.tight li {
  padding: 2px 0;
}

.ask {
  color: #b42318;
}

.bid {
  color: #1a6b34;
}

.status {
  /* Room for the longest of what is said, so that a click never moves the page. */
  grid-area: 4 / 1 / auto / -1;
  min-height: 3.2em;
  margin-top: 16px;
  line-height: 1.5;
}

/* The page, which has its dot where a window has it. */
.page {
  grid-area: 5 / 1;
  display: flex;
  align-items: center;
  gap: 12px;
  height: 52px;
  margin: 10px 0 34px;
  padding-left: 12px;
  font-size: 15px;
  font-weight: 600;
}

.page > :first-child {
  z-index: 2;
}

/* Qordia's dock as it floats: a grip, and a button for each app with a line under it, as it is open. */
.dock {
  display: flex;
  grid-area: 5 / 1 / auto / -1;
  gap: 4px;
  justify-self: center;
  margin: 10px 0 34px;
  padding: 4px 6px 4px 28px;
  border-radius: 8px;
  background: #1b1d21;
  color: #e6e8eb;
}

.dock::before {
  position: absolute;
  width: 18px;
  height: 44px;
  margin-left: -22px;
  background: radial-gradient(#a5aeb8 1px, transparent 1.5px) center / 6px 6px;
  content: '';
}

.dock button {
  position: relative;
  width: 44px;
  height: 44px;
  border-radius: 6px;
  font:
    600 15px 'Segoe UI Variable Text',
    'Segoe UI',
    system-ui,
    sans-serif;
}

.dock button:hover {
  background: #2f333a;
}

.dock button::after {
  position: absolute;
  bottom: 3px;
  left: calc(50% - 5px);
  width: 10px;
  height: 3px;
  border-radius: 2px;
  background: #6ea5ff;
  content: '';
}

/*
 * A cord leaves one dot to the left, goes down beside the windows and comes back to the next.
 * `--lane` is how far beside them, `--from` how far into its first row it starts, and `--to` how far
 * into the row after its last one it ends.
 */
.cord {
  --lane: 8px;
  --from: 17px;
  --to: 17px;

  z-index: 1;
  box-sizing: border-box;
  grid-column: 1;
  width: calc(var(--lane) + 24px);
  margin: calc(var(--from) - 2px) 0 calc(-2px - var(--to)) calc(-2px - var(--lane));
  border: 4px solid var(--channel);
  border-right: 0;
  border-radius: 14px 0 0 14px;
  pointer-events: none;
}

.cord[data-channel='1'] {
  --lane: 18px;
}

.from-one {
  grid-row-start: 1;
}

.from-three {
  --from: 7px;

  grid-row-start: 2;
}

.from-two {
  grid-row-start: 3;
}

.to-three {
  --to: 7px;

  grid-row-end: 2;
}

.to-two {
  grid-row-end: 3;
}

.to-page {
  --to: 36px;

  grid-row-end: 5;
}

/* The rest of the way to the third window, between the others and down to its dot. */
.across {
  grid-row: 2 / 3;
  width: auto;
  margin: 5px -44px -17px 20px;
  border-right: 4px solid var(--channel);
  border-bottom: 0;
  border-left: 0;
  border-radius: 0 14px 0 0;
}

/* `--reach` is how far left of the desk the page's cord goes, and `--end` how far below it. */
.leaving {
  position: absolute;
  top: calc(100% - 52px);
  right: calc(100% - 22px);
  width: calc(22px + var(--reach));
  height: calc(52px + var(--end));
  overflow: visible;
  pointer-events: none;
}

.leaving path {
  fill: none;
  stroke: var(--channel);
  stroke-linecap: round;
  stroke-width: 4;
  vector-effect: non-scaling-stroke;
}

.said {
  animation: said 700ms ease-out;
}

@keyframes said {
  0%,
  40% {
    border-color: #fff;
    stroke: #fff;
  }
}

@media (prefers-reduced-motion: reduce) {
  .said {
    animation: none;
  }
}

@container (max-width: 700px) {
  .status {
    min-height: 4.5em;
  }
}

@container (max-width: 460px) {
  /* The margin is narrow here, and the page's cord goes down it in line with this one. */
  .cord {
    --lane: 4px;
  }

  .cord[data-channel='1'] {
    --lane: 10px;
  }

  .dock {
    justify-self: end;
  }

  .title svg {
    width: 46px;
  }

  .status {
    min-height: 6em;
  }
}
</style>
