
<template>
  <div>
    <!-- NAVIGATION BAR -->
    <v-app-bar color="primary" elevation="2">
      <v-app-bar-title>
        Simple E-Commerce
      </v-app-bar-title>

      <v-spacer />

      <v-btn @click="addDialog = true">
        Add Product
      </v-btn>
    </v-app-bar>

    <!-- PRODUCT CATALOG HEADER -->
    <v-container>
      <h1 class="text-h4 font-weight-bold">
        Product Catalog
      </h1>

      <p>Browse vegetables and place your order.</p>

      <!-- PRODUCT CARDS -->
      <v-row>
        <v-col
          v-for="product in products"
          :key="product.documentId || product.id"
          cols="12"
          sm="6"
          md="3"
        >
          <v-card>
            <v-img
              :src="imageUrl(product)"
              height="220"
              cover
              @click="showImage(product)"
            />

            <v-card-title>
              {{ product.name }}
            </v-card-title>

            <v-card-subtitle>
              ₱ {{ product.price }}
            </v-card-subtitle>

            <v-card-text>
              Unit: {{ product.unit }}
              <br>
              {{ product.description }}
            </v-card-text>

            <v-card-text>
              <v-text-field
                v-model="product.qty"
                label="Quantity"
                type="number"
              />

              <strong>
                Total: ₱ {{ computeTotal(product) }}
              </strong>
            </v-card-text>

            <v-card-actions>
              <v-btn
                color="success"
                @click="openOrder(product)"
              >
                Order Item
              </v-btn>
            </v-card-actions>
          </v-card>
        </v-col>
      </v-row>

      <!-- IMAGE PREVIEW DIALOG -->
      <v-dialog v-model="imageDialog" max-width="700">
        <v-card>
          <v-img
            :src="selectedImage"
            height="450"
          />

          <v-card-actions>
            <v-spacer />

            <v-btn @click="imageDialog = false">
              Close
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>

      <!-- ORDER FORM -->
      <v-dialog v-model="orderDialog" max-width="500">
        <v-card>
          <v-card-title>
            Order Product
          </v-card-title>

          <v-card-text>
            <div v-if="selectedProduct">
              {{ selectedProduct.name }}
            </div>

            <v-text-field
              v-model="buyerName"
              label="Buyer Name"
            />

            <v-text-field
              v-model="mobileNumber"
              label="Mobile Number"
            />

            <v-text-field
              v-model="orderQty"
              label="Quantity"
              type="number"
            />

            <v-text-field
              :model-value="'₱ ' + orderTotal"
              label="Total Price"
              readonly
            />
          </v-card-text>

          <v-card-actions>
            <v-btn @click="orderDialog = false">
              Cancel
            </v-btn>

            <v-btn
              color="success"
              @click="submitOrder"
            >
              Submit Order
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>

      <!-- ADD PRODUCT FORM -->
      <v-dialog v-model="addDialog" max-width="600">
        <v-card>
          <v-card-title>
            Add Product
          </v-card-title>

          <v-card-text>
            <v-text-field
              v-model="addName"
              label="Product Name"
            />

            <v-text-field
              v-model="addPrice"
              label="Price"
              type="number"
            />

            <v-text-field
              v-model="addUnit"
              label="Unit"
            />

            <v-textarea
              v-model="addDescription"
              label="Description"
            />

            <v-file-input
              v-model="addImage"
              label="Product Image"
              accept="image/*"
            />
          </v-card-text>

          <v-card-actions>
            <v-btn @click="addDialog = false">
              Cancel
            </v-btn>

            <v-btn
              color="success"
              @click="createProduct"
            >
              Save Product
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>
    </v-container>
  </div>
</template>

<script setup>

// API ADDRESS
const API = "http://localhost:1337";

// VARIABLES
const products = ref([]);

const imageDialog = ref(false);
const selectedImage = ref("");

const orderDialog = ref(false);
const addDialog = ref(false);

const selectedProduct = ref(null);

const buyerName = ref("");
const mobileNumber = ref("");
const orderQty = ref(1);

const addName = ref("");
const addPrice = ref(0);
const addUnit = ref("");
const addDescription = ref("");
const addImage = ref(null);

// COMPUTED TOTAL PRICE
const orderTotal = computed(() => {
  if (!selectedProduct.value) return 0;

  return Number(selectedProduct.value.price) *
         Number(orderQty.value);
});

// FETCH PRODUCTS FROM STRAPI
async function fetchProducts() {
  const response = await $fetch(
    `${API}/api/products?populate=*`
  );

  products.value = response.data.map(item => ({
    ...item,
    qty: 1
  }));
}

// DISPLAY PRODUCT IMAGES
function imageUrl(product) {
  if (product.image?.url) {
    return `${API}${product.image.url}`;
  }

  return "https://placehold.co/600x400";
}

// CALCULATE PRODUCT TOTAL
function computeTotal(product) {
  return Number(product.price) *
         Number(product.qty || 1);
}

// OPEN PRODUCT IMAGE
function showImage(product) {
  selectedImage.value = imageUrl(product);
  imageDialog.value = true;
}

// OPEN ORDER FORM
function openOrder(product) {
  selectedProduct.value = product;
  orderQty.value = product.qty || 1;
  orderDialog.value = true;
}

// SUBMIT CUSTOMER ORDER
async function submitOrder() {
  await $fetch(`${API}/api/orders`, {
    method: "POST",
    body: {
      data: {
        buyer_name: buyerName.value,
        mobile_number: mobileNumber.value,
        product_name: selectedProduct.value.name,
        quantity: orderQty.value,
        total_price: orderTotal.value
      }
    }
  });

  alert("Order submitted successfully!");

  buyerName.value = "";
  mobileNumber.value = "";
  orderQty.value = 1;
  orderDialog.value = false;
}

// CREATE NEW PRODUCT
async function createProduct() {
  let imageId = null;

  if (addImage.value) {
    const formData = new FormData();

    formData.append("files", addImage.value);

    const uploaded = await $fetch(`${API}/api/upload`, {
      method: "POST",
      body: formData
    });

    imageId = uploaded[0].id;
  }

  await $fetch(`${API}/api/products`, {
    method: "POST",
    body: {
      data: {
        name: addName.value,
        price: Number(addPrice.value),
        unit: addUnit.value,
        description: addDescription.value,
        image: imageId
      }
    }
  });

  alert("Product added successfully!");

  addDialog.value = false;

  addName.value = "";
  addPrice.value = 0;
  addUnit.value = "";
  addDescription.value = "";
  addImage.value = null;

  fetchProducts();
}

// LOAD PRODUCTS AUTOMATICALLY
onMounted(fetchProducts);

</script>
