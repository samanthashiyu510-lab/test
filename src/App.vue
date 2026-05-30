<script setup>
import { reactive, ref } from "vue";

const highlights = [
  {
    number: "01",
    title: "每日鲜采",
    description: "蔬果、河鲜与香草按季更换，菜单每月微调。",
  },
  {
    number: "02",
    title: "开放式厨房",
    description: "从备料到出餐都能看见，烟火气刚刚好。",
  },
  {
    number: "03",
    title: "小酌友好",
    description: "精选低度酒、茶饮与无酒精搭配。",
  },
];

const dishes = [
  {
    name: "桂花烟熏牛小排",
    price: "¥168",
    description: "慢烤牛小排、桂花蜜、黑蒜汁、炙烤时蔬。",
    image:
      "https://images.unsplash.com/photo-1559847844-5315695dadae?auto=format&fit=crop&w=900&q=85",
    alt: "炙烤牛排配蔬菜",
  },
  {
    name: "葱油海虾拌面",
    price: "¥88",
    description: "手剥海虾、焦葱油、细面、青柠与少许辣椒。",
    image:
      "https://images.unsplash.com/photo-1563379926898-05f4575a45d8?auto=format&fit=crop&w=900&q=85",
    alt: "虾仁意面与番茄酱汁",
  },
  {
    name: "山野菌谷物沙拉",
    price: "¥72",
    description: "云南菌菇、藜麦、烤南瓜、陈醋芝麻酱。",
    image:
      "https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=900&q=85",
    alt: "蔬菜沙拉与谷物",
  },
  {
    name: "龙井豆乳蒸鲜鱼",
    price: "¥128",
    description: "当日鲜鱼、龙井茶香、豆乳清汤、嫩笋。",
    image:
      "https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?auto=format&fit=crop&w=900&q=85",
    alt: "精致蔬菜料理",
  },
];

const reservation = reactive({
  name: "",
  phone: "",
  date: "",
  party: "",
});

const formNote = ref("");

function submitReservation() {
  const guestName = reservation.name.trim() || "您好";
  formNote.value = `${guestName}，已收到 ${reservation.date} ${reservation.party} 的预订需求，我们会尽快电话确认。`;

  reservation.name = "";
  reservation.phone = "";
  reservation.date = "";
  reservation.party = "";
}
</script>

<template>
  <header class="site-header">
    <a class="brand" href="#home" aria-label="岚庭餐厅首页">岚庭</a>
    <nav class="main-nav" aria-label="主导航">
      <a href="#menu">菜单</a>
      <a href="#space">空间</a>
      <a href="#reserve">预订</a>
      <a href="#contact">联系</a>
    </nav>
    <a class="header-action" href="#reserve">订位</a>
  </header>

  <main>
    <section id="home" class="hero" aria-label="餐厅介绍">
      <div class="hero-content">
        <p class="eyebrow">当季现代中餐 · 上海风味</p>
        <h1>岚庭餐厅</h1>
        <p class="hero-copy">
          以江南食材、明火炙烤与手作酱汁，做一桌清爽、有层次、适合慢慢吃的晚餐。
        </p>
        <div class="hero-actions">
          <a class="button primary" href="#reserve">预订餐位</a>
          <a class="button secondary" href="#menu">查看菜单</a>
        </div>
      </div>
    </section>

    <section class="intro-band" aria-label="餐厅亮点">
      <div
        v-for="highlight in highlights"
        :key="highlight.number"
        class="intro-item"
      >
        <span>{{ highlight.number }}</span>
        <strong>{{ highlight.title }}</strong>
        <p>{{ highlight.description }}</p>
      </div>
    </section>

    <section id="menu" class="section menu-section">
      <div class="section-heading">
        <p class="eyebrow">Menu</p>
        <h2>招牌菜单</h2>
      </div>
      <div class="menu-grid">
        <article v-for="dish in dishes" :key="dish.name" class="dish-card">
          <img :src="dish.image" :alt="dish.alt" />
          <div>
            <div class="dish-title">
              <h3>{{ dish.name }}</h3>
              <span>{{ dish.price }}</span>
            </div>
            <p>{{ dish.description }}</p>
          </div>
        </article>
      </div>
    </section>

    <section id="space" class="space-section">
      <div
        class="space-image"
        role="img"
        aria-label="温暖灯光下的餐厅空间"
      ></div>
      <div class="space-copy">
        <p class="eyebrow">The Room</p>
        <h2>适合约会、朋友小聚，也适合一个人认真吃饭。</h2>
        <p>
          36 个座位，窗边有双人桌，深处是半开放包间。晚餐时段灯光更低，午餐则明亮轻松。
        </p>
        <dl class="info-list">
          <div>
            <dt>营业时间</dt>
            <dd>周二至周日 11:30-14:00 / 17:30-22:30</dd>
          </div>
          <div>
            <dt>地址</dt>
            <dd>上海市徐汇区衡山路 218 号</dd>
          </div>
        </dl>
      </div>
    </section>

    <section id="reserve" class="section reserve-section">
      <div class="section-heading">
        <p class="eyebrow">Reservation</p>
        <h2>预订餐位</h2>
      </div>
      <form class="reserve-form" @submit.prevent="submitReservation">
        <label>
          姓名
          <input
            v-model="reservation.name"
            type="text"
            name="name"
            placeholder="请输入姓名"
            required
          />
        </label>
        <label>
          电话
          <input
            v-model="reservation.phone"
            type="tel"
            name="phone"
            placeholder="请输入手机号"
            required
          />
        </label>
        <label>
          日期
          <input v-model="reservation.date" type="date" name="date" required />
        </label>
        <label>
          人数
          <select v-model="reservation.party" name="party" required>
            <option value="">请选择</option>
            <option>2 人</option>
            <option>3-4 人</option>
            <option>5-8 人</option>
            <option>包间咨询</option>
          </select>
        </label>
        <button class="button primary" type="submit">提交预订</button>
        <p class="form-note" aria-live="polite">{{ formNote }}</p>
      </form>
    </section>
  </main>

  <footer id="contact" class="footer">
    <div>
      <strong>岚庭餐厅</strong>
      <p>电话：021-6688-9210</p>
    </div>
    <div class="footer-links">
      <a href="#menu">菜单</a>
      <a href="#reserve">预订</a>
      <a href="mailto:hello@lanting.example">hello@lanting.example</a>
    </div>
  </footer>
</template>
