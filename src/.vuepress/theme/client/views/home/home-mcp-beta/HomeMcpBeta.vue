<template>
  <section
    :id="anchor"
    tabindex="-1"
    class="border gap-6 grid lg:gap-10 lg:grid-cols-2 lg:p-10 md:p-8 outline-none p-6 rounded-xl scroll-mt-24"
    :aria-labelledby="headingId">
    <div class="flex flex-col items-start">
      <Badge class="font-medium mb-3">
        {{ label }}
      </Badge>

      <h2
        :id="headingId"
        class="pb-0"
        v-text="title" />

      <p v-text="text" />

      <ul
        v-if="points?.length"
        class="gap-2 grid list-none mb-6 pl-0">
        <li
          v-for="point in points"
          :key="point"
          class="flex gap-2 items-start">
          <Icon
            icon="chevron-right"
            class="mt-1 text-goldfish-500" />
          <span v-text="point" />
        </li>
      </ul>

      <MPButton
        class="mt-auto"
        variant="primary"
        :link="{text: buttonText, link}" />
    </div>

    <ul
      v-if="diagram?.length"
      class="flex flex-col gap-2 list-none my-auto pl-0">
      <template
        v-for="(step, index) in diagram"
        :key="step.title">
        <li
          v-if="index > 0"
          role="none"
          aria-hidden="true"
          class="flex justify-center text-2xl text-goldfish-500">
          <Icon
            icon="chevron-right"
            class="rotate-90" />
        </li>

        <li class="border flex gap-4 items-center px-5 py-4 rounded-xl">
          <Icon
            v-if="step.icon"
            :icon="step.icon"
            aria-hidden="true"
            class="!text-goldfish-500 h-9 items-center justify-center shrink-0 text-2xl w-9" />
          <img
            v-else-if="step.image"
            :src="withBase(step.image)"
            alt=""
            aria-hidden="true"
            class="h-9 shrink-0 w-9" />
          <span>
            <strong
              class="block font-display text-lg"
              v-text="step.title" />
            <span
              v-if="step.subtitle"
              class="dark:text-zinc-400 text-sm text-zinc-500"
              v-text="step.subtitle" />
          </span>
        </li>
      </template>
    </ul>
  </section>
</template>

<script lang="ts">
import {withBase} from 'vuepress/client';
import {type PropType, defineComponent} from 'vue';
import Badge from '@mptheme/client/components/global/Badge.vue';
import Icon from '@mptheme/client/components/common/icon/Icon.vue';
import MPButton from '@mptheme/client/components/common/button/MPButton.vue';

export default defineComponent({
  name: 'HomeMcpBeta',
  components: {
    Badge,
    Icon,
    MPButton,
  },

  props: {
    /**
     * The id of the section, so the hero tag can link to it.
     */
    anchor: {
      type: String,
      default: 'mcp-beta',
    },

    label: {
      type: String,
      required: true,
    },

    title: {
      type: String,
      required: true,
    },

    text: {
      type: String,
      required: true,
    },

    points: {
      type: Array as PropType<string[]>,
      default: () => [],
    },

    buttonText: {
      type: String,
      required: true,
    },

    link: {
      type: String,
      required: true,
    },

    diagram: {
      type: Array as PropType<{title: string; subtitle?: string; icon?: string; image?: string}[]>,
      default: () => [],
    },
  },

  setup: (props) => {
    return {
      withBase,
      headingId: `${props.anchor}-title`,
    };
  },
});
</script>
