<script lang="ts" setup>
import ButtonComponent from '@/Components/UI/ButtonComponent.vue'
import HeroComponent from '@/Components/HeroComponent.vue'
import ConditionsCard from '@/Components/UI/ConditionsCard.vue'
import DailyCard from '@/Components/UI/DailyCard.vue'
import HourlyCard from '@/Components/UI/HourlyCard.vue'
import { getLocation, getWeather } from '@/Composables/GetWeatherData.ts'
import { computed, type Ref, ref, type UnwrapRef, watch } from 'vue'
import type { GeolocationResults, Location, LocationArray, WeatherData } from '@/Types/API.ts'
import { getWeatherIcon } from '@/Composables/weatherCodes.ts'
import { format } from 'date-fns'

interface Props {
  metric: boolean
}
const props = defineProps<Props>()

watch(
  () => props.metric,
  () => {
    if (locationObject.value) {
      selectLocation(locationObject.value)
    }
  },
)

const emit = defineEmits(['error'])

const speedUnit = computed(() => (props.metric ? ' km/h' : ' mph'))
const volUnit = computed(() => (props.metric ? ' mm' : ' in'))

const searchField = ref()
const results = ref<LocationArray>()
const error = ref<String>()
const showDropdown = computed(() => (results.value ? results.value.length > 0 : false))
const weather: Ref<UnwrapRef<WeatherData> | null> = ref(null)
const current = computed(() => weather.value?.current)
const hourly = computed(() => weather.value?.hourly)
const daily = computed(() => weather.value?.daily)
const locationObject = ref()
const myLocation = ref()
const todaysDate = computed(() =>
  current.value
    ? new Date(current.value.time).toLocaleDateString('en-GB', {
        weekday: 'long',
        month: 'short',
        day: 'numeric',
        year: 'numeric',
      })
    : null,
)

const currentDateTime = computed(
  () => new Date(current.value ? current.value.time : new Date().getTime()),
)
const loading = ref(true)

const isItDayTime = computed(() => (current.value ? current.value.is_day : false))

const promises = [searchLocation, selectLocation]

Promise.allSettled(promises).then(() => {
  loading.value = false
})

async function searchLocation() {
  if (searchField.value) {
    let data: GeolocationResults
    try {
      data = await getLocation(searchField.value)
      results.value = data.results
      error.value = undefined
    } catch (e: unknown) {
      error.value = e instanceof Error ? e.message : 'Unknown error'
      results.value = []
    }
  } else {
    error.value = 'Please enter a location'
  }
}

async function selectLocation(location: Location) {
  locationObject.value = location
  searchField.value = `${location.name}, ${location.country_code}`
  myLocation.value = searchField.value
  results.value = undefined
  loading.value = true
  await getWeather(location.latitude, location.longitude, emit, props.metric).then((data) => {
    if (!data) {
    } else {
      weather.value = data
    }
    loading.value = false
  })
}
</script>

<template>
  <div class="w-full flex flex-col md:flex-row justify-center gap-4 md:h-14 lg:mb-12 mb-8">
    <div
      class="items-center bg-neutral-700 text-neutral-0 relative rounded-xl md:basis-lg grow lg:max-w-131.5 px-6 py-4 flex flex-row gap-4 justify-start focus-within:ring-2 focus-within:ring-blue-500/80"
    >
      <img alt="search" class="size-5" src="/images/icon-search.svg" />
      <input
        v-model="searchField"
        class="grow focus:outline-hidden font-medium text-preset-5m"
        placeholder="Search for a place"
        type="text"
      />
      <span v-if="error" class="text-red-500">{{ error }}</span>
      <!--      Search Results Dropdown-->
      <ul
        v-if="showDropdown"
        class="bg-neutral-700 text-neutral-0 px-6 py-4 absolute left-0 right-0 top-full mt-2 z-50 overflow-hidden rounded-xl"
      >
        <li v-for="result in results" :key="result.latitude">
          <button
            class="w-full px-4 py-3 text-left hover:bg-neutral-600"
            type="button"
            @click="selectLocation(result)"
          >
            <span class="font-medium text-neutral-0"> {{ result.name }} </span>
            <span v-if="result.country_code" class="text-sm text-neutral-300">
              - {{ result.country_code }}
            </span>
          </button>
        </li>
      </ul>
    </div>
    <ButtonComponent
      class="bg-blue-500! hover:bg-blue-700! text-neutral-0 text-preset-5m! rounded-xl py-4 justify-center"
      @click="searchLocation"
      >Search
    </ButtonComponent>
  </div>
  <!-- Main Content -->
  <div
    v-if="weather"
    class="w-full lg:max-w-304 flex lg:flex-row gap-8 lg:justify-center max-w-full flex-col justify-start mt-8"
  >
    <div class="lg:max-w-200 grow flex flex-col lg:gap-8">
      <!-- Hero -->
      <HeroComponent
        :icon-url="getWeatherIcon(current?.weather_code, !isItDayTime) ?? '/icons/no-data.png'"
        :loading="loading"
      >
        <template #location>{{ myLocation }}</template>
        <template #date>{{ todaysDate }}</template>
        <template #temperature>{{ current ? Math.round(current.temperature) : null }}°</template>
      </HeroComponent>

      <!-- Current Conditions -->
      <div
        class="grow flex justify-between flex-row flex-wrap lg:flex-nowrap lg:gap-8 gap-4 min-h-29.5 lg:max-h-29.5 mb-2.5"
      >
        <ConditionsCard>
          <template #heading>Feels Like</template>
          <div>{{ !loading && current ? Math.round(current.real_feel) + '°' : '--' }}</div>
        </ConditionsCard>
        <ConditionsCard>
          <template #heading>Humidity</template>
          {{ !loading && current ? Math.round(current.humidity) + '%' : '--' }}
        </ConditionsCard>
        <ConditionsCard>
          <template #heading>Wind</template>
          {{ !loading && current ? Math.round(current.wind_speed) + speedUnit : '--' }}
        </ConditionsCard>
        <ConditionsCard>
          <template #heading>Precipitation</template>
          {{ !loading && current ? Math.round(current.precipitation) + volUnit : '--' }}
        </ConditionsCard>
      </div>
      <!-- Daily Forecast -->
      <p class="text-preset-5 mb-5 mt-5 lg:mb-0 lg:mt-0">Daily forecast</p>
      <div
        v-if="daily"
        class="grid grid-cols-[repeat(auto-fit,minmax(80px,1fr))] gap-4 min-h-41.25 max-w-full"
      >
        <!--        <div v-for="day in daily" :key="format(day.date, 't')" class="">-->
        <DailyCard
          v-for="day in daily"
          :key="format(day.date, 't')"
          :icon-url="getWeatherIcon(day.weather_code, false) ?? '/icons/no-data.png'"
          :loading="loading"
        >
          <template #day>{{ format(day.date, 'iii') }}</template>
          <template #maxTemp
            >{{
              day.temperature_max && typeof day.temperature_max === 'number'
                ? Math.round(day.temperature_max)
                : ''
            }}°</template
          >
          <template #minTemp
            >{{
              day.temperature_min && typeof day.temperature_max === 'number'
                ? Math.round(day.temperature_min)
                : ''
            }}°</template
          >
        </DailyCard>
        <!--        </div>-->
      </div>
    </div>
    <!-- Hourly Forecast -->
    <div class="lg:min-w-96.5">
      <HourlyCard
        :currentDate="currentDateTime"
        :hourly="hourly"
        :isNight="!isItDayTime"
        :loading="loading"
      />
    </div>
  </div>
</template>
