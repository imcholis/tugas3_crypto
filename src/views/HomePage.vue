<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar color="primary">
        <ion-title>Crypto Market</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <div id="container">

        <div class="button-container">
          <ion-button @click="loadData" color="primary" shape="round">
            Refresh
          </ion-button>
        </div>

        <div class="crypto-list" v-if="cryptoList.length > 0">

          <div class="crypto-item" v-for="coin in cryptoList" :key="coin.id">

            <div class="col rank-col">
              <span class="label">Rank</span>
              <span class="value big">{{ coin.rank }}</span>
            </div>

            <div class="col name-col">
              <span class="label">{{ coin.name }}</span>
              <span class="value big">{{ coin.symbol }}</span>
            </div>

            <div class="col price-col">
              <span class="label">USD</span>
              <span class="value">{{ coin.price_usd }}</span>
            </div>

          </div>
        </div>

        <div v-else class="loading-text">
          <p>Klik Refresh untuk memuat data...</p>
        </div>

      </div>
    </ion-content>
  </ion-page>
</template>

<script lang="ts">
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButton } from '@ionic/vue';
import { defineComponent } from 'vue';
import EndPointAccess from '@/services/EndPointAccess'; // Import Service

export default defineComponent({
  name: 'HomePage',
  components: {
    IonContent,
    IonHeader,
    IonPage,
    IonTitle,
    IonToolbar,
    IonButton
  },
  data() {
    return {
      cryptoList: [] as any[] // Variabel penampung data
    }
  },
  mounted() {
    // Opsional: Otomatis ambil data saat aplikasi dibuka
    this.loadData();
  },
  methods: {
    loadData() {
      // 1. URL API sesuai soal
      const url = 'https://api.coinlore.net/api/tickers/';

      // 2. Panggil Service
      const service = new EndPointAccess(url);

      service.getRes()
          .then((response: any) => {
            // Struktur API Coinlore: { data: [ ... ], info: { ... } }
            // Kita butuh array yang ada di dalam properti "data"
            this.cryptoList = response.data.data;
          })
          .catch((error) => {
            console.error("Gagal mengambil data", error);
            alert("Gagal koneksi ke API");
          });
    }
  }
});
</script>

<style scoped>
/* Styling Container Utama */
#container {
  padding: 10px;
  background-color: #f4f4f4;
  min-height: 100%;
}

/* Styling Tombol Refresh di Tengah */
.button-container {
  text-align: center;
  margin-bottom: 20px;
  margin-top: 10px;
}

/* Styling Item List (Kotak Kuning) */
.crypto-item {
  display: flex; /* Membuat layout 3 kolom */
  background-color: #FFF8DC; /* Warna Cornsilk (Mirip gambar soal) */
  border: 1px solid #e0c090;
  margin-bottom: 5px;
  padding: 10px;
  border-radius: 4px;
}

/* Styling Kolom */
.col {
  display: flex;
  flex-direction: column; /* Label di atas, Value di bawah */
  justify-content: center;
}

.rank-col {
  width: 15%;
  text-align: center;
  border-right: 1px solid #ddd; /* Garis pemisah tipis */
}

.name-col {
  width: 40%;
  padding-left: 15px;
}

.price-col {
  width: 45%;
  text-align: right;
  padding-right: 5px;
}

/* Typography */
.label {
  font-size: 10px;
  color: #666;
  text-transform: uppercase;
  margin-bottom: 2px;
}

.value {
  font-weight: bold;
  color: #000;
}

.value.big {
  font-size: 18px;
}
</style>