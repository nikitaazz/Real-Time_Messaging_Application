<template>
  <q-page class="landing">
    <!-- Top bar: logo, theme switch, and the way into the app -->
    <header class="landing-nav">
      <div class="landing-container landing-nav-inner">
        <router-link to="/" class="landing-brand" aria-label="BeBe home">
          <img src="icons/favicon-96x96.png" alt="" width="32" height="32" />
          <span>BeBe</span>
        </router-link>
        <div class="landing-nav-actions">
          <q-btn
            class="theme-toggle"
            flat
            round
            :icon="isDark ? 'light_mode' : 'dark_mode'"
            :aria-label="isDark ? 'Use light theme' : 'Use dark theme'"
            @click="toggleTheme"
          />
          <q-btn
            v-if="auth.isLoggedIn"
            unelevated
            no-caps
            color="primary"
            label="Open chat"
            to="/main"
          />
          <template v-else>
            <q-btn
              flat
              no-caps
              class="landing-nav-login"
              label="Log in"
              to="/login"
            />
            <q-btn
              unelevated
              no-caps
              color="primary"
              label="Create account"
              to="/registration"
            />
          </template>
        </div>
      </div>
    </header>

    <!-- Hero -->
    <section class="landing-container landing-hero">
      <div class="landing-hero-text">
        <p class="landing-eyebrow">Real-time chat for your people</p>
        <h1>
          Thoughtful conversations,
          <span>made simple.</span>
        </h1>
        <p class="landing-lead">
          BeBe brings your team together in public and private channels.
          Messages arrive instantly, @mentions make sure nothing gets missed,
          and one command line does the rest.
        </p>
        <!-- Logged in: who you are, before the way back into the chat -->
        <div v-if="auth.user" class="landing-welcome">
          <span class="landing-welcome-avatar">
            {{ auth.user.nickName.charAt(0).toUpperCase() }}
            <span
              class="landing-welcome-status"
              :class="`status-${auth.user.status}`"
            />
          </span>
          <span class="landing-welcome-text">
            <span class="landing-welcome-line">
              Welcome back,
              <strong>{{ auth.user.nickName }}</strong>
            </span>
            <small>{{ STATUS_LABELS[auth.user.status] }}</small>
          </span>
        </div>
        <div class="landing-cta">
          <template v-if="auth.isLoggedIn">
            <q-btn
              size="lg"
              unelevated
              no-caps
              color="primary"
              label="Open chat"
              icon-right="arrow_forward"
              to="/main"
            />
          </template>
          <template v-else>
            <q-btn
              size="lg"
              unelevated
              no-caps
              color="primary"
              label="Create account"
              icon-right="arrow_forward"
              to="/registration"
            />
            <q-btn
              size="lg"
              outline
              no-caps
              color="primary"
              label="Log in"
              to="/login"
            />
          </template>
        </div>
        <ul class="landing-points">
          <li><q-icon name="check_circle" /> Works in the browser</li>
          <li
            ><q-icon name="check_circle" /> Installable on desktop and phone</li
          >
          <li><q-icon name="check_circle" /> Light and dark theme</li>
        </ul>
      </div>

      <!-- A small picture of the chat, drawn in HTML so it follows the theme -->
      <div
        class="landing-hero-visual"
        role="img"
        aria-label="Preview of a BeBe channel: a message that mentions ed is highlighted, and anna is typing a reply"
      >
        <div class="mock" aria-hidden="true">
          <div class="mock-bar"><span /><span /><span /></div>
          <div class="mock-body">
            <div class="mock-sidebar">
              <div class="mock-app">BeBe</div>
              <div class="mock-label">Channels</div>
              <div class="mock-channel mock-channel-invited">
                <span class="mock-hash">#</span> launch
                <small>Invitation</small>
              </div>
              <div class="mock-channel mock-channel-active">
                <span class="mock-hash">#</span> general
              </div>
              <div class="mock-channel">
                <span class="mock-hash">#</span> design
              </div>
              <div class="mock-channel">
                <q-icon name="lock" size="12px" class="mock-hash" /> team
              </div>
              <div class="mock-me">
                <span class="mock-avatar mock-avatar-me">E</span>
                <span>
                  ed
                  <small
                    ><span class="mock-dot mock-dot-online" /> Online</small
                  >
                </span>
              </div>
            </div>

            <div class="mock-chat">
              <div class="mock-header">
                <strong># general</strong>
                <small>Public channel · 4 members</small>
              </div>
              <div class="mock-messages">
                <div
                  v-for="message in mockMessages"
                  :key="message.time"
                  class="mock-message"
                  :class="{ 'mock-message-mention': message.mention }"
                >
                  <span class="mock-avatar">{{
                    message.author.charAt(0).toUpperCase()
                  }}</span>
                  <div>
                    <div class="mock-meta">
                      <strong>{{ message.author }}</strong> {{ message.time }}
                    </div>
                    <div class="mock-bubble">
                      <mark v-if="message.mention">@ed</mark>
                      {{ message.text }}
                    </div>
                  </div>
                </div>
              </div>
              <div class="mock-typing">
                <span class="mock-typing-name">anna</span> is typing<span
                  class="mock-typing-dots"
                  ><i /><i /><i
                /></span>
              </div>
              <div class="mock-draft">
                <em>Great, I'll update the changelog</em
                ><span class="mock-caret" />
              </div>
              <div class="mock-input">
                <q-icon name="chat_bubble_outline" size="16px" />
                <span>Message #general, or type / for a command</span>
                <q-icon name="send" size="16px" class="mock-send" />
              </div>
            </div>
          </div>
        </div>

        <div class="mock-toast" aria-hidden="true">
          <img src="icons/favicon-96x96.png" alt="" width="36" height="36" />
          <div>
            <strong>marek in #general</strong>
            <span>@ed can you check the invite flow…</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Features -->
    <section class="landing-section">
      <div class="landing-container">
        <p class="landing-eyebrow">Features</p>
        <h2>Everything a team chat needs</h2>
        <p class="landing-section-lead">
          From the first channel to the thousandth message, BeBe keeps every
          conversation in one calm place.
        </p>
        <div class="feature-grid">
          <article
            v-for="feature in features"
            :key="feature.title"
            class="feature-card"
          >
            <div class="feature-icon"><q-icon :name="feature.icon" /></div>
            <h3>{{ feature.title }}</h3>
            <p>{{ feature.text }}</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Slash commands -->
    <section class="landing-section landing-section-alt">
      <div class="landing-container landing-commands">
        <div>
          <p class="landing-eyebrow">Command line</p>
          <h2>One line for messages and commands</h2>
          <p class="landing-section-lead">
            The command line stays at the bottom of every channel. Type to send
            a message, or start with <code>/</code> to manage channels and
            members. <code>/help</code> lists everything at any time.
          </p>
        </div>
        <div class="command-panel">
          <div class="command-input">
            <q-icon name="chat_bubble_outline" size="18px" />
            <span>/join design private</span><span class="mock-caret" />
          </div>
          <dl class="command-list">
            <div v-for="command in commands" :key="command.name">
              <dt>
                <code>{{ command.name }}</code>
                <span v-if="command.argument">{{ command.argument }}</span>
              </dt>
              <dd>{{ command.text }}</dd>
            </div>
          </dl>
        </div>
      </div>
    </section>

    <!-- Team -->
    <footer class="landing-footer">
      <div class="landing-container landing-footer-inner">
        <div class="landing-brand">
          <img src="icons/favicon-96x96.png" alt="" width="28" height="28" />
          <span>BeBe</span>
        </div>
        <p>
          A VPWA semester project by
          <strong>Zakharii Okseniuk</strong> and
          <strong>Mykyta Nosenko</strong>, 2026.
        </p>
        <a
          class="landing-footer-link"
          href="https://github.com/nikitaazz/Real-Time_Messaging_Application"
          target="_blank"
          rel="noopener"
          ><q-icon name="code" /> Source on GitHub</a
        >
      </div>
    </footer>
  </q-page>
</template>

<script setup lang="ts">
import { useTheme } from "@/composables/useTheme";
import { STATUS_LABELS, useAuthStore } from "@/stores/auth";

const { isDark, toggleTheme } = useTheme();
const auth = useAuthStore();

/** The example conversation in the hero picture. */
const mockMessages = [
  {
    author: "anna",
    time: "09:41",
    text: "Morning! The release notes are ready for review.",
    mention: false
  },
  {
    author: "marek",
    time: "09:42",
    text: "can you check the invite flow before the demo?",
    mention: true
  },
  {
    author: "ed",
    time: "09:43",
    text: "On it, give me ten minutes.",
    mention: false
  }
];

const features = [
  {
    icon: "tag",
    title: "Public and private channels",
    text: "Anyone can join a public channel. Private ones are invite-only, and whoever creates a channel is its admin."
  },
  {
    icon: "bolt",
    title: "Instant delivery",
    text: "Messages, invitations and status changes arrive in real time, in every open tab."
  },
  {
    icon: "alternate_email",
    title: "@mentions",
    text: "Write @nickname to address someone. The message stands out in their history."
  },
  {
    icon: "keyboard",
    title: "Drafts you can watch",
    text: "See who is typing, and click their name to watch the draft appear letter by letter."
  },
  {
    icon: "notifications",
    title: "Notifications",
    text: "Get notified while BeBe is in the background, or only when someone mentions you."
  },
  {
    icon: "do_not_disturb_on",
    title: "Online, DND, Offline",
    text: "Do not disturb silences notifications. Offline pauses messages until you are back."
  },
  {
    icon: "history",
    title: "The whole history",
    text: "Scroll up through every message ever sent; older ones load as you go."
  },
  {
    icon: "install_mobile",
    title: "Install it",
    text: "Add BeBe to your desktop or home screen and open it like any other app."
  }
];

const commands = [
  {
    name: "/join",
    argument: "channel [private]",
    text: "Join a public channel, or create a new one and become its admin."
  },
  {
    name: "/invite",
    argument: "nickname",
    text: "Invite someone. In a private channel, only the admin can."
  },
  {
    name: "/kick",
    argument: "nickname",
    text: "Vote to remove a member; three votes mean a ban."
  },
  {
    name: "/revoke",
    argument: "nickname",
    text: "Admin: remove someone from a private channel."
  },
  { name: "/list", argument: "", text: "See who is here and their status." },
  { name: "/cancel", argument: "", text: "Leave the channel." },
  {
    name: "/quit",
    argument: "",
    text: "Admin: close the channel for everyone."
  }
];
</script>

<style scoped>
/* Colors come from the theme variables in src/css/app.scss (light and dark) */
.landing {
  /* The glow behind the chat picture must not make the page scroll sideways;
     clip (unlike hidden) keeps the sticky top bar working */
  overflow-x: clip;
  background: var(--page);
  color: var(--ink);
}

.landing-container {
  width: min(100% - 32px, 1160px);
  margin-inline: auto;
}

/* Top bar */
.landing-nav {
  position: sticky;
  top: 0;
  z-index: 10;
  background: color-mix(in srgb, var(--page) 86%, transparent);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
}

.landing-nav-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  min-height: 64px;
}

.landing-brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: var(--ink);
  font-size: 1.25rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  text-decoration: none;
}

.landing-nav-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

.landing-nav-login {
  color: var(--ink);
}

/* Hero */
.landing-hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1.05fr);
  align-items: center;
  gap: 56px;
  padding-block: 72px 96px;
}

.landing-eyebrow {
  margin: 0 0 12px;
  color: var(--link);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.landing-hero h1 {
  margin: 0;
  font-size: clamp(2.5rem, 5.2vw, 4rem);
  font-weight: 800;
  line-height: 1.04;
  letter-spacing: -0.05em;
}

.landing-hero h1 span {
  display: block;
  color: var(--accent);
}

.landing-lead {
  max-width: 34rem;
  margin: 22px 0 0;
  color: var(--muted);
  font-size: 1.15rem;
  line-height: 1.6;
}

.landing-cta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
  margin-top: 32px;
}

/* "Welcome back, ed" for a logged-in user, above the Open chat button */
.landing-welcome {
  display: inline-flex;
  align-items: center;
  gap: 14px;
  margin-top: 28px;
  padding: 10px 20px 10px 10px;
  border: 1px solid var(--line);
  border-radius: 999px;
  background: var(--surface);
  box-shadow: 0 10px 30px #3c281412;
}

.landing-welcome-avatar {
  position: relative;
  display: inline-grid;
  flex: none;
  place-items: center;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--accent);
  color: #fff;
  font-size: 1.3rem;
  font-weight: 800;
}

.landing-welcome-status {
  position: absolute;
  right: 0;
  bottom: 0;
  width: 14px;
  height: 14px;
  border: 2px solid var(--surface);
  border-radius: 50%;
}

.landing-welcome-text {
  display: flex;
  flex-direction: column;
  font-size: 1.25rem;
  line-height: 1.3;
}

.landing-welcome-line {
  color: var(--muted);
}

.landing-welcome-line strong {
  color: var(--ink);
  font-weight: 800;
  letter-spacing: -0.02em;
}

.landing-welcome-text small {
  color: var(--muted);
  font-size: 0.85rem;
}

.landing-points {
  display: flex;
  flex-wrap: wrap;
  gap: 10px 22px;
  margin: 28px 0 0;
  padding: 0;
  color: var(--muted);
  font-size: 0.92rem;
  list-style: none;
}

.landing-points li {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.landing-points .q-icon {
  color: #21ba45;
  font-size: 18px;
}

/* The chat picture */
.landing-hero-visual {
  position: relative;
}

.landing-hero-visual::before {
  content: "";
  position: absolute;
  inset: -12% -8%;
  z-index: 0;
  background: radial-gradient(
    closest-side,
    color-mix(in srgb, var(--accent) 22%, transparent),
    transparent
  );
}

.mock {
  position: relative;
  z-index: 1;
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: var(--surface);
  box-shadow: 0 30px 80px #3c28141f;
  font-size: 13px;
}

.mock-bar {
  display: flex;
  gap: 6px;
  padding: 10px 14px;
  background: var(--surface-muted);
  border-bottom: 1px solid var(--line);
}

.mock-bar span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--line);
}

.mock-body {
  display: grid;
  grid-template-columns: 148px minmax(0, 1fr);
  min-height: 380px;
}

.mock-sidebar {
  display: flex;
  flex-direction: column;
  gap: 4px;
  padding: 16px 10px;
  background: var(--sidebar);
  color: #f8f5ef;
}

.mock-app {
  padding: 0 6px 10px;
  font-size: 15px;
  font-weight: 800;
}

.mock-label {
  padding: 4px 6px;
  color: var(--sidebar-muted);
  font-size: 10px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.mock-channel {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 4px;
  padding: 7px 8px;
  border-radius: 8px;
}

.mock-channel small {
  flex-basis: 100%;
  padding-left: 14px;
  color: #b8e8cd;
  font-size: 10px;
}

.mock-hash {
  color: var(--sidebar-muted);
}

.mock-channel-active {
  background: var(--accent);
  color: #fff;
}

.mock-channel-active .mock-hash {
  color: #fff;
}

.mock-channel-invited {
  background: #315042;
  border-left: 3px solid #79d2a3;
}

.mock-me {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: auto;
  padding: 8px 6px 0;
  font-weight: 600;
}

.mock-me small {
  display: flex;
  align-items: center;
  gap: 4px;
  color: var(--sidebar-muted);
  font-size: 10px;
  font-weight: 400;
}

.mock-dot {
  display: inline-block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.mock-dot-online {
  background: #21ba45;
}

.mock-chat {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.mock-header {
  display: flex;
  flex-direction: column;
  padding: 12px 16px;
  border-bottom: 1px solid var(--line);
}

.mock-header small {
  color: var(--muted);
  font-size: 11px;
}

.mock-messages {
  flex: 1;
  padding: 14px 16px 4px;
}

.mock-message {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
}

.mock-avatar {
  display: inline-grid;
  flex: none;
  place-items: center;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: color-mix(in srgb, var(--ink) 12%, var(--surface));
  color: var(--ink);
  font-size: 11px;
  font-weight: 700;
}

.mock-avatar-me {
  background: var(--accent);
  color: #fff;
}

.mock-meta {
  color: var(--muted);
  font-size: 11px;
}

.mock-meta strong {
  margin-right: 4px;
  color: var(--ink);
}

.mock-bubble {
  margin-top: 3px;
  padding: 7px 10px;
  border-radius: 4px 12px 12px;
  background: var(--surface-muted);
  box-shadow: 0 1px 3px #1d234012;
}

/* Same look as a message that mentions the user in the real chat (UC6) */
.mock-message-mention .mock-bubble {
  border-left: 3px solid var(--accent);
  background: color-mix(in srgb, var(--accent) 14%, var(--surface-muted));
}

.mock-bubble mark {
  padding: 0 3px;
  border-radius: 4px;
  background: color-mix(in srgb, var(--accent) 30%, transparent);
  color: inherit;
  font-weight: 600;
}

.mock-typing {
  padding: 0 16px 4px;
  color: var(--muted);
  font-size: 11px;
}

.mock-typing-name {
  color: var(--link);
  font-weight: 600;
  text-decoration: underline;
}

.mock-typing-dots i {
  display: inline-block;
  width: 3px;
  height: 3px;
  margin-left: 2px;
  border-radius: 50%;
  background: currentColor;
  animation: typing-dot 1.2s infinite ease-in-out;
}

.mock-typing-dots i:nth-child(2) {
  animation-delay: 0.15s;
}

.mock-typing-dots i:nth-child(3) {
  animation-delay: 0.3s;
}

.mock-draft {
  margin: 0 16px 8px;
  padding: 6px 10px;
  border: 1px dashed var(--line);
  border-radius: 8px;
  background: var(--surface-muted);
  font-size: 12px;
}

.mock-caret {
  display: inline-block;
  width: 1.5px;
  height: 1.1em;
  margin-left: 1px;
  vertical-align: text-bottom;
  background: currentColor;
  animation: caret-blink 1s steps(1) infinite;
}

.mock-input {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0 12px 12px;
  padding: 9px 12px;
  border: 1px solid var(--line);
  border-radius: 10px;
  color: var(--muted);
  font-size: 12px;
}

.mock-input span {
  flex: 1;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.mock-send {
  color: var(--accent);
}

/* A notification, as Windows shows it while BeBe is in the background (UC8) */
.mock-toast {
  position: absolute;
  right: -18px;
  bottom: -26px;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 10px;
  width: 270px;
  padding: 12px 14px;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: var(--surface);
  box-shadow: 0 18px 50px #3c281429;
  font-size: 12px;
  animation: toast-in 0.6s 0.8s both ease-out;
}

.mock-toast img {
  flex: none;
  border-radius: 8px;
}

.mock-toast div {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.mock-toast span {
  overflow: hidden;
  color: var(--muted);
  white-space: nowrap;
  text-overflow: ellipsis;
}

/* Sections */
.landing-section {
  padding-block: 88px;
}

.landing-section-alt {
  background: var(--surface);
  border-block: 1px solid var(--line);
}

.landing-section h2 {
  margin: 0;
  font-size: clamp(1.8rem, 3.4vw, 2.6rem);
  font-weight: 800;
  line-height: 1.12;
  letter-spacing: -0.04em;
}

.landing-section-lead {
  max-width: 38rem;
  margin: 16px 0 0;
  color: var(--muted);
  font-size: 1.05rem;
  line-height: 1.6;
}

.landing-section-lead code {
  padding: 1px 6px;
  border-radius: 6px;
  background: var(--surface-muted);
  color: var(--ink);
  font-size: 0.92em;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 18px;
  margin-top: 44px;
}

.feature-card {
  padding: 22px;
  border: 1px solid var(--line);
  border-radius: 14px;
  background: var(--surface);
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.feature-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 18px 50px #3c281412;
}

.feature-icon {
  display: inline-grid;
  place-items: center;
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: color-mix(in srgb, var(--accent) 14%, var(--surface));
  color: var(--accent);
  font-size: 22px;
}

.feature-card h3 {
  margin: 16px 0 6px;
  font-size: 1.05rem;
  font-weight: 700;
  line-height: 1.3;
  letter-spacing: -0.01em;
}

.feature-card p {
  margin: 0;
  color: var(--muted);
  font-size: 0.92rem;
  line-height: 1.55;
}

/* Command line section */
.landing-commands {
  display: grid;
  grid-template-columns: minmax(0, 0.9fr) minmax(0, 1.1fr);
  align-items: center;
  gap: 56px;
}

/* Dark in both themes, like the channel panel of the app */
.command-panel {
  padding: 22px;
  border-radius: 16px;
  background: var(--sidebar);
  color: #f8f5ef;
  box-shadow: 0 30px 80px #3c28141f;
}

.command-input {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 14px;
  border: 1px solid var(--accent);
  border-radius: 10px;
  font-family: Consolas, Menlo, monospace;
}

.command-input .q-icon {
  color: var(--sidebar-muted);
}

.command-list {
  margin: 18px 0 0;
}

.command-list div {
  display: grid;
  grid-template-columns: 190px minmax(0, 1fr);
  gap: 12px;
  padding: 10px 4px;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.command-list dt {
  font-family: Consolas, Menlo, monospace;
  font-size: 0.9rem;
}

.command-list dt code {
  color: #f29a55;
  font-weight: 700;
}

/* Vue drops the line break between <code> and <span>, so the gap is set here */
.command-list dt span {
  margin-left: 0.6ch;
  color: var(--sidebar-muted);
}

.command-list dd {
  margin: 0;
  color: #dfe5ea;
  font-size: 0.92rem;
}

/* Footer */
.landing-footer {
  padding-block: 32px;
  color: var(--muted);
}

.landing-footer-inner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.landing-footer p {
  margin: 0;
}

.landing-footer strong {
  color: var(--ink);
}

.landing-footer-link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: var(--link);
  font-weight: 600;
  text-decoration: none;
}

.landing-footer-link:hover {
  text-decoration: underline;
}

/* Animations */
@keyframes caret-blink {
  50% {
    opacity: 0;
  }
}

@keyframes typing-dot {
  0%,
  60%,
  100% {
    transform: translateY(0);
  }
  30% {
    transform: translateY(-3px);
  }
}

@keyframes toast-in {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .mock-caret,
  .mock-typing-dots i,
  .mock-toast {
    animation: none;
  }

  .feature-card {
    transition: none;
  }
}

/* Tablet */
@media (max-width: 1023px) {
  .landing-hero,
  .landing-commands {
    grid-template-columns: minmax(0, 1fr);
    gap: 48px;
  }

  .landing-hero {
    padding-block: 48px 72px;
  }

  .feature-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .mock-toast {
    right: 12px;
  }
}

/* Phone */
@media (max-width: 599px) {
  .landing-nav-login {
    display: none;
  }

  .landing-section {
    padding-block: 64px;
  }

  .feature-grid {
    grid-template-columns: minmax(0, 1fr);
  }

  .mock-body {
    grid-template-columns: minmax(0, 1fr);
  }

  .mock-sidebar,
  .mock-toast {
    display: none;
  }

  .command-list div {
    grid-template-columns: minmax(0, 1fr);
    gap: 2px;
  }
}
</style>
