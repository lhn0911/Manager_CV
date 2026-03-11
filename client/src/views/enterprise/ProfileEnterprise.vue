<template>
  <div class="enterprise-details-container">
    <div class="enterprise-header">
      <img class="enterprise-avatar" :src="enterprise?.avatarUrl || 'default-avatar.jpg'" alt="Enterprise Avatar" />
      <div class="enterprise-info">
        <h2>{{ enterprise?.introduction || 'Tên doanh nghiệp đang tải...' }}</h2>
        <!-- Thêm nút sửa để chuyển hướng sang trang chỉnh sửa -->
        <button @click="goToUpdatePage" class="edit-button">Sửa</button>
      </div>
    </div>
    <div class="enterprise-details">
      <p><strong>Mã số thuế:</strong> {{ enterprise?.businessLicense || '#' }}</p>
      <p><strong>Lĩnh vực hoạt động:</strong> {{ enterprise?.industry || '#' }}</p>
      <p><strong>Số điện thoại:</strong> {{ enterprise?.hotline || '#' }}</p>
      <p><strong>Email:</strong> {{ enterprise?.emailEnterprise || '#' }}</p>
      <p><strong>Quy mô công ty:</strong> {{ enterprise?.companySize || '#' }} nhân viên</p>
      <p><strong>Địa chỉ:</strong> {{ enterprise?.address || '#' }}</p>
    </div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router';
import { useStore } from 'vuex';
import { onMounted, ref } from 'vue';

const router = useRouter();
const store = useStore();
const enterprise = ref(null);

onMounted(() => {
  // Lấy thông tin công ty từ Vuex (hoặc API)
  let enterpriseId = router.currentRoute.value.query.id;
  store.dispatch('fetchEnterpriseById', enterpriseId).then(() => {
    enterprise.value = store.state.enterprise.currentEnterprise;
  });
    // Kiểm tra xem có enterpriseId trong URL không, nếu không lấy từ localStorage
    if (!enterpriseId) {
    enterpriseId = localStorage.getItem('enterpriseId');
    console.log("enterpriseId",enterpriseId);
    
  }
  if (enterpriseId) {
    // Lưu lại enterpriseId vào localStorage
    localStorage.setItem('enterpriseId', enterpriseId);

    // Fetch enterprise data từ Vuex store
    store.dispatch('fetchEnterpriseById', enterpriseId).then(() => {
      enterprise.value = store.state.enterprise.currentEnterprise;
    });
  }
});

// Hàm chuyển hướng sang trang chỉnh sửa
function goToUpdatePage() {
  router.push({ name: 'update-basic-info', query: { id: enterprise.value.id } });
}
</script>

<style scoped>
.enterprise-details-container {
  padding: 20px;
  max-width: 800px;
  margin: 0 auto;
  border: 1px solid #ddd;
  border-radius: 8px;
  background-color: #fff;
}

.enterprise-header {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}

.enterprise-avatar {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
  margin-right: 20px;
}

.enterprise-info h2 {
  margin: 0;
  font-size: 24px;
  font-weight: bold;
}

.edit-button {
  margin-top: 10px;
  padding: 6px 12px;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.edit-button:hover {
  background-color: #d32f2f;
}

.enterprise-details p {
  margin: 8px 0;
}
</style>
