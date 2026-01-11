<script setup>
import { onMounted, watch } from "vue";
import mapboxgl from "mapbox-gl";

mapboxgl.accessToken = import.meta.env.VITE_MAPBOX_TOKEN;

const props = defineProps({
    properties: Array,
    activePropertyId: Number,
});

const emit = defineEmits(["marker-click"]);

let map;
const markers = new Map();

onMounted(() => {
    map = new mapboxgl.Map({
        container: "map",
        style: "mapbox://styles/mapbox/streets-v11",
        center: [-97.7431, 30.2672],
        zoom: 4,
    });

    props.properties.forEach((p) => {
        const marker = new mapboxgl.Marker({ color: "#0B5AA5" })
            .setLngLat([p.lng, p.lat])
            .addTo(map);

        marker.getElement().addEventListener("click", () => {
            emit("marker-click", p.id);
        });

        markers.set(p.id, marker);
    });
});

watch(
    () => props.activePropertyId,
    (id) => {
        if (!id || !markers.has(id)) return;

        const property = props.properties.find((p) => p.id === id);

        map.flyTo({
            center: [property.lng, property.lat],
            zoom: 12,
            essential: true,
        });
    }
);
</script>

<template>
    <div id="map" class="w-full h-full" />
</template>