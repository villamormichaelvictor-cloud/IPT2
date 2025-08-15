<script setup></script>
<template>
  <main class="flex-1 px-4 sm:px-6 lg:px-8 py-6 space-y-8">
    <h1 class="text-2xl font-bold mb-4">Upcoming Events</h1>

    <!-- Event Cards Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <!-- Event Card -->
      <a
        href="event-details.html"
        class="block bg-white rounded-lg shadow hover:shadow-md transition p-5"
      >
        <img
          src="https://images.unsplash.com/photo-1526948128573-703ee1aeb6fa?auto=format&fit=crop&w=800&q=80"
          alt="Event Banner"
          class="w-full h-40 object-cover rounded-md mb-4"
        />
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-lg font-semibold text-gray-800">Tech Innovation Summit</h3>
          <span class="text-xs font-medium bg-indigo-100 text-indigo-600 px-2 py-1 rounded-full"
            >24 Jan</span
          >
        </div>
        <p class="text-sm text-gray-600 mb-4">
          A day of inspiring talks and networking with leaders in technology and innovation.
        </p>
        <div class="flex justify-between items-center text-sm text-gray-500">
          <span class="flex items-center space-x-1">
            <svg
              class="w-4 h-4 text-gray-400"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M17.657 16.657L13.414 12.414A4 4 0 1112.414 11.414l4.243 4.243a1 1 0 01-1.414 1.414z"
              />
            </svg>
            <span>Online</span>
          </span>
          <span>Free</span>
        </div>
      </a>

      <!-- Another Event -->
      <a
        href="event-details.html"
        class="block bg-white rounded-lg shadow hover:shadow-md transition p-5"
      >
        <img
          src="https://images.unsplash.com/photo-1515162305281-8e1971c8c1c4?auto=format&fit=crop&w=800&q=80"
          alt="Event Banner"
          class="w-full h-40 object-cover rounded-md mb-4"
        />
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-lg font-semibold text-gray-800">Art & Culture Fair</h3>
          <span class="text-xs font-medium bg-pink-100 text-pink-600 px-2 py-1 rounded-full"
            >12 Feb</span
          >
        </div>
        <p class="text-sm text-gray-600 mb-4">
          Celebrate creativity through exhibitions, performances, and workshops.
        </p>
        <div class="flex justify-between items-center text-sm text-gray-500">
          <span class="flex items-center space-x-1">
            <svg
              class="w-4 h-4 text-gray-400"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M17.657 16.657L13.414 12.414A4 4 0 1112.414 11.414l4.243 4.243a1 1 0 01-1.414 1.414z"
              />
            </svg>
            <span>Campus Hall</span>
          </span>
          <span>₱150</span>
        </div>
      </a>

      <!-- Another Event -->
      <a
        href="event-details.html"
        class="block bg-white rounded-lg shadow hover:shadow-md transition p-5"
      >
        <img
          src="https://images.unsplash.com/photo-1532635241-17e820acc59f?auto=format&fit=crop&w=800&q=80"
          alt="Event Banner"
          class="w-full h-40 object-cover rounded-md mb-4"
        />
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-lg font-semibold text-gray-800">Green Campus Drive</h3>
          <span class="text-xs font-medium bg-green-100 text-green-600 px-2 py-1 rounded-full"
            >5 Mar</span
          >
        </div>
        <p class="text-sm text-gray-600 mb-4">
          Participate in tree planting and sustainability initiatives.
        </p>
        <div class="flex justify-between items-center text-sm text-gray-500">
          <span class="flex items-center space-x-1">
            <svg
              class="w-4 h-4 text-gray-400"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M17.657 16.657L13.414 12.414A4 4 0 1112.414 11.414l4.243 4.243a1 1 0 01-1.414 1.414z"
              />
            </svg>
            <span>Main Grounds</span>
          </span>
          <span>Free</span>
        </div>
      </a>
    </div>

    <!-- Create Event CTA -->
    <div class="mt-8 bg-white rounded-lg shadow p-6 text-center">
      <h2 class="text-lg font-semibold mb-2">Want to host your own event?</h2>
      <p class="text-sm text-gray-600 mb-4">
        If you can’t find an event you like, create one and invite others to join.
      </p>
      <button class="bg-green-500 text-white px-4 py-2 rounded-md hover:bg-green-600">
        Create Event
      </button>
    </div>
  </main>
</template>
