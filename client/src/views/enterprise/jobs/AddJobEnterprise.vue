<template>
    <div class="container">
      <div class="header">
        <router-link to="/enterprise/basic-info">
          <svg width="20" height="20" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path
              d="M12.4984 17.225C12.3401 17.225 12.1818 17.1667 12.0568 17.0417L6.62344 11.6084C5.7401 10.725 5.7401 9.27502 6.62344 8.39168L12.0568 2.95835C12.2984 2.71668 12.6984 2.71668 12.9401 2.95835C13.1818 3.20002 13.1818 3.60002 12.9401 3.84168L7.50677 9.27502C7.10677 9.67502 7.10677 10.325 7.50677 10.725L12.9401 16.1583C13.1818 16.4 13.1818 16.8 12.9401 17.0417C12.8151 17.1584 12.6568 17.225 12.4984 17.225Z"
              fill="#2D2C2C"
            />
          </svg>
        </router-link>
        <h1>Thêm tin tuyển dụng</h1>
      </div>
      <div class="content">
        <div class="section">
          <h2>Nội dung tuyển dụng:</h2>
          <p>Software Engineer</p>
        </div>
        <div class="section">
          <h2>Tiêu đề tuyển dụng</h2>
          <input type="text" placeholder="Software Engineer" />
        </div>
        <div class="section">
          <h2>Thông tin chung</h2>
          <div class="row">
            <div class="field">
              <label for="experience">Số lương tuyển</label>
              <input type="number" id="experience" placeholder="3" />
            </div>
            <div class="field">
              <label for="experience-duration">Số lương tuyển</label>
              <select id="experience-duration">
                <option value="1">Dưới 1 năm kinh nghiệm</option>
              </select>
            </div>
          </div>
          <div class="row">
            <div class="field">
              <label for="job-type">Giới tính</label>
              <select id="job-type">
                <option value="no-pref">Không yêu cầu</option>
              </select>
            </div>
            <div class="field">
              <label for="location">Cấp bậc</label>
              <select id="location">
                <option value="hanoi">Nhân viên</option>
              </select>
            </div>
          </div>
          <div class="field">
            <label for="job-description">Loại công việc</label>
            <select id="job-description">
              <option value="full-time">Thực tập sinh</option>
            </select>
          </div>
        </div>
        <div class="section">
          <h2>MỨC LƯƠNG</h2>
          <div class="row">
            <div class="field">
              <label for="salary">Loại tiền tệ</label>
              <select id="salary">
                <option value="vnd">VND</option>
              </select>
            </div>
            <div class="field">
              <label for="benefits">Mức lương</label>
              <select id="benefits">
                <option value="negotiable">Thỏa thuận</option>
              </select>
            </div>
          </div>
        </div>
        <div class="section">
          <h2>KHU VỰC LÀM VIỆC</h2>
          <div class="row">
            <div class="field">
              <label for="location">Tỉnh</label>
              <select id="location">
                <option value="hanoi">Hà Nội</option>
              </select>
            </div>
            <div class="field">
              <label for="district">Quận/Huyện</label>
              <select id="district">
                <option value="cho-quan">Chọn quận/huyện</option>
              </select>
            </div>
          </div>
        </div>
        <div class="section">
          <label for="additional-info">Địa chỉ cụ thể</label>
          <textarea id="additional-info" placeholder="Nhập địa chỉ làm việc cụ thể"></textarea>
        </div>
         
        <div class="section">
          <label for="additional-info">Yêu cầu công việc</label>
          <textarea id="additional-info" placeholder="Nhập địa chỉ làm việc cụ thể"></textarea>
        </div>
        <div class="section">
          <label for="additional-info">Quyền lợi</label>
          <textarea id="additional-info" placeholder="Nhập địa chỉ làm việc cụ thể"></textarea>
        </div>
        <div class="section">
          <label for="additional-info">Thời gian làm việc</label>
          <textarea id="additional-info" placeholder="Nhập địa chỉ làm việc cụ thể"></textarea>
        </div>
      </div>
      <div class="footer">
        <button>Hủy</button>
        <button class="primary">Cập nhật</button>
      </div>
    </div>
  </template>
  
  <script setup>
  </script>
  
  <style scoped>
    .container {
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem;
  }
  
  .header {
    display: flex;
    align-items: center;
    margin-bottom: 2rem;
  }
  
  .header h1 {
    flex-grow: 1;
    text-align: center;
  }
  
  .content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem;
  }
  
  .section {
    border: 1px solid #ccc;
    padding: 1rem;
    border-radius: 4px;
  }
  
  .section h2 {
    margin-top: 0;
  }
  
  .row {
    display: flex;
    gap: 1rem;
  }
  
  .field {
    flex: 1;
  }
  
  .field label {
    display: block;
    margin-bottom: 0.5rem;
  }
  
  .field input,
  .field select,
  .field textarea {
    width: 100%;
    padding: 0.5rem;
    border: 1px solid #ccc;
    border-radius: 4px;
  }
  
  .footer {
    display: flex;
    justify-content: flex-end;
    gap: 1rem;
    margin-top: 2rem;
  }
  
  .footer button {
    padding: 0.5rem 1rem;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }
  
  .footer button.primary {
    background-color: #007bff;
    color: #fff;
  }
  </style>