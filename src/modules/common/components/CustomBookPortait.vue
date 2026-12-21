<template>
  <div class="bg[book.book_cover_url]">
    <!-- <img :src="" :alt="book.book_title" /> -->
  </div>
</template>

<script setup lang="ts">
import type { Book } from "@/modules/home/interfaces/book.interface";

interface Props {
  book: Book;
}

defineProps<Props>();
</script>
