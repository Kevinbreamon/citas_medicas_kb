<script setup>
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
import { Link } from '@inertiajs/vue3';
</script>

<template>
  <div class="h-10 w-full bg-black"></div>
  <div class="flex min-h-screen px-6 flex-col items-center bg-white pt-12">

    <div class="mt-8 flex justify-center">
      <Link href="/">
        <img
          src="https://sdmntprnorthcentralus.oaiusercontent.com/files/00000000-9b30-622f-861c-673122e3e078/raw?se=2025-09-20T22%3A09%3A06Z&sp=r&sv=2024-08-04&sr=b&scid=1ec26952-0a17-5f90-830a-3ca9e54d9a9d&skoid=e9d2f8b1-028a-4cff-8eb1-d0e66fbefcca&sktid=a48cca56-e6da-484e-a814-9c849652bcb3&skt=2025-09-20T19%3A27%3A22Z&ske=2025-09-21T19%3A27%3A22Z&sks=b&skv=2024-08-04&sig=skmXHwDoi3yTc7qIN3pImXSx3yVtU7QXhvOz4IGkKok%3D"
          alt="Logo KB Citas Médicas"
          class="w-36 h-auto"
        />
      </Link>
    </div>

    <div class="mt-6 w-full overflow-hidden bg-white px-6 border border-gray-200 py-4 sm:max-w-md sm:rounded-lg">
      <slot />
    </div>
  </div>
</template>

