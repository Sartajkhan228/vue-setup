<script setup>
import logo from '../assets/images/logo.png'
</script>

<template>
<header>
    <div class="">
        <div class="border bg-green-300 md:px-4 py-2 rounded-lg w-full mx-auto flex items-center justify-between">
            <div class="w-14">
                <img :src="logo" alt="logo">
            </div>
            <div class="font-semibold text-md text-gray-900 hidden md:block">
                <ul class="flex items-center justify-center gap-5">
                    <li>about</li>
                    <li>contact</li>
                    <li>learn more</li>
                </ul>
            </div>
            <form class="border md:px-4 rounded-full bg-white overflow-hidden flex flex-nowrap">
                <input type="text" id="search" name="search" v-model="search" placeholder="Search" class="outline-none md:px-4">
                <button type="submit" class="md:px-4 py-2 bg-gray-300 translate-x-5">🔍</button>
            </form>
        </div>
    </div>
</header>
</template>

