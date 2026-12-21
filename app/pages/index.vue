<template>
  <div
    class="mana-page"
    :class="isEn ? 'lang-en' : 'lang-th'"
  >
    <header
      id="top"
      class="site-header"
    >
      <div class="wrap nav">
        <a
          class="brand"
          href="/"
          aria-label="Mana 2018"
        >
          <img
            :src="logo"
            alt="Mana"
          >
          <span>mana<span class="year">2018</span><small>COMPANY LIMITED</small></span>
        </a>
        <nav
          id="navlinks"
          :class="{ open: menuOpen }"
          aria-label="Main menu"
          @click="onNavClick"
        >
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
          >{{ t(link.th, link.en) }}</a>
          <a
            class="mobile-contact"
            href="#contact"
          >{{ t('ติดต่อเรา', 'Contact') }}</a>
        </nav>
        <div class="nav-right">
          <button
            class="language"
            type="button"
            :aria-label="isEn ? 'Switch to Thai' : 'Switch to English'"
            @click="toggleLanguage"
          >
            {{ isEn ? 'EN / TH' : 'TH / EN' }}
          </button>
          <a
            class="nav-cta"
            href="#contact"
          >{{ t('ติดต่อเรา', 'Contact') }}</a>
          <button
            class="menu-toggle"
            type="button"
            :aria-expanded="String(menuOpen)"
            aria-controls="navlinks"
            :aria-label="t('เปิดเมนู', 'Open menu')"
            @click="menuOpen = !menuOpen"
          >
            <span /><span />
          </button>
        </div>
      </div>
    </header>

    <main>
      <section class="hero wrap">
        <div class="hero-copy">
          <p class="kicker">
            MANA 2018 COMPANY LIMITED
          </p>
          <h1 v-html="t('สร้างเทคโนโลยี<br><span>ขับเคลื่อนธุรกิจ</span>', 'Build technology.<br><span>Enable business.</span>')" />
          <p class="hero-desc">
            {{ t('เราออกแบบ พัฒนา และดำเนินงานแพลตฟอร์มดิจิทัล เพื่อเชื่อมเทคโนโลยีเข้ากับการดำเนินธุรกิจจริง', 'We design, build and operate digital platforms that connect technology with real business operations.') }}
          </p>
          <div class="hero-actions">
            <a
              class="button primary"
              href="#business"
            >{{ t('รู้จักเทคโนโลยีของเรา', 'Explore our technology') }}</a>
            <a
              class="video-link"
              href="#company-video"
              @click="playCompanyVideo"
            >
              <span
                class="play-mark"
                aria-hidden="true"
              >▶</span>
              <span>{{ t('ชมวิดีโอแนะนำบริษัท', 'Watch the corporate film') }}</span>
            </a>
          </div>
        </div>
        <div class="hero-visual">
          <img
            :src="asset('0fa551667e71e3f3.png')"
            :alt="t('ภาพประกอบการทำงานของทีมวิศวกรซอฟต์แวร์', 'Illustration of software engineers collaborating')"
            fetchpriority="high"
          >
          <span class="hero-caption">{{ t('ภาพประกอบ', 'Illustrative image') }}</span>
        </div>
      </section>

      <section
        id="about"
        class="wrap section about"
      >
        <div>
          <p class="kicker">
            {{ t('เกี่ยวกับเรา', 'The company') }}
          </p>
          <h2 v-html="t('บริษัทเทคโนโลยี<br>ที่เข้าใจธุรกิจ', 'Technology built around real business.')" />
          <p class="lead">
            {{ t('มานะ 2018 พัฒนาแพลตฟอร์มซอฟต์แวร์และโครงสร้างพื้นฐานดิจิทัล เปลี่ยนกระบวนการธุรกิจที่ซับซ้อนให้เป็นระบบที่ใช้งานได้จริง เราให้ความสำคัญกับการแก้ปัญหา การต่อยอด และการดูแลระบบในระยะยาว', 'Mana 2018 develops software platforms and infrastructure that bring complex business processes into practical digital systems. We believe technology should solve real problems, be adaptable, and be maintainable over the long term.') }}
          </p>
        </div>
        <figure
          id="company-video"
          class="company-video"
        >
          <video
            ref="companyVideo"
            controls
            playsinline
            preload="metadata"
            :poster="asset('mana-2018-film-poster.jpg')"
            aria-label="Mana 2018 corporate film"
          >
            <source
              :src="asset('mana-2018-mobile-compatible.mp4')"
              type="video/mp4"
            >
            {{ t('เบราว์เซอร์ของคุณไม่รองรับวิดีโอนี้', 'Your browser does not support this video.') }}
          </video>
          <figcaption>
            <strong>{{ t('รู้จัก Mana 2018 ผ่านวิดีโอ', 'Mana 2018 — Corporate film') }}</strong>
            <span>02:40</span>
          </figcaption>
        </figure>
      </section>

      <section
        id="business"
        class="technology"
      >
        <div class="wrap section">
          <div class="section-head">
            <div>
              <p class="kicker">
                {{ t('ขีดความสามารถด้านเทคโนโลยี', 'Technology capabilities') }}
              </p>
              <h2>{{ t('เทคโนโลยีที่ออกแบบเพื่อธุรกิจ', 'Technology designed for business.') }}</h2>
            </div>
            <p>{{ t('เราพัฒนาเทคโนโลยีจากโจทย์การทำงานจริง โดยคำนึงถึงความยืดหยุ่น ความน่าเชื่อถือ และการขยายระบบ', 'We build technology around practical workflows, with a focus on adaptability, reliability and scale.') }}</p>
          </div>
          <div class="tech-grid">
            <article
              v-for="item in techItems"
              :key="item.en"
            >
              <span
                class="tech-icon"
                aria-hidden="true"
              >{{ item.icon }}</span>
              <div>
                <h3>{{ t(item.th, item.en) }}</h3>
                <p>{{ t(item.descTh, item.descEn) }}</p>
                <div class="tech-tags">
                  {{ item.tags }}
                </div>
              </div>
            </article>
          </div>
          <div class="engineering">
            <div class="engineering-photo">
              <img
                :src="asset('engineering-team.jpg')"
                loading="lazy"
                :alt="t('ภาพประกอบการออกแบบระบบร่วมกันของทีมเทคโนโลยี', 'Illustration of a technology team designing a system')"
              >
              <span class="hero-caption">{{ t('ภาพประกอบ', 'Illustrative image') }}</span>
            </div>
            <div class="engineering-content">
              <p class="kicker">
                {{ t('ทีมและวิธีคิด', 'Engineering & people') }}
              </p>
              <h2 v-html="t('คิดเป็นระบบ<br>สร้างเพื่อระยะยาว', 'Built with engineering discipline.')" />
              <p>{{ t('ทีมของเราทำงานร่วมกันตั้งแต่การทำความเข้าใจปัญหา ไปจนถึงการพัฒนาและดูแลระบบ', 'Our teams work across the development lifecycle, from understanding the problem to building and maintaining the system.') }}</p>
              <div class="principles">
                <div
                  v-for="item in principles"
                  :key="item.en"
                >
                  <b>{{ t(item.th, item.en) }}</b>
                  <span>{{ t(item.descTh, item.descEn) }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section
        id="products"
        class="wrap section products"
      >
        <div class="section-head">
          <div>
            <p class="kicker">
              {{ t('ผลิตภัณฑ์และแพลตฟอร์ม', 'Products & platforms') }}
            </p>
            <h2 v-html="t('จากเทคโนโลยี<br>สู่ผลิตภัณฑ์จริง', 'From engineering to real products.')" />
          </div>
          <p>{{ t('Mana Wallet เป็นหนึ่งในตัวอย่างการนำขีดความสามารถของบริษัทมาพัฒนาเป็นแพลตฟอร์มที่ใช้งานจริง', 'Mana Wallet is one example of how our technology becomes a practical digital platform.') }}</p>
        </div>
        <article class="featured-product">
          <div class="product-photo">
            <img
              :src="asset('mana-wallet-app.webp')"
              width="1536"
              height="1024"
              :alt="t('ภาพประกอบหน้าจอเปิดแอป Mana Wallet บนสมาร์ตโฟน', 'Illustration of the Mana Wallet app launch screen on a smartphone')"
              loading="lazy"
            >
          </div>
          <div class="featured-copy">
            <p class="kicker">
              {{ t('แพลตฟอร์มการเงินดิจิทัล', 'Digital financial platform') }}
            </p>
            <h3>Mana Wallet</h3>
            <p>{{ t('แพลตฟอร์มการเงินดิจิทัลที่พัฒนาและดำเนินงานโดย Mana 2018 เชื่อมธุรกรรมในชีวิตประจำวันเข้ากับกระบวนการธุรกิจดิจิทัล', 'A digital financial platform developed and operated by Mana 2018. It connects everyday wallet transactions with digital business processes.') }}</p>
            <div class="wallet-capabilities">
              <span>{{ t('เติมเงิน', 'Top up') }}</span>
              <span>{{ t('โอนเงิน', 'Transfer') }}</span>
              <span>{{ t('ชำระเงิน', 'Payment') }}</span>
            </div>
            <div class="app-downloads">
              <p class="download-label">
                {{ t('ดาวน์โหลด Mana Wallet', 'Download Mana Wallet') }}
              </p>
              <div class="store-links">
                <a
                  class="store-link"
                  href="https://apps.apple.com/th/app/mana/id1273112680"
                  target="_blank"
                  rel="noopener"
                  aria-label="Mana Wallet on the App Store"
                >
                  <span class="store-platform">iOS</span><strong>App Store</strong>
                </a>
                <a
                  class="store-link"
                  href="https://play.google.com/store/apps/details?id=thes.mana.client&pli=1"
                  target="_blank"
                  rel="noopener"
                  aria-label="Mana Wallet on Google Play"
                >
                  <span class="store-platform">Android</span><strong>Google Play</strong>
                </a>
              </div>
            </div>
            <a
              class="text-link"
              href="#wallet-support"
            >{{ t('ติดต่อบริการ Mana Wallet', 'Contact Mana Wallet support') }}</a>
          </div>
        </article>
        <aside
          class="license-compact"
          aria-label="Determina"
        >
          <div class="license-logo">
            <img
              :src="asset('ed6553996b887dc0.png')"
              alt="Determina"
            >
          </div>
          <div>
            <strong>{{ t('ผู้ถือใบอนุญาตบริการการชำระเงิน', 'Licensed payment service provider') }}</strong>
            <p>{{ t('บริษัท ดีเทอร์มิน่า จำกัด เป็นผู้ถือใบอนุญาตบริการการชำระเงิน ส่วน Mana 2018 พัฒนาและดำเนินงานแพลตฟอร์มเทคโนโลยี', 'Determina holds the payment service license. Mana 2018 develops and operates the technology platform.') }}</p>
          </div>
          <a
            href="https://app.bot.or.th/BOTLicenseCheck/License/ViewDetail?id=184"
            target="_blank"
            rel="noopener"
            class="button outline"
          >{{ t('ตรวจสอบใบอนุญาต', 'Verify license') }}</a>
        </aside>
      </section>

      <section
        id="applications"
        class="applications"
      >
        <div class="wrap section">
          <div class="section-head">
            <div>
              <p class="kicker">
                {{ t('เทคโนโลยีในทางปฏิบัติ', 'Technology in practice') }}
              </p>
              <h2 v-html="t('จากโจทย์ธุรกิจ<br>สู่ระบบที่ใช้งานได้จริง', 'Real business problems, practical systems.')" />
            </div>
            <p>{{ t('ตัวอย่างการประยุกต์ใช้ขีดความสามารถด้านแพลตฟอร์มกับกระบวนการทำงานของธุรกิจ', 'Examples of how digital platform capabilities can be applied to business workflows.') }}</p>
          </div>
          <div class="application-grid">
            <article
              v-for="app in applications"
              :key="app.en"
            >
              <div class="app-diagram">
                <template
                  v-for="(node, i) in app.nodes"
                  :key="node"
                >
                  <div
                    v-if="i > 0"
                    class="app-connector"
                  />
                  <div
                    class="app-node"
                    :class="{ 'dark-node': i === 1 }"
                  >
                    {{ node }}
                  </div>
                </template>
              </div>
              <h3>{{ t(app.th, app.en) }}</h3>
              <p>{{ t(app.descTh, app.descEn) }}</p>
            </article>
          </div>
        </div>
      </section>

      <section
        id="testimonials"
        class="wrap section testimonials"
      >
        <div class="section-head">
          <div>
            <h2>{{ t('เสียงจากผู้ใช้งาน', 'Testimonials') }}</h2>
          </div>
        </div>
        <div
          id="testimonial-list"
          class="testimonial-grid"
        >
          <article
            v-for="item in visibleTestimonials"
            :key="item.name"
            class="testimonial-card"
          >
            <p class="testimonial-copy">
              {{ t(item.quoteTh, item.quoteEn) }}
            </p>
            <div class="person">
              <img
                :src="asset(item.image)"
                :alt="item.name"
                width="64"
                height="64"
                loading="lazy"
              >
              <div>
                <strong>{{ item.name }}</strong>
                <span>{{ t(item.roleTh, item.roleEn) }}</span>
              </div>
            </div>
          </article>
        </div>
        <div class="testimonial-actions">
          <button
            type="button"
            class="button outline"
            :aria-expanded="String(showAllTestimonials)"
            aria-controls="testimonial-list"
            @click="showAllTestimonials = !showAllTestimonials"
          >
            {{ showAllTestimonials ? t('แสดงน้อยลง', 'Show less') : t(`ดูทั้งหมด (${testimonials.length} ราย)`, `View all (${testimonials.length})`) }}
          </button>
        </div>
        <p class="testimonial-note">
          {{ t('ข้อความจากเว็บไซต์ Mana ต้นฉบับ (แปลจากภาษาอังกฤษ)', 'Original testimonials from the Mana website.') }}
        </p>
      </section>

      <section
        id="careers"
        class="career"
      >
        <div class="wrap section career-inner">
          <div>
            <p class="kicker">
              {{ t('ร่วมงานกับเรา', 'Careers') }}
            </p>
            <h2>{{ t('ร่วมสร้างเทคโนโลยีที่มีความหมาย', 'Build what matters, together.') }}</h2>
            <p>{{ t('เรามองหาคนที่สนใจการแก้ปัญหา เรียนรู้สิ่งใหม่ และร่วมพัฒนาผลิตภัณฑ์ที่สร้างคุณค่าให้ธุรกิจและผู้ใช้งาน', 'We value curious people who solve problems and build products that make a real difference.') }}</p>
            <a
              class="text-link"
              href="#contact"
            >{{ t('ดูช่องทางติดต่อบริษัท', 'Company contact') }}</a>
          </div>
        </div>
      </section>

      <section
        id="contact"
        class="contact"
      >
        <div class="wrap section contact-inner">
          <div>
            <p class="kicker">
              {{ t('ติดต่อเรา', 'Contact') }}
            </p>
            <h2>{{ t('พูดคุยกับเรา', 'Let\'s connect.') }}</h2>
            <p>{{ t('ความร่วมมือทางธุรกิจและพันธมิตรด้านเทคโนโลยี', 'Business collaboration and technology partnerships.') }}</p>
          </div>
          <div>
            <h3>{{ t('บริษัท มานะ 2018 จำกัด', 'Mana 2018 Company Limited') }}</h3>
            <p>{{ t('450/10 ซอยพหลโยธิน 35 แยก 15 ถนนพหลโยธิน แขวงลาดยาว เขตจตุจักร กรุงเทพฯ 10900', '450/10 Soi Phahonyothin 35, Lane 15, Phahonyothin Road, Lat Yao, Chatuchak, Bangkok 10900, Thailand') }}</p>
            <p class="reg">
              {{ t('เลขทะเบียนนิติบุคคล 0135560022933', 'Company registration no. 0135560022933') }}
            </p>
          </div>
          <div
            id="wallet-support"
            class="support"
          >
            <h3>{{ t('ติดต่อบริการ Mana Wallet', 'Mana Wallet support') }}</h3>
            <p>{{ t('สำหรับผู้ใช้งานแอปและการช่วยเหลือเกี่ยวกับ Wallet', 'For app users and wallet support.') }}</p>
            <a
              class="text-link"
              href="https://line.me/R/ti/p/%40manawallet"
              target="_blank"
              rel="noopener"
            >LINE @manawallet ↗</a>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="wrap footer-inner">
        <a
          class="brand"
          href="#top"
          aria-label="Mana 2018"
        >
          <img
            :src="logo"
            alt="Mana"
          >
          <span>mana<span class="year">2018</span><small>COMPANY LIMITED</small></span>
        </a>
        <p>© 2026 Mana 2018 Company Limited.</p>
        <a href="#top">{{ t('กลับด้านบน ↑', 'Back to top ↑') }}</a>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ hideAppChrome: true })

type Lang = 'th' | 'en'

const asset = (file: string) => `/mana/${file}`
const logo = asset('faa296f93456970e.png')

const lang = ref<Lang>('th')
const isEn = computed(() => lang.value === 'en')
const t = (th: string, en: string) => (isEn.value ? en : th)

const menuOpen = ref(false)
const showAllTestimonials = ref(false)
const companyVideo = ref<HTMLVideoElement | null>(null)

function playCompanyVideo() {
  companyVideo.value?.play().catch(() => {
    // playback blocked by the browser; native controls remain available
  })
}

function setLanguage(next: Lang) {
  lang.value = next
  try {
    localStorage.setItem('mana-lang', next)
  } catch {
    // storage may be unavailable (private mode)
  }
}

function toggleLanguage() {
  setLanguage(isEn.value ? 'th' : 'en')
  const url = new URL(window.location.href)
  url.searchParams.set('lang', lang.value)
  history.replaceState(history.state, '', url)
}

function onNavClick(event: MouseEvent) {
  if ((event.target as HTMLElement).closest('a')) menuOpen.value = false
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape') menuOpen.value = false
}

onMounted(() => {
  const param = new URLSearchParams(window.location.search).get('lang')
  let stored: string | null = null
  try {
    stored = localStorage.getItem('mana-lang')
  } catch {
    // ignore
  }
  setLanguage((param ?? stored) === 'en' ? 'en' : 'th')
  document.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => {
  document.removeEventListener('keydown', onKeydown)
})

useHead({
  title: () => (isEn.value ? 'Mana 2018 — Technology for business' : 'Mana 2018 — เทคโนโลยีเพื่อธุรกิจ'),
  htmlAttrs: { lang: () => lang.value },
  link: [{ rel: 'icon', href: logo }]
})

useSeoMeta({
  description: 'บริษัท มานะ 2018 จำกัด บริษัทเทคโนโลยีที่ออกแบบ พัฒนา และดำเนินงานแพลตฟอร์มดิจิทัลสำหรับธุรกิจ'
})

const navLinks = [
  { href: '#about', th: 'บริษัท', en: 'Company' },
  { href: '#business', th: 'เทคโนโลยี', en: 'Technology' },
  { href: '#products', th: 'ผลิตภัณฑ์', en: 'Products' },
  { href: '#applications', th: 'ตัวอย่างการใช้งาน', en: 'Applications' },
  { href: '#careers', th: 'ร่วมงานกับเรา', en: 'Careers' }
]

const techItems = [
  {
    icon: '▤',
    th: 'เทคโนโลยีการเงิน',
    en: 'Financial Technology',
    descTh: 'โครงสร้างกระเป๋าเงินดิจิทัล ระบบบัญชีธุรกรรม และระบบที่รองรับการทำงานทางการเงิน',
    descEn: 'Digital wallet infrastructure, transaction ledgers and systems that support financial workflows.',
    tags: 'Wallet · Ledger · Transactions'
  },
  {
    icon: '▦',
    th: 'วิศวกรรมแพลตฟอร์ม',
    en: 'Platform Engineering',
    descTh: 'ออกแบบและพัฒนาแอปพลิเคชันและระบบเบื้องหลังที่ทำงานร่วมกัน',
    descEn: 'Design and develop connected applications and backend systems.',
    tags: 'Web · Mobile · Backend'
  },
  {
    icon: '⇄',
    th: 'ระบบอัตโนมัติทางธุรกิจ',
    en: 'Business Automation',
    descTh: 'ลดงานที่ต้องทำซ้ำด้วยเงื่อนไขทางธุรกิจ ธุรกรรมอัตโนมัติ และการแบ่งรายได้',
    descEn: 'Automate repetitive workflows with business rules, conditional transactions and revenue allocation.',
    tags: 'Workflows · Business Rules'
  },
  {
    icon: '⌘',
    th: 'การเชื่อมต่อระบบ',
    en: 'System Integration',
    descTh: 'เชื่อมต่อระบบภายนอกและรองรับการทำงานระหว่างแพลตฟอร์ม',
    descEn: 'Connect external systems and enable transaction-driven business applications.',
    tags: 'API · Webhooks · Integration'
  }
]

const principles = [
  { th: 'เริ่มจากโจทย์จริง', en: 'Build with purpose', descTh: 'เข้าใจธุรกิจก่อนลงมือพัฒนา', descEn: 'Understand the business before building.' },
  { th: 'ออกแบบเพื่อต่อยอด', en: 'Design for scale', descTh: 'คำนึงถึงสถาปัตยกรรม การเชื่อมต่อ และการดูแล', descEn: 'Consider architecture, integration and maintenance.' },
  { th: 'ดูแลอย่างรับผิดชอบ', en: 'Operate responsibly', descTh: 'ให้ความสำคัญกับความน่าเชื่อถือและการปรับปรุงต่อเนื่อง', descEn: 'Focus on reliability and continuous improvement.' }
]

const applications = [
  {
    nodes: ['Wallet', 'Ledger', 'Balance'],
    th: 'การจัดการธุรกรรมดิจิทัล',
    en: 'Digital financial operations',
    descTh: 'เชื่อมการเคลื่อนไหวของเงินเข้ากับบันทึกธุรกรรมและการติดตามยอดอย่างเป็นระบบ',
    descEn: 'Connect money movement with accurate transaction records and balance tracking.'
  },
  {
    nodes: ['Event', 'Rules', 'Action'],
    th: 'ระบบอัตโนมัติตามเงื่อนไขธุรกิจ',
    en: 'Business workflow automation',
    descTh: 'เปลี่ยนเงื่อนไขทางธุรกิจให้กลายเป็นกระบวนการอัตโนมัติ เพื่อลดขั้นตอนที่ต้องดำเนินการซ้ำ',
    descEn: 'Turn defined business rules into workflows, reducing repetitive manual tasks.'
  },
  {
    nodes: ['System A', 'API', 'System B'],
    th: 'การเชื่อมต่อแพลตฟอร์มธุรกิจ',
    en: 'Connected business platforms',
    descTh: 'ทำให้ระบบต่าง ๆ แลกเปลี่ยนข้อมูลและทำงานร่วมกันผ่านช่องทางเชื่อมต่อที่ออกแบบอย่างเป็นระบบ',
    descEn: 'Enable systems to exchange information and coordinate workflows through well-defined interfaces.'
  }
]

const testimonials = [
  {
    name: 'Siriwasan Akanitthaphichat',
    image: 'ccfd55a83435542a.png',
    roleTh: 'CTO ที่ Jergun',
    roleEn: 'CTO at Jergun',
    quoteTh: '“การเริ่มต้นใช้งาน Mana นั้นง่ายอย่างเหลือเชื่อ ไม่ต้องจัดการเอกสารที่ยุ่งยากหรือปวดหัวกับการปฏิบัติตามข้อกำหนดอีกต่อไป เพียงเชื่อมต่อกับแพลตฟอร์มได้อย่างราบรื่น เราเริ่มดำเนินงานได้ในเวลาไม่นาน และ Mana ดูแลทุกอย่างเบื้องหลัง ทำให้เรามีเวลาโฟกัสกับสิ่งที่สำคัญที่สุด”',
    quoteEn: '"Onboarding with Mana was incredibly simple. No more tedious paperwork or compliance headaches—just a seamless connection to the platform. We were up and running in no time, and Mana took care of everything behind the scenes, allowing us to focus on what matters most."'
  },
  {
    name: 'Sakul Jaruthanaset',
    image: '044eb5048e3fc775.png',
    roleTh: 'นักพัฒนาซอฟต์แวร์อิสระ',
    roleEn: 'Independent Software Developer',
    quoteTh: '“ในฐานะนักพัฒนาภายนอกที่ทำงานกับความต้องการทางธุรกิจหลากหลายรูปแบบ API ของ Mana ทำให้ผมประทับใจจริง ๆ ความยืดหยุ่นของระบบตอบโจทย์ธุรกิจที่แตกต่างกัน ด้วยคำสั่งที่หลากหลายเกินกว่าที่แพลตฟอร์มการเงินอื่น ๆ มีให้ ฟีเจอร์อย่างการแบ่งรายได้แบบเรียลไทม์เปลี่ยนรูปแบบการทำงานไปอย่างสิ้นเชิง ทำให้ Mana เป็นโซลูชันที่เหมาะอย่างยิ่งสำหรับลูกค้าทุกรายที่ผมทำงานด้วย”',
    quoteEn: '"As a third-party developer working with various business requirements, Mana\'s API truly impressed me. Its flexibility caters to different business needs, offering a wide range of commands that go beyond what other financial platforms provide. Features like real-time revenue sharing are a game-changer, making Mana the perfect solution for any client I work with."'
  },
  {
    name: 'Tanyanan Kiatsuranon',
    image: '066f69cbc89e9ea6.png',
    roleTh: 'เจ้าของธุรกิจ',
    roleEn: 'Business Owner',
    quoteTh: '“เมื่อใช้ Mana ฉันไม่ต้องกังวลกับการคอยตรวจสอบการทำงานของพนักงานหรือเงินที่เข้ามาในแต่ละวันอีกต่อไป ระบบอัตโนมัติของแพลตฟอร์มช่วยให้ทุกอย่างดำเนินไปอย่างราบรื่น และหากเกิดข้อผิดพลาด ธุรกรรมก็จะไม่เริ่มทำงานเลย รู้สึกสบายใจที่ทุกอย่างได้รับการจัดการอย่างปลอดภัยและอัตโนมัติ ทำให้มีเวลาให้ความสำคัญกับการขยายธุรกิจมากขึ้น”',
    quoteEn: '"With Mana, I no longer have to worry about constantly checking my employees’ work or the money coming in each day. The platform’s automation ensures that everything is handled seamlessly, and if there’s ever a mistake, the transaction won’t even trigger. It’s a relief knowing that everything is managed securely and automatically, giving me more time to focus on growing my business."'
  },
  {
    name: 'Orawan Permsree',
    image: 'f18ef72b29c71b66.png',
    roleTh: 'ผู้ดูแลระบบจัดส่งอาหารที่ Solar Delivery',
    roleEn: 'Food Delivery Administrator at Solar Delivery',
    quoteTh: '“ก่อนใช้ Mana การจัดการชำระเงินระหว่างร้านอาหารและไรเดอร์เป็นเรื่องยุ่งยากอยู่เสมอ ตอนนี้ด้วยธุรกรรมตามเงื่อนไขของ Mana ทุกอย่างดำเนินการโดยอัตโนมัติ ฉันไม่ต้องจัดการเรื่องเหล่านี้ด้วยตนเองเลย ช่วยประหยัดเวลาได้มากและทำให้งานง่ายขึ้นอย่างมาก”',
    quoteEn: '"Before using Mana, settling payments between restaurants and riders was a constant hassle. Now, with Mana’s conditional transactions, everything is done automatically. I don’t have to manually handle any of it, which has been such a time-saver and makes my job so much easier."'
  },
  {
    name: 'Tippawan Sayoomporn',
    image: 'a418191035d0e63b.png',
    roleTh: 'ฝ่ายทรัพยากรบุคคล โรงแรมพรหมพิมาน',
    roleEn: 'HR at Prompiman Hotel',
    quoteTh: '“เมื่อใช้บริการธนาคารแบบเดิม ฉันสามารถดำเนินการจ่ายเงินเดือนได้เพียงเดือนละครั้ง และยังมีค่าธรรมเนียมด้วย แต่ด้วย Mana ฉันมีความยืดหยุ่นในการจัดการเงินเดือนได้ทุกเวลา นอกจากนี้ยังสามารถติดตามและเรียกเก็บเงินเบิกล่วงหน้าของพนักงานได้โดยอัตโนมัติ ทั้งหมดนี้ตั้งค่าเพียงครั้งเดียว นับเป็นการเปลี่ยนแปลงครั้งสำคัญสำหรับการบริหารงานบุคคล”',
    quoteEn: '"With traditional bank services, I could only process payroll once a month, and it came with fees. But with Mana, I have the flexibility to manage payroll anytime. I’m also able to automatically track and collect any payroll advances made by employees—all with just a one-time setup. It’s a game-changer for HR management."'
  },
  {
    name: 'Chanawee Jittumnan',
    image: '22f4a12e9e4fcdff.png',
    roleTh: 'ผู้จัดการ iBAR',
    roleEn: 'Manager at iBAR',
    quoteTh: '“การบริหารผับกลางคืนต้องจัดการโปรโมชันอยู่ตลอดเวลา ซึ่งเคยเป็นเรื่องน่าปวดหัว ด้วยฟีเจอร์คูปองของ Mana ฉันเพียงกำหนดกฎสำหรับแต่ละโปรโมชัน แล้วทุกอย่างก็ทำงานโดยอัตโนมัติโดยไม่มีข้อผิดพลาด! ทำให้การจัดการโปรโมชันง่ายขึ้นมากและไม่ต้องเครียดอีกต่อไป”',
    quoteEn: '"Running a night pub means constantly managing promotions, which used to be a headache. Thanks to Mana’s coupon features, I just set the rules for each promotion, and everything runs automatically—without any errors! It’s made managing promotions so much easier and stress-free."'
  },
  {
    name: 'Charinrat Jantawee',
    image: 'ef174cf0c3120e26.png',
    roleTh: 'ผู้จัดการ SIT',
    roleEn: 'Manager at SIT',
    quoteTh: '“Mana ไม่ได้มีเพียงเรื่องการชำระเงินเท่านั้น แต่ยังมาพร้อมระบบบริหารจัดการร้านอาหารแบบครบวงจร รวมถึงการเชื่อมต่อ POS และเมนูออนไลน์ ตอนนี้ฉันสามารถจัดการงานประจำวันทุกด้านได้อย่างง่ายดาย โดยใช้เครื่องมือแบบเดียวกับเครือร้านอาหารขนาดใหญ่ แต่ด้วยต้นทุนที่ต่ำกว่ามาก ทำให้การบริหารร้านอาหารราบรื่นขึ้นอย่างมาก”',
    quoteEn: '"Mana isn’t just about payments—it comes with a full restaurant management system, including POS and online menu integration. Now, I can handle all aspects of daily operations with ease, using the same tools as big chains but at a much lower cost. It’s made running the restaurant so much smoother."'
  },
  {
    name: 'Niphon Phanphakdee',
    image: '392ec512efff9c69.png',
    roleTh: 'ไรเดอร์อิสระ',
    roleEn: 'Freelancer Rider',
    quoteTh: '“ไม่มีอะไรดีไปกว่าการได้รับเงินแบบเรียลไทม์”',
    quoteEn: '"Nothing beats getting paid in real-time."'
  }
]

const visibleTestimonials = computed(() => (showAllTestimonials.value ? testimonials : testimonials.slice(0, 4)))
</script>

<style>
html {
  scroll-behavior: smooth;
  scroll-padding-top: 92px;
}

@media (max-width: 820px) {
  html {
    scroll-padding-top: 78px;
  }
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}
</style>

<style scoped>
@font-face{font-family:NotoThai;src:url('/mana/fonts/NotoThai-400.ttf') format('truetype');font-weight:400;font-display:swap}@font-face{font-family:NotoThai;src:url('/mana/fonts/NotoThai-700.ttf') format('truetype');font-weight:700;font-display:swap}
.mana-page{--ink:#192128;--muted:#606a73;--red:#db2537;--line:#e3e7e9;--light:#f5f7f8;--night:#182129;--radius:16px}
*{box-sizing:border-box}.mana-page{margin:0;color:var(--ink);font:16px/1.65 NotoThai,Arial,sans-serif;background:#fff}a{color:inherit;text-decoration:none}button{font:inherit;cursor:pointer}button:focus-visible,a:focus-visible{outline:3px solid #3288d0;outline-offset:4px}img{max-width:100%;display:block}h1,h2,h3,p{margin:0}h1,h2,h3{line-height:1.22;letter-spacing:-.035em}h1{font-size:clamp(45px,5.2vw,81px);font-weight:700;letter-spacing:-.065em}h2{font-size:clamp(30px,3.25vw,46px)}h3{font-size:22px}p{color:var(--muted)}.wrap{width:min(1200px,calc(100% - 96px));margin-inline:auto}.section{padding-block:76px}.kicker{font-weight:700;color:var(--red);font-size:13px;letter-spacing:.055em;margin-bottom:14px}.section-head{display:grid;grid-template-columns:1.4fr .8fr;gap:48px;align-items:end;margin-bottom:32px}.section-head>p{max-width:440px}.button{display:inline-flex;align-items:center;gap:20px;justify-content:space-between;padding:12px 19px;border-radius:7px;font-size:14px;font-weight:700;line-height:1.45;min-height:46px;transition:background .2s}.primary{color:white;background:var(--red);border:1px solid var(--red)}.primary:hover{background:#b81c2c}.outline{border:1px solid #c7ced2;background:#fff;color:var(--ink)}.outline:hover{background:#edf0f2}.text-link{font-weight:700;color:var(--red);display:inline-block;margin-top:10px}.text-link:hover{text-decoration:underline}
.site-header{position:sticky;top:0;z-index:20;border-bottom:1px solid var(--line);background:rgba(255,255,255,.96);backdrop-filter:blur(16px)}.nav{display:flex;align-items:center;justify-content:space-between;gap:25px;height:78px}.brand{display:inline-flex;gap:8px;align-items:center;flex-shrink:0;line-height:.95}.brand img{width:46px;height:46px;object-fit:contain}.brand>span{font-size:24px;letter-spacing:-1.5px;font-weight:700}.brand .year{color:var(--red);font-size:21px}.brand small{font:700 8px/1.4 Arial,sans-serif;letter-spacing:1.3px;display:block;margin-top:3px}.nav nav{display:flex;align-items:center;gap:26px;font-size:14px;white-space:nowrap}.nav nav a:hover{color:var(--red)}.nav-right{display:flex;align-items:center;gap:16px;white-space:nowrap}.language{border:0;background:transparent;font-size:12px;font-weight:700;padding:8px 0;color:#3b454c}.nav-cta{background:var(--ink);color:white;padding:10px 15px;border-radius:6px;font-size:13px;font-weight:700}.menu-toggle{display:none;border:0;background:transparent;padding:8px}.menu-toggle span{display:block;width:23px;height:2px;background:var(--ink);margin:5px 0}
.hero{display:grid;grid-template-columns:1.08fr 1fr;gap:45px;align-items:center;padding-block:55px 65px}.hero h1 span{color:var(--red)}.hero-desc{font-size:19px;line-height:1.75;max-width:510px;margin:24px 0 28px}.hero-visual{position:relative;min-height:410px;overflow:hidden;border-radius:var(--radius);background:#e9edf0;aspect-ratio:1.2}.hero-visual>img{width:100%;height:100%;object-fit:cover;position:absolute;inset:0}.hero-caption{position:absolute;right:12px;bottom:12px;font-size:11px;color:#fff;background:#192128b0;padding:4px 10px;border-radius:4px}.about{border-top:1px solid var(--line);display:grid;grid-template-columns:1fr 1fr;gap:65px;padding-block:58px}.lead{font-size:17px}.facts{display:flex;gap:55px;margin-top:24px}.facts>div{display:flex;flex-direction:column}.facts strong{font-size:29px;line-height:1.25;letter-spacing:-1px}.facts span{font-size:13px;color:var(--muted)}
.technology{background:var(--night);color:#fff}.technology .kicker{color:#ff7580}.technology p{color:#bec9d1}.tech-grid{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:#3d4a54;border:1px solid #3d4a54;border-radius:12px;overflow:hidden}.tech-grid article{display:flex;gap:18px;padding:31px;background:#202c35}.tech-icon{flex:0 0 47px;height:47px;border:1px solid #677480;border-radius:9px;color:#ff8590;display:grid;place-items:center;font-size:27px;line-height:1}.tech-grid h3{margin:1px 0 10px;color:#fff;font-size:22px}.tech-grid p{font-size:15px;max-width:420px}.tech-tags{margin-top:18px;font-size:12px;letter-spacing:.025em;color:#e2e9ec}
.product-grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}.product{border:1px solid var(--line);border-radius:var(--radius);overflow:hidden;background:white}.product-visual{height:240px;padding:26px 30px 22px;display:flex;flex-direction:column;justify-content:center;position:relative;overflow:hidden}.wallet-visual{background:#c91c32;color:white}.wallet-logo{display:flex;align-items:center;gap:7px;margin-bottom:20px}.wallet-logo img{width:57px;height:57px;object-fit:contain}.wallet-logo strong{font-size:29px;letter-spacing:-1px}.wallet-flow{display:flex;gap:10px}.wallet-flow>div{flex:1;border:1px solid #ffffff61;padding:12px 10px 10px;border-radius:9px;background:#ffffff12;display:flex;flex-direction:column;align-items:center;gap:4px}.wallet-flow span{font-size:24px;line-height:1.2}.wallet-flow b{font-size:13px}.visual-caption{font-size:11px;position:absolute;bottom:8px;right:16px;opacity:.85}.product-info{padding:25px 27px 23px}.product-info h3{margin-bottom:11px;font-size:26px}.product-info p{font-size:15px;min-height:54px}.product-foot{display:flex;flex-wrap:wrap;align-items:center;gap:8px 12px;border-top:1px solid var(--line);margin-top:20px;padding-top:15px;font-size:12px;color:var(--muted)}.powered{margin-left:auto;font-weight:700;color:#137c86}
.license{margin-top:26px;border:1px solid #cfe1e3;border-radius:14px;padding:24px;display:grid;grid-template-columns:178px 1fr 210px;gap:24px;align-items:center;background:#f5fafb}.license-brand{display:flex;align-items:center;flex-direction:column;justify-content:center}.license-brand>span{color:#52666b;font-size:12px;font-weight:700}.det-logo{width:176px;height:114px;overflow:hidden;position:relative;background:white;border-radius:7px;margin-top:8px}.det-logo img{position:absolute;width:224px;max-width:none;left:-24px;top:-53px}.license-copy h3{font-size:19px;letter-spacing:-.015em;margin-bottom:7px}.license-copy p{font-size:13px}.license-copy ul{margin:9px 0 0;padding-left:18px;color:#34545b;font-size:13px;line-height:1.65}.license-action{border-left:1px solid #d2e1e3;padding-left:22px;display:flex;flex-direction:column;gap:4px}.license-action>span{font-weight:700;font-size:14px}.license-action small{font-size:12px;color:var(--muted)}.license-action .button{margin-top:11px;font-size:12px;padding:10px 11px}

.career{background:var(--light);border-top:1px solid var(--line)}.career-inner{display:grid;grid-template-columns:1fr 1fr;gap:70px;align-items:center;padding-block:64px}.career-inner p:not(.kicker){margin-top:15px}.career-areas>div{border-bottom:1px solid #d8dfe3;padding:15px 0;display:flex;justify-content:space-between;align-items:start;gap:16px}.career-areas>div:first-child{border-top:1px solid #d8dfe3}.career-areas b{font-size:16px}.career-areas span{font-size:13px;color:var(--muted);text-align:right}.contact-inner{display:grid;grid-template-columns:.9fr 1.25fr .8fr;gap:42px;padding-block:60px}.contact h2{margin-bottom:12px}.contact h3{font-size:18px;margin:5px 0 12px}.contact p{font-size:14px}.reg{margin-top:9px}.support{border-left:1px solid var(--line);padding-left:24px}.site-footer{border-top:1px solid var(--line)}.footer-inner{display:flex;align-items:center;justify-content:space-between;gap:20px;padding-block:23px;font-size:12px}.footer-inner .brand img{width:38px;height:38px}.footer-inner .brand>span{font-size:21px}.footer-inner .brand .year{font-size:18px}.footer-inner>a:last-child{color:var(--muted)}
@media(max-width:1050px){.wrap{width:calc(100% - 56px)}.nav nav{gap:15px;font-size:13px}.nav{gap:12px}.nav-right{gap:9px}.hero{gap:26px}.hero-visual{min-height:350px}.license{grid-template-columns:150px 1fr;gap:18px}.license-action{grid-column:2;border-left:0;padding:0;align-items:flex-start}.det-logo{width:150px}.det-logo img{left:-37px}.contact-inner{gap:22px}}
@media(max-width:820px){.wrap{width:calc(100% - 40px)}.nav{height:66px}.menu-toggle{display:block}.nav nav{display:none;position:absolute;top:65px;left:0;right:0;background:white;padding:14px 20px 22px;border-bottom:1px solid var(--line);flex-direction:column;align-items:stretch;gap:0}.nav nav.open{display:flex}.nav nav a{padding:12px;border-bottom:1px solid var(--line)}.nav-cta{display:none}.hero{grid-template-columns:1fr;gap:26px;padding-block:39px 40px}.hero h1{font-size:clamp(44px,9vw,70px)}.hero-desc{font-size:17px;margin:17px 0 22px}.hero-visual{min-height:0;aspect-ratio:1.55}.section{padding-block:49px}.about,.section-head,.career-inner{grid-template-columns:1fr;gap:18px}.section-head{margin-bottom:25px}.product-visual{padding:18px;height:220px}.product-grid{gap:14px}.product-info{padding:18px}.tech-grid article{padding:23px;gap:12px}.tech-icon{flex-basis:36px;height:36px;font-size:21px}.tech-grid h3{font-size:19px}.contact-inner{grid-template-columns:1fr 1fr}.support{grid-column:2;border-left:0;padding:0}}
@media(max-width:580px){.wrap{width:calc(100% - 34px)}.hero h1{font-size:clamp(37px,9.4vw,53px)}.hero-visual{aspect-ratio:1.2}.tech-grid,.product-grid,.contact-inner{grid-template-columns:1fr}.tech-grid article{padding:23px 18px}.product-visual{height:224px;padding:22px}.product-info p{min-height:0}.license{grid-template-columns:1fr;padding:20px;gap:18px}.license-brand{align-items:flex-start}.det-logo{width:176px}.det-logo img{left:-24px}.license-action{grid-column:auto;border-top:1px solid #d2e1e3;padding-top:17px}.license-action .button{width:100%}.career-areas>div{flex-direction:column;gap:3px}.career-areas span{text-align:left}.support{grid-column:auto}.footer-inner{flex-wrap:wrap;justify-content:space-between}.footer-inner>p{order:3;width:100%}.facts{gap:40px}}@media(prefers-reduced-motion:reduce){*{transition:none!important}}
.hero-actions{display:flex;align-items:center;flex-wrap:wrap;gap:14px 21px}.video-link{display:inline-flex;align-items:center;gap:8px;font-weight:700;font-size:14px;color:var(--ink)}.video-link:hover{color:var(--red)}.play-mark{display:grid;place-items:center;border:1px solid var(--line);width:29px;height:29px;border-radius:50%;padding-left:2px;font-size:11px;color:var(--red)}.about{grid-template-columns:1fr 1.12fr;align-items:center;gap:52px}.about .lead{margin-top:17px}.company-video{margin:0;scroll-margin-top:20px}.company-video video{width:100%;display:block;aspect-ratio:16/9;border-radius:12px;background:#192129}.company-video figcaption{display:flex;align-items:center;justify-content:space-between;gap:15px;padding:10px 2px 0;font-size:13px;color:var(--muted)}.company-video figcaption strong{color:var(--ink);font-size:14px}.company-video figcaption span{font-variant-numeric:tabular-nums}@media(max-width:820px){.about{grid-template-columns:1fr;gap:24px}.company-video{width:100%}}
.product-grid{grid-template-columns:1fr}.product-grid>.product{display:grid;grid-template-columns:1.05fr 1fr;align-items:stretch}.product-grid>.product .product-visual{height:auto;min-height:240px}.product-grid>.product .product-info{display:flex;flex-direction:column;justify-content:center;padding:32px}.product-info p{min-height:0}.video-note{margin:8px 2px 0;font-size:12px;color:var(--muted);line-height:1.6}@media(max-width:720px){.product-grid>.product{display:block}.product-grid>.product .product-visual{height:224px;min-height:0}.product-grid>.product .product-info{padding:23px}}
.nav nav{gap:22px}.button,.nav-cta{font-size:14px}.kicker{font-size:14px}.hero-desc{max-width:560px}.engineering{display:grid;grid-template-columns:.95fr 1.05fr;gap:48px;align-items:center;border-top:1px solid #3d4a54;margin-top:55px;padding-top:48px}.engineering-photo{position:relative;border-radius:14px;overflow:hidden;min-height:350px;aspect-ratio:1.15}.engineering-photo>img{width:100%;height:100%;position:absolute;inset:0;object-fit:cover}.engineering-content>p:not(.kicker){margin-top:18px;font-size:16px}.principles{display:grid;gap:16px;margin-top:26px}.principles>div{padding:0 0 14px 17px;border-left:2px solid #e84b59}.principles b{display:block;font-size:17px;color:white}.principles span{display:block;color:#bec9d1;font-size:14px;margin-top:3px}.featured-product{border:1px solid var(--line);display:grid;grid-template-columns:1fr 1fr;border-radius:16px;overflow:hidden;align-items:stretch;background:white}.product-photo{position:relative;min-height:315px;background:var(--night);overflow:hidden}.product-photo>img{height:100%;width:100%;position:absolute;inset:0;object-fit:cover}.product-photo:after{content:"";position:absolute;inset:0;background:linear-gradient(0deg,#182129a0 0%,transparent 65%);pointer-events:none}.wallet-brand{position:absolute;z-index:1;left:24px;bottom:22px;display:flex;gap:8px;align-items:center;color:white}.wallet-brand img{height:48px;width:48px;object-fit:contain}.wallet-brand strong{font-size:27px}.product-photo .hero-caption{z-index:2}.featured-copy{padding:38px;display:flex;flex-direction:column;align-items:flex-start;justify-content:center;gap:12px}.featured-copy>.kicker{margin-bottom:0}.featured-copy h3{font-size:37px;line-height:1.2}.featured-copy p:not(.kicker){font-size:17px}.wallet-capabilities{display:flex;flex-wrap:wrap;gap:8px;margin-top:5px}.wallet-capabilities span{padding:6px 13px;border:1px solid var(--line);border-radius:5px;font-size:14px;font-weight:700;color:var(--ink);background:var(--light)}.license-compact{display:grid;grid-template-columns:125px 1fr auto;align-items:center;gap:22px;background:#f5f9fa;padding:15px 20px;border:1px solid #dce7e9;border-radius:12px;margin-top:20px}.license-logo{overflow:hidden;background:white;border-radius:7px;position:relative;height:70px;width:125px}.license-logo img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:50% 50%;transform:scale(1.14)}.license-compact strong{font-size:15px}.license-compact p{font-size:14px;margin-top:3px}.license-compact .button{white-space:nowrap}.applications{background:var(--light);border-top:1px solid var(--line)}.application-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}.application-grid article{border:1px solid var(--line);background:white;border-radius:12px;padding:24px;min-width:0}.application-grid h3{font-size:21px;margin:22px 0 10px}.application-grid p{font-size:16px}.app-diagram{display:flex;align-items:center;gap:4px;padding:18px 2px;background:#f5f7f8;border-radius:8px;min-height:90px;justify-content:center}.app-node{border:1px solid #d8e0e6;border-radius:5px;background:white;padding:9px 8px;font-size:12px;font-weight:700;white-space:nowrap;text-align:center}.dark-node{background:var(--night);color:white;border-color:var(--night)}.app-connector{width:11px;height:2px;background:var(--red);flex:0 1 11px}.career{background:white}.contact{background:var(--light);border-top:1px solid var(--line)}.contact p{font-size:15px}.support p{margin-bottom:8px}
@media(max-width:1050px){.nav nav{gap:13px}.engineering{gap:26px}.application-grid article{padding:17px}.app-node{font-size:11px;padding:8px 5px}.app-connector{flex-basis:7px}}
@media(max-width:820px){.engineering{grid-template-columns:1fr;gap:25px;margin-top:35px;padding-top:35px}.engineering-photo{min-height:0;aspect-ratio:1.6}.featured-product{grid-template-columns:1fr}.product-photo{min-height:260px}.featured-copy{padding:27px}.application-grid{grid-template-columns:1fr}.app-node{font-size:14px;padding:10px 14px}.app-connector{flex-basis:30px}.license-compact{grid-template-columns:105px 1fr}.license-logo{width:105px}.license-compact .button{grid-column:2;justify-self:start}.career-inner{gap:22px}}
@media(max-width:580px){.license-compact{grid-template-columns:1fr;gap:12px}.license-compact .button{grid-column:auto;justify-self:start}.featured-copy h3{font-size:31px}.product-photo{min-height:220px}.hero h1{letter-spacing:-.055em}.contact-inner{gap:24px}}
.people-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:26px 18px}.person{display:flex;align-items:center;gap:12px;min-width:0}.person img{width:64px;height:64px;object-fit:cover;flex-shrink:0;border-radius:50%;border:1px solid var(--line)}.person strong{display:block;font-size:14px;line-height:1.4;overflow-wrap:anywhere}.person span{display:block;font-size:13px;line-height:1.4;color:var(--muted);margin-top:5px}.career .career-inner{display:block;text-align:center;max-width:800px}.career .career-inner p:not(.kicker){max-width:660px;margin:15px auto 0}@media(max-width:900px){.people-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}@media(max-width:480px){.people-grid{grid-template-columns:1fr;gap:20px}.person img{width:60px;height:60px}}.testimonials{border-top:1px solid var(--line)}.testimonial-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}.testimonial-card{display:flex;flex-direction:column;justify-content:space-between;gap:20px;min-width:0;border:1px solid var(--line);border-radius:12px;padding:24px;background:#fff}.testimonial-copy{color:var(--ink);font-size:16px;line-height:1.75;margin:0}.testimonial-card .person{padding-top:14px;border-top:1px solid var(--line)}.testimonial-note{margin-top:18px;font-size:13px;color:var(--muted)}@media(max-width:700px){.testimonial-grid{grid-template-columns:1fr}.testimonial-card{padding:20px}}.app-downloads{margin:24px 0 18px}.download-label{font-size:14px!important;font-weight:700;color:var(--ink);margin:0 0 9px!important}.store-links{display:flex;gap:10px;flex-wrap:wrap}.store-link{display:flex;flex-direction:column;justify-content:center;min-width:143px;min-height:55px;padding:9px 17px;border-radius:9px;background:var(--ink);color:#fff!important;text-decoration:none;border:1px solid var(--ink);transition:background .2s}.store-link:hover{background:#303e4a}.store-link:focus-visible{outline:3px solid var(--red);outline-offset:3px}.store-platform{font-size:12px;line-height:1.3;color:#dce4e9}.store-link strong{font-size:17px;line-height:1.4;font-weight:700}.testimonial-card{gap:18px}.testimonial-copy{line-height:1.7}.testimonial-card .person{margin-top:auto}@media(max-width:380px){.store-link{min-width:0;flex:1;padding-inline:10px}}.mana-page.lang-th h1,.mana-page.lang-th h2,.mana-page.lang-th h3{letter-spacing:-.015em}.mana-page.lang-th .hero h1{font-size:clamp(42px,4.65vw,69px);line-height:1.38}.product-photo{min-height:340px}.product-photo:after{display:none}.product-photo>img{object-position:45% center}.testimonial-card[hidden]{display:none}.testimonial-actions{margin-top:20px;display:flex;justify-content:center}.nav nav .mobile-contact{display:none}.language{min-height:44px;min-width:62px;font-size:14px}.menu-toggle{min-width:44px;min-height:44px}.featured-copy,.hero-copy,.engineering-content,.about>div,.contact-inner>div{min-width:0}.app-node{white-space:normal;overflow-wrap:anywhere}.video-link{min-height:44px}.tech-grid article>div{min-width:0}.section-head h2{overflow-wrap:break-word}.mana-page.lang-th .tech-grid h3{font-size:21px}.testimonial-copy{overflow-wrap:break-word}.company-video{scroll-margin-top:10px}
@media(max-width:1080px){.nav{height:66px}.menu-toggle{display:block}.nav nav{display:none;position:absolute;top:65px;left:0;right:0;background:white;padding:14px 20px 22px;border-bottom:1px solid var(--line);flex-direction:column;align-items:stretch;gap:0}.nav nav.open{display:flex}.nav nav a{padding:12px;border-bottom:1px solid var(--line)}.nav nav .mobile-contact{display:block}.nav-cta{display:none}}
@media(max-width:820px){.mana-page.lang-th .hero h1{font-size:clamp(41px,8vw,63px)}.product-photo{min-height:0;aspect-ratio:3/2}.product-photo>img{object-fit:cover;object-position:center}.featured-copy{gap:10px}.app-downloads{width:100%}.store-links{display:grid;grid-template-columns:1fr 1fr}.store-link{min-width:0}.tech-grid h3{line-height:1.45}}@media(max-width:380px){.wrap{width:calc(100% - 28px)}.featured-copy{padding:20px}.store-link{padding-inline:10px}.store-link strong{font-size:15px}.hero-actions{gap:8px}.hero-actions .primary{width:100%;justify-content:center}.app-node{font-size:12px;padding:8px 7px}.app-connector{flex-basis:11px}.testimonial-card{padding:18px}.hero h1{font-size:36px}.mana-page.lang-th .hero h1{font-size:37px}}
@media(max-width:580px){.app-diagram{gap:3px;padding:14px 3px;min-height:75px}.app-node{font-size:12px;padding:8px 6px;white-space:nowrap;overflow-wrap:normal;flex:0 0 auto}.app-connector{flex:0 1 12px;min-width:6px}}@media(max-width:340px){.app-node{font-size:11px;padding:8px 5px}.app-diagram{gap:2px}.app-connector{flex-basis:8px}}
/* Nuxt router scrolls to #hash using scroll-margin-top only, so offset targets below the sticky header */
.mana-page [id]{scroll-margin-top:92px}
@media(max-width:1080px){.mana-page [id]{scroll-margin-top:78px}}
</style>
