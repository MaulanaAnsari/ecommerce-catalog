<template>
  <div class="productContent" id="productContent">
    <div class="bg" id="bg">
      <div
        class="color-bg1"
        id="bg1"
        :style="{ backgroundColor: getCategoryColorBg(category) }"
      ></div>
      <div class="color-bg2" id="bg2"></div>
    </div>

    <!-- Loader muncul saat loading -->
    <div v-if="loading" class="loader-overlay">
      <div class="loader"></div>
    </div>

    <!-- Jika produk men/women -->
    <div v-else-if="currentPage !== 3">
      <div class="content-box" id="content-box">
        <div class="gambar">
          <img :src="currentProduct.image" alt="productPicture" />
        </div>
        <div class="information">
          <h2 :style="{ color: getCategoryColorButton(category) }">
            {{ currentProduct.title }}
          </h2>
          <div class="rating">
            <span class="category">{{ currentProduct.category }}</span>
            <span class="itemRating">2.9/5</span>
          </div>
          <hr />
          <p>{{ currentProduct.description }}</p>
          <hr style="margin-top: 50px" />
          <h2 :style="{ color: getCategoryColorButton(category) }">
            ${{ currentProduct.price }}
          </h2>
          <div class="buttonProduct">
            <button
              class="Buy"
              @click="buyProduct(currentProduct)"
              :style="{ backgroundColor: getCategoryColorButton(category) }"
            >
              Buy Now
            </button>
            <button
              class="Next"
              @click="getNextPage"
              :style="{ borderColor: getCategoryColorButton(category) }"
            >
              Next Product
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Unavailable Page -->
    <div v-else>
      <div class="content-box-unavailable" id="content-box-unavailable">
        <div class="unavailable-product">
          <h2>This product is unavailable to show</h2>
          <button class="Next" @click="getNextPage">Next Product</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  data() {
    return {
      loading: true,
      currentPage: 1, // 1=women, 2=men, 3=unavailable
      currentProduct: {},
      category: "",
    };
  },
  mounted() {
    this.fetchProductByPage();
  },
  methods: {
    getCategoryColorBg(category) {
      return category === "men's clothing"
        ? "#d6e6ff"
        : category === "women's clothing"
        ? "#fde2ff"
        : "#dcdcdc";
    },
 getCategoryColorButton(category) {
  if (category === "women's clothing") return "#720060"; // warna untuk women
  if (category === "men's clothing") return "#002772";   // warna untuk men
  if (category === "unavailable") return "#A0A0A0";      // warna untuk unavailable
  return "#1e1e1e"; // default
},


    async fetchProductByPage() {
      this.loading = true;

      try {
        let apiUrl = "";

        if (this.currentPage === 1) {
          apiUrl = "https://fakestoreapi.com/products/19"; // women
        } else if (this.currentPage === 2) {
          apiUrl = "https://fakestoreapi.com/products/1"; // men
        }

        if (this.currentPage === 3) {
          // unavailable page → tidak ambil API
          this.category = "unavailable";
          this.currentProduct = {};
          this.loading = false;
          return;
        }

        const response = await axios.get(apiUrl);
        this.currentProduct = response.data;
        this.category = response.data.category.toLowerCase();
      } catch (error) {
        console.error("Error fetching product:", error);
      } finally {
        this.loading = false;
      }
    },

    getNextPage() {
      this.currentPage++;
      if (this.currentPage > 3) this.currentPage = 1;
      this.fetchProductByPage();
    },

    buyProduct(product) {
      console.log(`Product ${product.title} has been bought!`);
      window.alert("Success to Buy !");
    },
  },
};
</script>

<style scoped>
@import "@/assets/style/page.css";

#productContent {
  position: relative;
}

/* ===== Loader (Spinner) ===== */
.loader-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(255, 255, 255, 0.7);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 999;
}

.loader {
  border: 8px solid #f3f3f3;
  border-top: 8px solid #720060;
  border-radius: 50%;
  width: 80px;
  height: 80px;
  animation: spin 1.5s linear infinite;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

/* ===== Background ===== */
#bg1 {
  background-color: var(--bg-color-women);
  height: 70vh;
  background-image: url("../assets/bg-pattern.png");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
#bg2 {
  background-color: whitesmoke;
  height: 30vh;
}

/* ===== Konten Produk ===== */
#content-box {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  margin: auto;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #ffffff;
  text-align: center;
  width: 70%;
  height: fit-content;
  border-radius: 15px;
  box-shadow: rgba(0, 0, 0, 0.24) 0px 5px 8px;
  padding: 10px;
}

/* ===== Unavailable ===== */
#content-box-unavailable {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;
  right: 0;
  margin: auto;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #ffffff;
  text-align: center;
  width: 70%;
  height: fit-content;
  border-radius: 15px;
  box-shadow: rgba(0, 0, 0, 0.24) 0px 5px 8px;
  padding: 30px;
  background-image: url("../assets/sad-face.png");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.gambar {
  width: 30%;
  align-items: center;
  justify-content: center;
  text-align: left;
}
.gambar img {
  width: 250px;
}

.unavailable-product {
  align-items: center;
  justify-content: center;
  text-align: center;
  margin: 150px;
}

.unavailable-product .Next {
  border-radius: 4px;
  border: 3px solid #720060;
  background: #fff;
  color: #720060;
  font-family: "Inter", "Helvetica";
  font-size: 20px;
  font-style: normal;
  font-weight: 600;
  width: 45%;
  padding: 10px;
  margin: 10px;
}

/* ===== Informasi Produk ===== */
.information {
  width: 50%;
  align-items: center;
  justify-content: center;
  text-align: left;
  padding: 20px;
}
.information h2 {
  color: #720060;
  font-family: "Inter", "Helvetica";
  font-size: 28px;
  font-style: normal;
  font-weight: 600;
  line-height: normal;
}

.rating {
  display: flex;
  justify-content: space-between;
  font-family: "Inter", "Helvetica";
}

.information p {
  color: #1e1e1e;
  font-family: Inter, "Helvetica";
  font-size: 20px;
  font-weight: 400;
}

.buttonProduct {
  display: flex;
  justify-content: center;
  text-align: center;
}

.buttonProduct .Buy {
  border-radius: 4px;
  background: #720060;
  color: #fff;
  font-family: "Inter", "Helvetica";
  font-size: 20px;
  font-weight: 600;
  width: 45%;
  padding: 10px;
  margin: 10px;
}

.buttonProduct .Next {
  border-radius: 4px;
  border: 3px solid #720060;
  background: #fff;
  color: #720060;
  font-family: "Inter", "Helvetica";
  font-size: 20px;
  font-weight: 600;
  width: 45%;
  padding: 10px;
  margin: 10px;
}
</style>
