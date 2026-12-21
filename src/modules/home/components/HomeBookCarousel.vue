<template>
  <div class="grid grid-flow-col grid-rows-2 gap-4">
    <div class="col-span-2 border-4 flex items-end">
      <span class="text-5xl">
        {{ book.book_title }}
      </span>
    </div>

    <div class="col-span-2 border-4">
      <span class="text-gray-500">
        {{ book.book_description }}
      </span>
    </div>

    <div class="row-span-2 border-4">
      <CustomBookPortait
        class="mask-radial-[115%_65%] mask-radial-from-75% mask-radial-at-right"
        :book="book"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import CustomBookPortait from "@/modules/common/components/CustomBookPortait.vue";
import type { Book } from "../interfaces/book.interface";

interface Props {
  book: Book;
}

defineProps<Props>();
</script>
