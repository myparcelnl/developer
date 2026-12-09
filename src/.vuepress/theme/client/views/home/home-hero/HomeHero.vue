<template>
  <ContentContainer
    type="fluid"
    class="bg-monstera-500 dark:bg-monstera-700 overflow-hidden py-32 relative text-center">
    <FloepjeBgLeft
      role="none"
      aria-hidden="true"
      class="absolute bottom-0 left-0 select-none w-1/3"
      @dragstart.prevent="null" />

    <FloepjeBgLeft
      role="none"
      aria-hidden="true"
      class="absolute right-0 rotate-180 select-none top-0 w-1/3"
      @dragstart.prevent="null" />

    <ContentContainer class="relative">
      <h1
        class="text-6xl text-white"
        v-text="frontmatter.title" />

      <p
        class="font-display pb-4 text-xl text-zinc-300"
        v-text="frontmatter.subtitle" />

      <MPButtonGroup>
        <MPButton
          v-for="item in frontmatter.actions"
          :key="item.link"
          :variant="item.variant"
          :link="useNavLink(item.link)">
          {{ item.title }}
        </MPButton>
      </MPButtonGroup>

      <div
        v-if="frontmatter.tag"
        class="mt-6">
        <a
          :href="frontmatter.tag.link"
          class="border border-white/40 gap-2 hover:bg-white/10 inline-flex items-center no-link-styles pl-1 pr-3 py-1 rounded-full text-sm text-white transition-colors"
          @click="scrollToAnchor">
          <span
            class="bg-goldfish-500 font-medium px-2 py-0.5 rounded-full shrink-0 text-white whitespace-nowrap"
            v-text="frontmatter.tag.label" />
          <span v-text="frontmatter.tag.text" />
          <Icon
            icon="chevron-right"
            aria-hidden="true" />
        </a>
      </div>
    </ContentContainer>
  </ContentContainer>
</template>

<script lang="ts">
import {usePageFrontmatter} from 'vuepress/client';
import {defineComponent} from 'vue';
import {type MyPaHomepageFrontmatter} from '@mptheme/config.types';
import ContentContainer from '@mptheme/client/views/layout/content-container/ContentContainer.vue';
import {useNavLink} from '@mptheme/client/composables/useNavLink';
import Icon from '@mptheme/client/components/common/icon/Icon.vue';
import MPButton from '@mptheme/client/components/common/button/MPButton.vue';
import MPButtonGroup from '@mptheme/client/components/common/MPButtonGroup.vue';
import FloepjeBgLeft from '@Public/images/floepje_bg_left.svg';

export default defineComponent({
  name: 'HomeHero',
  components: {
    Icon,
    MPButtonGroup,
    MPButton,
    ContentContainer,
    FloepjeBgLeft,
  },

  setup: () => {
    const frontmatter = usePageFrontmatter<MyPaHomepageFrontmatter>();

    /**
     * The router drops a hash on the current page, so scroll to the section here.
     */
    const scrollToAnchor = (event: MouseEvent): void => {
      const link = frontmatter.value.tag?.link ?? '';
      const target = link.startsWith('#') ? document.getElementById(link.slice(1)) : null;

      if (!target) {
        return;
      }

      event.preventDefault();

      const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      target.scrollIntoView({behavior: reduceMotion ? 'auto' : 'smooth', block: 'start'});
      // Move the focus too, so keyboard and screen reader users continue in the section.
      target.focus({preventScroll: true});
    };

    return {
      scrollToAnchor,
      useNavLink,
      frontmatter,
    };
  },
});
</script>
