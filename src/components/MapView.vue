<script setup>
    import { onMounted, watch, nextTick } from "vue";
    import { createApp } from "vue";
    import mapboxgl from "mapbox-gl";
    import PropertyCard from "./PropertyCard.vue";
    
    mapboxgl.accessToken = import.meta.env.VITE_MAPBOX_TOKEN;
    
    const props = defineProps({
      properties: Array,
      activePropertyId: Number,
    });
    
    const emit = defineEmits(["marker-click"]);
    
    let map;
    const markers = new Map();
    let overlayContainer = null;
    let overlayApp = null;
    let currentProperty = null;
    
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
      async (id) => {
        if (!id) return;
    
        const property = props.properties.find((p) => p.id === id);
        if (!property) return;
    
        currentProperty = property;
    
        map.flyTo({
          center: [property.lng, property.lat],
          zoom: 13,
          essential: true,
        });
    
        await nextTick();
        renderOverlay(property);
      }
    );
    
    function renderOverlay(property) {
      // Cleanup old overlay
      if (overlayApp) {
        overlayApp.unmount();
        overlayApp = null;
      }
    
      if (overlayContainer) {
        overlayContainer.remove();
        overlayContainer = null;
      }
    
      // Create overlay container
      overlayContainer = document.createElement("div");
      overlayContainer.className = "map-card-overlay";
    
      map.getContainer().appendChild(overlayContainer);
    
      // Mount PropertyCard inside map
      overlayApp = createApp(PropertyCard, {
        ...property,
        isActive: true,
        onSelect: () => {}, // noop, required prop
      });
    
      overlayApp.mount(overlayContainer);
    
      positionOverlay();
    
      map.on("move", positionOverlay);
    }
    
    function positionOverlay() {
  if (!overlayContainer || !currentProperty) return;

  const point = map.project([
    currentProperty.lng,
    currentProperty.lat,
  ]);

  const cardWidth = overlayContainer.offsetWidth;
  const cardHeight = overlayContainer.offsetHeight;

  overlayContainer.style.transform = `
    translate(
      ${point.x - cardWidth / 2}px,
      ${point.y - cardHeight - 12}px
    )
  `;
}

    </script>
    
    <template>
      <div id="map" class="w-full h-full relative" />
    </template>
    
    <style>
    .map-card-overlay {
      position: absolute;
      z-index: 20;
      pointer-events: auto;
    }
    
    /* Prevent map interaction while using card */
    .map-card-overlay * {
      pointer-events: auto;
    }
    </style>
    