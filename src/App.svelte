<script>
import { gsap } from "gsap";
import { onMount } from "svelte";
import TextPlugin from "gsap/TextPlugin";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(TextPlugin, ScrollTrigger);

let isModalOpen = false;

const openModal = () => {
  isModalOpen = true;
};

const closeModal = () => {
  isModalOpen = false;
};

onMount(() => {
  gsap.to("#img1", {
    duration: 2,
    repeat: -1,
    yoyo: true,
    x: 5,
    y: 20,
    rotate: -10,
  });
  gsap.to("#img2", {
    duration: 2,
    repeat: -1,
    yoyo: true,
    y: 30,
    rotate: -15,
  });
  gsap.to("#img3", {
    duration: 3,
    repeat: -1,
    yoyo: true,
    x: 15,
    y: -30,
    rotate: 1-50,
  });
  gsap.from("#img4", {
    y: 50,
    duration: 2,
    opacity: 0,
  });
  gsap.from("#abo", {
    scrollTrigger: {
      trigger: "#abo",
      start: "top 80%",
    },
    x: -50,
    duration: 3,
    opacity: 0,
  });
  gsap.to("#text1", {
     duration: 4,
  text: {
    value: "Hello I'm"  
  },
  ease: "power2.out"
});
gsap.from("#pro", {
    scrollTrigger: {
      trigger: "#pro",
      start: "top 80%",
    },
    y: 50,
    duration: 3,
    opacity: 0,
});
gsap.from("#pro_text", {
    scrollTrigger: {
      trigger: "#pro_text",
      start: "top 80%",
    },
    x: 50,
    duration: 3,
    opacity: 0,
});
});


</script>
<main class="min-h-screen bg-[#0C0E2B] dark:bg-[#0C0E2B] text-slate-900 dark:text-white">
  <header class="fixed inset-x-0 top-0 bg-[#0C0E2B] z-50">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-24">
        <div class="flex items-center gap-4">
          <!-- img 1-->
          <div>
            <img class="rounded-3xl w-24 h-24" src="../img2/Cockatoo.png" alt="">
          </div>
        </div>

        <nav class="hidden md:flex gap-4">
          <button class="text-white-500 px-3 py-2 rounded text-2xl hover:text-blue-600">Home</button>
          <button class="text-white-500 px-3 py-2 rounded text-2xl hover:text-blue-600">About Me</button>
          <button class="text-white-500 px-3 py-2 rounded text-2xl hover:text-blue-600">Projects</button>
        </nav>
        <!-- Contact Button -->
        <div>
          <button on:click={openModal} class="text-xl rounded-full px-4 py-2 bg-blue-600 text-white hover:bg-blue-700">Contact</button>
        </div>
      </div>
    </div>
  </header>

  <!-- Main content  -->
  <section class="pt-24">
<div class="w-full bg-[#170F2F] h-200 pt-30">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-8">
        <div class="flex flex-col md:flex-row items-center gap-30">
          <!-- img-->
          <div class="relative w-fit">
            <img id="img4" class="rounded-3xl" src="../img2/Professional_Headsh2ot_Enhancement.png" alt="">

                <img id="img1" class="w-50 absolute top-[-20%] left-[70%]" src="../img2/svelet(1).png" alt="">
    <img id="img2" class="w-30 absolute top-[90%] left-[-15%]" src="../img2/python.png" alt="">
    <img id="img3" class="w-50 absolute top-[-20%] left-[-30%]" src="../img2/hub200.png" alt="">
          </div>
          <div>
            <h1 id="text1" class="text-6xl font-semibold"></h1>
            <h1 class=" text-[#F2277E] text-5xl font-semibold pt-2">Abdulqder Firas Abdulqder.</h1>
            <p class="mt-4 text-3xl text-slate-700 dark:text-slate-300">
              A web developer who enjoys building clean, fast, and modern digital experiences.  
              I love turning ideas into real projects using the latest web technologies.</p>
          </div>
        </div>
      </div>
  </div>
  </section>
  <div id="abo" class="bg-[#2e2643] p-5 m-5">
    <h1 class="text-4xl font-bold">About me</h1>
    <p class="text-2xl">a passionate web developer and technology enthusiast. I love creating interactive and user-friendly websites, learning new programming languages, and exploring the latest trends in tech.  
I enjoy solving problems, building projects from scratch, and improving my skills every day.  
In my free time, I like reading, gaming, and experimenting with digital design.  
My goal is to combine creativity and functionality to deliver amazing digital experiences.</p>
  </div>
  {#if isModalOpen}
    <div class="fixed inset-0 bg-black/50 flex items-center justify-center z-50" role="presentation" on:click={closeModal}>
      <div class="bg-white dark:bg-slate-800 rounded-lg shadow-2xl p-8 max-w-md w-full mx-4" role="dialog" on:click|stopPropagation>
         <!--content-->
         <div class="flex cflex flex-col-reverse gap-4">
         <a class="hover:text-blue-600 text-2xl" href="https://www.linkedin.com/in/abdulqader-hafiz-kad-b539a823b">linkedin</a>
         <a class="hover:text-blue-600 text-2xl" href="https://www.instagram.com/kad_vii">instagram</a>
         <a class="hover:text-blue-600 text-2xl" href="https://github.com/kadvii">github</a>
         <a class="hover:text-blue-600 text-2xl" href="https://www.behance.net/abdelkaderfiras1">behance</a>
         </div>
      </div>
    </div>
  {/if}
  <!-- projects -->
  <div>
    <h1 class="flex justify-center text-6xl pt-10 text-[#F2277E]">Projects</h1>
    <div class="flex ">
      <img id="pro" class="mx-auto pt-10" src="../img2/Screenshot 2025-11-21 233052.png" alt="">
      <div id="pro_text" class="flex flex-col justify-center px-20 w-1/2 gap-5">
      <h1 class="text-5xl font-semibold">To Do List</h1>
      <p class="text-3xl gap-5">Type your tasks below and click "Add" to save them. Click a task to mark it as done, or double-click to remove it.</p>
      </div>
    </div>
  </div>
  <!-- footer -->
  <dir>
    <footer class="relative mt-20 bg-gray-900 px-4 pt-20">
  <nav aria-label="Footer Navigation" class="mx-auto mb-10 flex max-w-lg flex-col gap-10 text-center sm:flex-row sm:text-left sm:justify-center ">
    <a href="" class="hover:text-blue-600 text-2xl">07810771804</a>
    <a class="hover:text-blue-600 text-2xl" href="https://www.linkedin.com/in/abdulqader-hafiz-kad-b539a823b">linkedin</a>
         <a class="hover:text-blue-600 text-2xl" href="https://www.instagram.com/kad_vii">instagram</a>
         <a class="hover:text-blue-600 text-2xl" href="https://github.com/kadvii">github</a>
         <a class="hover:text-blue-600 text-2xl" href="https://www.behance.net/abdelkaderfiras1">behance</a>
         <a class="hover:text-blue-600 text-2xl" href="mailto:kadvii14@gmail.com">kadvii14@gmail.com</a>
  </nav>
  <p class="py-10 text-center text-gray-300"></p>
</footer>
  </dir>
</main>
