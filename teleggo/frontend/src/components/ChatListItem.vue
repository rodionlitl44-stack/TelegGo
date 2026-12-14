<script setup lang="ts">
import { useTelegramStore, type ChatItem } from '../stores/telegram'
import { getInitials } from '../utils/format'
import ChatActionLabel from './ChatActionLabel.vue'

const props = defineProps<{ chat: ChatItem }>()
const tg = useTelegramStore()

const isOnline = () =>
  !!props.chat.privateUserId && tg.userStatuses[props.chat.privateUserId] === 'в сети'
</script>

<template>
  <div
    :class="[
      'group flex w-full items-center gap-3 rounded-2xl px-2.5 py-2 transition',
      tg.activeChatId === chat.id ? 'bg-[#0a84ff]/20 text-white' : 'hover:bg-white/[0.05] text-white/85',
    ]"
  >
    <button
      type="button"
      :class="[
        'relative h-11 w-11 shrink-0 rounded-full transition',
        chat.isPrivate ? 'hover:ring-2 hover:ring-[#0a84ff]/60' : '',
      ]"
      :title="chat.isPrivate ? 'Открыть профиль' : chat.title"
      @click.stop="chat.privateUserId ? tg.openUserProfile(chat.privateUserId) : tg.selectChat(chat.id)"
    >
      <img
        v-if="chat.avatarUrl"
        :src="chat.avatarUrl"
        :alt="chat.title"
        class="h-11 w-11 rounded-full object-cover transition-opacity duration-300"
      />
      <span
        v-else
        class="flex h-11 w-11 items-center justify-center rounded-full bg-gradient-to-br from-white/15 to-white/5 text-xs font-semibold text-white/90"
      >
        {{ getInitials(chat.title) }}
      </span>
      <Transition name="status-dot">
        <span
          v-if="isOnline()"
          class="absolute -bottom-0.5 -right-0.5 h-3 w-3 rounded-full border-2 border-[#111114] bg-[#30d158]"
          title="В сети"
        />
      </Transition>
    </button>

    <button type="button" class="min-w-0 flex-1 text-left" @click="tg.selectChat(chat.id)">
      <span class="flex items-center justify-between gap-2">
        <span class="truncate text-[14px] font-medium">{{ chat.title }}</span>
        <span class="flex shrink-0 items-center gap-1.5">
          <svg v-if="chat.isPinned" class="h-3.5 w-3.5 text-white/35" viewBox="0 0 24 24" fill="currentColor">
            <path d="M16 12V4h1V2H7v2h1v8l-2 2v2h5.2v6h1.6v-6H18v-2l-2-2z" />
          </svg>
          <span v-if="chat.unreadCount" class="rounded-full bg-[#0a84ff] px-2 py-0.5 text-[11px] font-semibold text-white">
            {{ chat.unreadCount }}
          </span>
        </span>
      </span>
      <span class="mt-0.5 flex min-w-0 items-center gap-1.5 text-xs text-white/45">
        <img
          v-if="chat.lastMessagePhotoUrl && !tg.typingChats[chat.id]"
          :src="chat.lastMessagePhotoUrl"
          alt=""
          class="h-4 w-4 shrink-0 rounded object-cover"
        />
        <Transition name="status-fade" mode="out-in">
          <span
            v-if="tg.typingChats[chat.id]"
            :key="`typing-${chat.id}`"
            class="flex min-w-0 items-center text-[#0a84ff]"
          >
            <ChatActionLabel :text="tg.typingChats[chat.id] || ''" />
          </span>
          <span v-else key="preview" class="truncate">
            {{ chat.lastMessage || (chat.lastMessagePhotoUrl ? '' : 'Нет сообщений') }}
          </span>
        </Transition>
      </span>
    </button>

    <button
      type="button"
      :class="[
        'flex h-7 w-7 shrink-0 items-center justify-center rounded-full text-white/35 transition hover:bg-white/10 hover:text-white focus-visible:opacity-100',
        chat.isArchived ? 'opacity-100' : 'opacity-0 group-hover:opacity-100',
      ]"
      :title="chat.isArchived ? 'Вернуть в основные чаты' : 'Скрыть в архиве'"
      @click.stop="tg.toggleArchive(chat.id)"
    >
      <svg
        v-if="chat.isArchived"
        class="h-4 w-4"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path d="M12 15V9" />
        <path d="M9.5 11.5L12 9l2.5 2.5" />
        <path d="M4 8h16v11a2 2 0 01-2 2H6a2 2 0 01-2-2V8z" />
        <path d="M3 4h18v4H3z" />
      </svg>
      <svg
        v-else
        class="h-4 w-4"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
      >
        <path d="M4 8h16v11a2 2 0 01-2 2H6a2 2 0 01-2-2V8z" />
        <path d="M3 4h18v4H3z" />
        <path d="M10 12h4" />
      </svg>
    </button>
  </div>
</template>
