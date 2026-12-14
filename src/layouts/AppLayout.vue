<template>
  <div class="app-container">
    <!-- Skip navigation link for accessibility -->
    <a href="#workspace-main" class="skip-link">Skip to workspace</a>

    <!-- ── Top Navbar (Full Width Across Top) ────────────────────────── -->
    <header class="app-navbar glass" role="banner">
      <!-- Left: Brand Logo -->
      <div class="navbar-left">
        <!-- Brand Logo & Workspace Tag -->
        <router-link
          to="/app/dashboard"
          class="logo-container app-navbar-brand-link"
          title="TrackDeal Home"
        >
          <img
            :src="isDarkMode ? '/trackdeal_logo_dark.png' : '/trackdeal_logo.png'"
            alt="TrackDeal"
            class="brand-logo-img trackdeal-nav-logo"
          />
        </router-link>
      </div>

      <!-- Center: Centered Global Search Input -->
      <div class="navbar-center flex">
        <div class="search-box" role="search" @click="globalSearchOpen = true">
          <input
            type="text"
            placeholder="Search or press Ctrl + K..."
            aria-label="Global search"
            readonly
          />
          <span class="search-command-pill" aria-hidden="true">Ctrl + K</span>
        </div>
      </div>

      <!-- Right: Actions & User Profile Pill -->
      <div class="navbar-right">
        <!-- Quick Add Action Button (Hidden on small mobile where bottom nav FAB is present) -->
        <button
          @click="quickAddOpen = true"
          class="quick-add-btn hidden sm:flex"
          title="Quick Add Record"
        >
          <PhPlus :size="14" weight="bold" />
          <span class="hidden sm:inline">Add</span>
        </button>

        <!-- Quick Search Launcher Button for Mobile -->
        <button
          @click="globalSearchOpen = true"
          class="action-btn flex sm:hidden"
          title="Search"
          aria-label="Search leads, students and pages"
        >
          <PhMagnifyingGlass :size="20" weight="regular" />
        </button>

        <!-- Theme Toggle Button (Commented out per request) -->
        <!-- <button
          @click="toggleTheme"
          class="action-btn"
          :title="isDarkMode ? 'Switch to light mode' : 'Switch to dark mode'"
          :aria-label="
            isDarkMode ? 'Switch to light mode' : 'Switch to dark mode'
          "
        >
          <PhSun v-if="isDarkMode" :size="20" weight="regular" />
          <PhMoon v-else :size="20" weight="regular" />
        </button> -->

        <!-- Notifications Bell with Unread Badge -->
        <button
          @click="toggleNotifications"
          class="action-btn relative"
          :title="
            unreadCount > 0
              ? `${unreadCount} unread notifications`
              : 'Notifications'
          "
          aria-label="Notifications"
        >
          <PhBell :size="20" weight="regular" />
          <span v-if="unreadCount > 0" class="badge">
            {{ unreadCount > 9 ? "9+" : unreadCount }}
          </span>
        </button>

        <!-- Admin Settings Direct Icon (Only for Org Admin) -->
        <button
          v-if="isOrgAdmin"
          @click="$router.push('/app/settings')"
          :class="[
            'action-btn hidden sm:flex',
            { 'action-btn-active': route.path.startsWith('/app/settings') },
          ]"
          title="System Settings"
          aria-label="System Settings"
        >
          <PhGearSix :size="20" weight="regular" />
        </button>

        <!-- User Profile Pill -->
        <div
          class="user-profile"
          @click="toggleUserMenu"
          @keydown.enter="toggleUserMenu"
          @keydown.space.prevent="toggleUserMenu"
          @keydown.esc="userMenuOpen = false"
          tabindex="0"
          role="button"
          :aria-expanded="userMenuOpen"
          aria-haspopup="menu"
          :aria-label="`User menu — ${userName}`"
        >
          <div class="user-avatar" aria-hidden="true">
            {{ userInitials }}
          </div>
          <div class="user-info-brief hidden sm:flex">
            <span class="user-name">{{ userName }}</span>
            <span class="user-role">{{ userRoleName }}</span>
          </div>
          <PhCaretDown
            :size="15"
            weight="bold"
            class="dropdown-arrow hidden sm:block"
            :class="{ 'arrow-open': userMenuOpen }"
            aria-hidden="true"
          />

          <!-- Profile Dropdown Menu -->
          <Transition name="dropdown">
            <div
              v-if="userMenuOpen"
              v-click-outside="() => (userMenuOpen = false)"
              class="dropdown-menu shadow-lg"
              role="menu"
              @click.stop
            >
              <div class="dropdown-header">
                <p class="user-name-full">{{ userName }}</p>
                <p class="email-display">{{ userEmail }}</p>
              </div>
              <div class="dropdown-divider"></div>
              <router-link
                v-if="isOrgAdmin"
                to="/app/settings"
                class="dropdown-item"
                role="menuitem"
                @click="userMenuOpen = false"
              >
                <PhGearSix :size="16" /> Settings
              </router-link>
              <div v-if="isOrgAdmin" class="dropdown-divider"></div>
              <button
                @click="handleAccountDeletionRequest"
                class="dropdown-item deletion-request-btn"
                role="menuitem"
                :disabled="deletionRequestPending || isRequestingDeletion"
              >
                <PhTrash :size="16" />
                {{ deletionRequestPending ? "Deletion request pending" : "Request account deletion" }}
              </button>
              <div class="dropdown-divider"></div>
              <button
                @click="handleLogout"
                class="dropdown-item logout-btn"
                role="menuitem"
              >
                <PhSignOut :size="16" /> Sign out
              </button>
            </div>
          </Transition>
        </div>
      </div>
    </header>

    <!-- ── Layout Body (Sidebar + Unified Main Content Container) ───── -->
    <div class="layout-body">
      <!-- Desktop Floating Sidebar -->
      <aside
        class="floating-sidebar hidden lg:flex flex-col flex-shrink-0 select-none"
        :class="[sidebarCollapsed ? 'sidebar-collapsed w-[72px]' : 'w-[250px]']"
        aria-label="Main navigation"
      >
        <!-- Navigation List -->
        <nav
          class="sidebar-nav flex-1 overflow-y-auto overflow-x-hidden p-3 space-y-0.5"
        >
          <template
            v-for="(group, groupIndex) in filteredMenuGroups"
            :key="group.title"
          >
            <!-- Section Header -->
            <div
              v-if="!sidebarCollapsed"
              class="sidebar-group-header px-2 pt-3 pb-1 text-[10px] font-bold uppercase tracking-wider text-slate-400 dark:text-slate-500"
            >
              {{ group.title }}
            </div>
            <div
              v-else-if="groupIndex > 0"
              class="my-2 border-t border-slate-200/50 dark:border-neutral-800 mx-2"
            ></div>

            <!-- Nav Item Link -->
            <router-link
              v-for="item in group.items"
              :key="item.name"
              :to="item.to"
              :title="sidebarCollapsed ? item.name : undefined"
              class="nav-link flex items-center rounded-xl transition-all duration-150 relative group"
              :class="[
                sidebarCollapsed
                  ? 'h-10 w-10 mx-auto justify-center'
                  : 'h-10 px-3 gap-3',
                isActiveRoute(item) ? 'active' : 'inactive',
              ]"
            >
              <component
                :is="item.icon"
                :size="19"
                :weight="isActiveRoute(item) ? 'bold' : 'regular'"
                class="nav-icon shrink-0 transition-all"
              />
              <span
                v-if="!sidebarCollapsed"
                class="truncate text-[13px] font-medium tracking-tight"
              >
                {{ item.name }}
              </span>

              <!-- Tooltip on collapsed hover -->
              <div
                v-if="sidebarCollapsed"
                class="absolute left-full ml-3 px-2.5 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap pointer-events-none opacity-0 group-hover:opacity-100 transition-opacity duration-150 z-50 shadow-xl bg-neutral-900 text-white dark:bg-white dark:text-neutral-900"
              >
                {{ item.name }}
              </div>
            </router-link>
          </template>
        </nav>

        <!-- Sidebar Footer: Red Sign Out Button + Round Collapse Toggle -->
        <div
          class="sidebar-footer p-3 border-t border-slate-100 dark:border-neutral-800/80 flex items-center gap-2"
        >
          <button
            @click="handleLogout"
            :class="[
              'logout-action-btn flex items-center justify-center gap-2 transition-all',
              sidebarCollapsed
                ? 'w-10 h-10 p-0 rounded-xl'
                : 'flex-1 h-9 px-3 rounded-xl text-xs font-semibold',
            ]"
            title="Sign Out"
            aria-label="Sign Out"
          >
            <PhSignOut :size="18" weight="bold" />
            <span v-if="!sidebarCollapsed">Sign Out</span>
          </button>
          <button
            @click="toggleSidebar"
            class="toggle-btn w-8 h-8 rounded-full flex items-center justify-center shrink-0 transition-all"
            :title="sidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
            aria-label="Toggle sidebar"
          >
            <component
              :is="sidebarCollapsed ? PhCaretRight : PhCaretLeft"
              :size="14"
              weight="bold"
            />
          </button>
        </div>
      </aside>

      <!-- Main Layout Container (Scrollable Content Canvas + Docked Footer) -->
      <div
        class="main-layout-container flex-1 flex flex-col min-w-0 overflow-hidden"
      >
        <!-- Main Scrollable Content Area: ONLY THIS SCROLLS -->
        <main
          id="workspace-main"
          tabindex="-1"
          class="content flex-1 min-h-0 overflow-y-auto overflow-x-hidden w-full max-w-full min-w-0 px-3 py-4 sm:px-6 lg:px-8 lg:py-6"
        >
          <!-- Dynamic Workspace Breadcrumb Header -->
          <nav
            class="breadcrumb-bar flex items-center gap-1.5 text-xs text-slate-400 dark:text-slate-500 mb-4 select-none"
            aria-label="Breadcrumb"
          >
            <span>Workspace</span>
            <PhCaretRight
              :size="11"
              class="text-slate-300 dark:text-slate-600"
            />
            <span class="font-semibold text-slate-700 dark:text-slate-200 truncate">{{
              activePageName
            }}</span>
          </nav>

          <!-- Nested Route View with Page Fade Transition -->
          <router-view v-slot="{ Component }">
            <Transition name="page-fade" mode="out-in">
              <component
                :is="Component"
                :key="route?.fullPath || 'workspace'"
              />
            </Transition>
          </router-view>
        </main>

        <!-- Enterprise Docked Footer (Desktop only) -->
        <footer
          class="app-footer shrink-0 hidden lg:flex items-center justify-between px-6 select-none"
          role="contentinfo"
        >
          <div
            class="footer-left flex items-center gap-2 text-xs font-medium text-slate-500 dark:text-slate-400"
          >
            <span
              >&copy; {{ currentYear }} TrackDeal. All rights reserved.</span
            >
          </div>
          <div
            class="footer-right flex items-center gap-2 text-[11px] font-medium text-slate-400 dark:text-slate-500"
          >
            <span>{{
              isEducationWorkspace
                ? "TrackDeal Education CRM"
                : "TrackDeal Enterprise CRM"
            }}</span>
          </div>
        </footer>
      </div>
    </div>

    <!-- ── Mobile Bottom Sheet Menu ──────────────────────────────── -->
    <Teleport to="body">
      <Transition name="backdrop">
        <div
          v-if="mobileMenuOpen"
          class="fixed inset-0 z-[1000] lg:hidden"
          style="
            background-color: rgba(9, 14, 26, 0.45);
            backdrop-filter: blur(6px);
          "
          @click="mobileMenuOpen = false"
        />
      </Transition>
      <Transition name="bottom-sheet">
        <div
          v-if="mobileMenuOpen"
          role="dialog"
          aria-modal="true"
          aria-label="Navigation Menu"
          class="mobile-menu-drawer fixed bottom-0 left-0 right-0 z-[1010] flex flex-col bg-white dark:bg-neutral-900 shadow-2xl lg:hidden"
          style="border-radius: 20px 20px 0 0; max-height: 85vh;"
        >
          <!-- Drag Handle -->
          <div class="flex justify-center pt-3 pb-1 shrink-0 cursor-pointer" @click="mobileMenuOpen = false">
            <div class="w-10 h-1 rounded-full bg-slate-300 dark:bg-slate-600"></div>
          </div>

          <!-- User Profile Card -->
          <div class="px-5 pb-4 pt-2 shrink-0">
            <div class="flex items-center gap-3">
              <div class="user-avatar-themed w-11 h-11 rounded-2xl text-white flex items-center justify-center font-bold text-sm shadow-md" :style="{ backgroundColor: 'hsl(var(--primary, 142 71% 29%))' }">
                {{ userInitials }}
              </div>
              <div class="flex-1 min-w-0">
                <p class="text-sm font-bold text-slate-900 dark:text-slate-100 truncate">{{ userName }}</p>
                <p class="text-[11px] text-slate-500 dark:text-slate-400 truncate">{{ userEmail }}</p>
              </div>
              <button
                @click="mobileMenuOpen = false"
                class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-100 dark:bg-slate-800 text-slate-500 hover:text-slate-800 dark:hover:text-slate-200 transition-colors"
                aria-label="Close menu"
              >
                <PhX :size="16" weight="bold" />
              </button>
            </div>
          </div>

          <!-- Mobile Menu Quick Search Launcher -->
          <div class="px-5 pt-1 pb-3 shrink-0">
            <button
              @click="mobileMenuOpen = false; globalSearchOpen = true"
              class="w-full flex items-center gap-2.5 px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 text-xs font-medium hover:bg-slate-200 dark:hover:bg-slate-700 transition-colors"
            >
              <PhMagnifyingGlass :size="16" weight="bold" class="text-slate-500 dark:text-slate-400 shrink-0" />
              <span>Search leads, students, courses...</span>
            </button>
          </div>

          <!-- Divider -->
          <div class="h-px bg-slate-100 dark:bg-slate-800 mx-5"></div>

          <!-- Navigation List -->
          <nav class="flex-1 overflow-y-auto px-4 py-3 space-y-1" style="-webkit-overflow-scrolling: touch;">
            <template v-for="group in filteredMenuGroups" :key="group.title">
              <div class="px-2 pt-3 pb-1.5 text-[10px] font-bold uppercase tracking-widest text-slate-400 dark:text-slate-500">
                {{ group.title }}
              </div>
              <router-link
                v-for="item in group.items"
                :key="item.name"
                :to="item.to"
                @click="mobileMenuOpen = false"
                class="flex items-center h-12 px-3 gap-3.5 rounded-2xl text-[13px] font-semibold transition-all"
                :class="isActiveRoute(item)
                  ? 'bg-blue-50 dark:bg-blue-950/30 text-blue-700 dark:text-blue-300'
                  : 'text-slate-700 dark:text-slate-200 hover:bg-slate-50 dark:hover:bg-slate-800/60 active:bg-slate-100 dark:active:bg-slate-800'"
              >
                <div
                  class="mobile-nav-icon-box w-9 h-9 rounded-xl flex items-center justify-center shrink-0 transition-colors"
                  :class="isActiveRoute(item)
                    ? 'active bg-blue-100 dark:bg-blue-900/40 text-blue-600 dark:text-blue-400'
                    : 'bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300'"
                >
                  <component
                    :is="item.icon"
                    :size="18"
                    weight="bold"
                    class="shrink-0"
                    style="color: inherit;"
                  />
                </div>
                <span class="truncate">{{ item.name }}</span>
                <PhCaretRight
                  v-if="isActiveRoute(item)"
                  :size="14"
                  weight="bold"
                  class="ml-auto text-blue-500 dark:text-blue-400 shrink-0"
                />
              </router-link>
            </template>
          </nav>

          <!-- Sign Out Button (pinned at bottom) -->
          <div class="px-5 py-4 border-t border-slate-100 dark:border-slate-800 shrink-0" style="padding-bottom: calc(16px + env(safe-area-inset-bottom));">
            <button
              @click="handleAccountDeletionRequest"
              :disabled="deletionRequestPending || isRequestingDeletion"
              class="w-full h-11 mb-2 flex items-center justify-center gap-2.5 rounded-2xl text-sm font-semibold text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-700 disabled:opacity-60"
            >
              <PhTrash :size="17" weight="bold" />
              <span>{{ deletionRequestPending ? "Deletion request pending" : "Request account deletion" }}</span>
            </button>
            <button
              @click="handleLogout"
              class="w-full h-12 flex items-center justify-center gap-2.5 rounded-2xl text-sm font-semibold bg-red-50 dark:bg-red-950/20 text-red-600 dark:text-red-400 border border-red-100 dark:border-red-900/30 transition-colors active:bg-red-100"
            >
              <PhSignOut :size="18" weight="bold" />
              <span>Sign Out</span>
            </button>
          </div>
        </div>
      </Transition>
    </Teleport>

    <!-- ── Notifications Drawer ────────────────────────────────────── -->
    <Teleport to="body">
      <Transition name="backdrop">
        <div
          v-if="notificationsOpen"
          class="fixed inset-0 z-[1000]"
          style="
            background-color: rgba(9, 14, 26, 0.4);
            backdrop-filter: blur(2px);
          "
          @click="notificationsOpen = false"
        />
      </Transition>
      <Transition name="slide-right">
        <div
          v-if="notificationsOpen"
          role="region"
          aria-label="Notifications"
          class="notifications-drawer fixed right-0 top-0 h-full w-80 z-[1010] border-l border-slate-200 dark:border-neutral-800 flex flex-col shadow-2xl bg-white dark:bg-neutral-900"
        >
          <header
            class="h-16 px-4 border-b border-slate-200 dark:border-neutral-800 flex items-center justify-between shrink-0"
          >
            <div class="flex items-center gap-2">
              <PhBell :size="18" class="text-slate-500 dark:text-slate-400" />
              <h3 class="text-sm font-bold text-slate-800 dark:text-slate-100">
                Notifications
              </h3>
              <span
                v-if="unreadCount > 0"
                class="text-[10px] font-bold px-1.5 py-0.5 rounded-full text-white bg-red-500"
              >
                {{ unreadCount }}
              </span>
            </div>
            <div class="flex items-center gap-2">
              <button
                v-if="unreadCount > 0"
                @click="markAllNotificationsRead"
                class="text-xs font-semibold text-blue-600 hover:underline"
              >
                Mark all read
              </button>
              <button
                @click="notificationsOpen = false"
                class="w-7 h-7 flex items-center justify-center rounded-lg text-slate-400 hover:text-slate-600 dark:hover:text-slate-200"
              >
                <PhX :size="15" weight="bold" />
              </button>
            </div>
          </header>

          <div class="flex-1 overflow-y-auto p-3 space-y-2.5">
            <!-- Push Notification Opt-In / Status Banner -->
            <div
              v-if="pushPermission !== 'granted'"
              class="p-3 rounded-xl bg-violet-50 dark:bg-violet-950/30 border border-violet-200 dark:border-violet-900/60 space-y-2"
            >
              <div class="flex items-center gap-2 text-violet-800 dark:text-violet-200 font-bold text-xs">
                <PhBell :size="15" weight="bold" class="text-violet-600 dark:text-violet-400 shrink-0" />
                <span>Mobile & Web Push Alerts</span>
              </div>
              <p class="text-[11px] text-violet-700/80 dark:text-violet-300/80 leading-relaxed">
                Receive instant push notifications for lead assignments, scheduled follow-up reminders, and stage changes.
              </p>
              <button
                type="button"
                @click="handleEnablePush"
                :disabled="isEnablingPush"
                class="w-full h-8 rounded-lg bg-violet-600 hover:bg-violet-700 text-white font-bold text-xs flex items-center justify-center gap-1.5 transition-colors shadow-xs"
              >
                <span v-if="isEnablingPush" class="w-3.5 h-3.5 border-2 border-white border-t-transparent rounded-full animate-spin"></span>
                <span>{{ isEnablingPush ? 'Enabling...' : 'Enable Push Notifications' }}</span>
              </button>
            </div>

            <!-- Push Active Indicator -->
            <div
              v-else
              class="px-3 py-2 rounded-xl bg-slate-50 dark:bg-neutral-800/60 border border-slate-200/60 dark:border-neutral-700/60 flex items-center gap-1.5 text-[11px] text-emerald-600 dark:text-emerald-400 font-semibold"
            >
              <span class="w-2 h-2 rounded-full bg-emerald-500 shrink-0"></span>
              <span class="truncate">Push Alerts Active</span>
            </div>

            <!-- Notifications List -->
            <div
              v-for="item in notificationsList"
              :key="item.id"
              @click="handleNotificationClick(item)"
              class="p-3 rounded-xl border border-slate-200 dark:border-neutral-800 transition-all cursor-pointer hover:border-primary/50"
              :class="
                item.read
                  ? 'opacity-60 bg-transparent'
                  : 'bg-primary/5 dark:bg-primary/10 border-primary/30 dark:border-primary/40'
              "
            >
              <div class="flex justify-between items-start gap-2 mb-1">
                <span class="text-xs font-bold text-slate-800 dark:text-slate-200">{{ item.title }}</span>
                <span class="text-[10px] text-slate-400 shrink-0">{{ item.time }}</span>
              </div>
              <p class="text-xs text-slate-600 dark:text-slate-400 leading-relaxed line-clamp-3">
                {{ item.message }}
              </p>
              <div class="flex items-center justify-between mt-2 pt-1.5 border-t border-slate-100 dark:border-neutral-800/80">
                <span v-if="item.actionUrl" class="text-[10px] font-bold text-primary hover:underline">
                  View details &rarr;
                </span>
                <button
                  v-if="!item.read"
                  type="button"
                  @click.stop="markNotificationRead(item.id)"
                  class="text-[10px] font-semibold text-slate-400 hover:text-slate-600 ml-auto"
                >
                  Mark as read
                </button>
              </div>
            </div>

            <div
              v-if="notificationsList.length === 0"
              class="text-center py-16"
            >
              <PhBellSlash
                :size="32"
                class="mx-auto mb-2 text-slate-300 dark:text-slate-600"
              />
              <p class="text-xs font-medium text-slate-400">
                You're all caught up
              </p>
            </div>
          </div>
        </div>
      </Transition>
    </Teleport>



    <!-- Modals -->
    <GlobalSearchModal
      :isOpen="globalSearchOpen"
      @close="globalSearchOpen = false"
    />
    <QuickAddModal :isOpen="quickAddOpen" @close="quickAddOpen = false" />
    <!-- Mobile Bottom Navigation (Only visible on small screens) -->
    <nav class="mobile-bottom-nav lg:hidden">
      <router-link to="/app/dashboard" class="mobile-nav-item" exact-active-class="active">
        <PhChartBar :size="22" weight="regular" class="nav-icon" />
        <span>Home</span>
      </router-link>
      <router-link to="/app/leads" class="mobile-nav-item" exact-active-class="active">
        <PhUsersThree :size="22" weight="regular" class="nav-icon" />
        <span>Leads</span>
      </router-link>
      
      <!-- Quick Add Fab-style button in the center -->
      <button @click="quickAddOpen = true" class="mobile-nav-fab" aria-label="Quick Add">
        <PhPlus :size="24" weight="bold" />
      </button>
      
      <router-link
        v-if="mobileNavFourthItem"
        :to="mobileNavFourthItem.to"
        class="mobile-nav-item"
        exact-active-class="active"
      >
        <component
          :is="mobileNavFourthItem.icon"
          :size="22"
          weight="regular"
          class="nav-icon"
        />
        <span>{{ mobileNavFourthItem.label }}</span>
      </router-link>
      <button @click="openMobileMenu" class="mobile-nav-item" aria-label="Menu">
        <PhList :size="22" weight="regular" class="nav-icon" />
        <span>Menu</span>
      </button>
    </nav>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useStore } from "vuex";

import {
  PhBuildings,
  PhChartBar,
  PhUsersThree,
  PhCheckSquare,
  PhHouseLine,
  PhHandshake,
  PhCurrencyInr,
  PhTrendUp,
  PhGearSix,
  PhBell,
  PhBellSlash,
  PhList,
  PhCaretRight,
  PhCaretLeft,
  PhCaretDown,
  PhX,
  PhSun,
  PhMoon,
  PhSignOut,
  PhHardHat,
  PhReceipt,
  PhPlus,
  PhBank,
  PhScroll,
  PhStudent,
  PhBookOpen,
  PhGraduationCap,
  PhChartLineUp,
  PhMagnifyingGlass,
  PhTrash,
} from "@phosphor-icons/vue";
import Swal from "sweetalert2";

import GlobalSearchModal from "@/components/GlobalSearchModal.vue";
import QuickAddModal from "@/components/QuickAddModal.vue";
import apiClient from "@/api/client";
import { notificationApi } from "@/api/notification.api";
import {
  requestPushNotificationPermission,
  checkPushPermissionStatus,
} from "@/services/firebase";

const store = useStore();
const route = useRoute();
const router = useRouter();

// ── State ───────────────────────────────────────────────────────────────────
const sidebarCollapsed = computed(() => store.state.ui.sidebarCollapsed);

const globalSearchOpen = ref(false);
const quickAddOpen = ref(false);
const mobileMenuOpen = ref(false);
const userMenuOpen = ref(false);
const notificationsOpen = ref(false);
const isRequestingDeletion = ref(false);

// ── Workspace & Vertical Context ────────────────────────────────────────────
const isEducationWorkspace = computed(
  () => store.getters["organization/isEducationTenant"],
);

// ── User Information ────────────────────────────────────────────────────────
const userProfile = computed(() => store.state.auth.currentUser);
const deletionRequestPending = computed(
  () => userProfile.value?.accountDeletionRequest?.status === "pending",
);
const userName = computed(() => {
  if (userProfile.value?.name) return userProfile.value.name;
  if (userProfile.value?.firstName) {
    return `${userProfile.value.firstName} ${userProfile.value.lastName || ""}`.trim();
  }
  return "Mayank Rai";
});

const userEmail = computed(() => {
  return userProfile.value?.email || "admin@swarajyaconsultancy.com";
});

const userInitials = computed(() => {
  if (!userName.value) return "MR";
  return userName.value
    .split(" ")
    .map((n) => n[0])
    .slice(0, 2)
    .join("")
    .toUpperCase();
});

const userRoleName = computed(() => {
  const role = String(store.getters["auth/userRole"] || "").toLowerCase();
  if (role === "org_admin" || role === "organization_admin") return "ADMIN";
  if (role === "system_admin" || role === "super_admin") return "SUPER ADMIN";
  if (role === "branch_manager")
    return isEducationWorkspace.value ? "CAMPUS MANAGER" : "BRANCH MANAGER";
  if (role === "manager")
    return isEducationWorkspace.value ? "STAFF MANAGER" : "MANAGER";
  if (role === "agent") return isEducationWorkspace.value ? "STAFF" : "AGENT";
  if (role === "read_only") return "READ ONLY";
  const formatted = role ? role.replace(/_/g, " ").toUpperCase() : "ADMIN";
  return isEducationWorkspace.value
    ? formatted.replace(/AGENT/gi, "STAFF")
    : formatted;
});

// ── Page / Route ────────────────────────────────────────────────────────────
const activePageName = computed(() => {
  if (route.path === "/app/leads" || route.path.startsWith("/app/leads/")) {
    return isEducationWorkspace.value ? "Student Leads" : "Leads";
  }
  if (
    route.path === "/app/students" ||
    route.path.startsWith("/app/students/")
  ) {
    return "Students";
  }
  if (route.path === "/app/classes" || route.path.startsWith("/app/classes/")) {
    return isEducationWorkspace.value ? "Classes & Batches" : "Classes";
  }
  if (route.path === "/app/tasks" || route.path.startsWith("/app/tasks/")) {
    return isEducationWorkspace.value
      ? "Tasks & Counseling"
      : "Tasks & Follow-ups";
  }
  if (route.path === "/app/agents" || route.path.startsWith("/app/agents/")) {
    return "Channel Partners";
  }
  if (route.path === "/app/deals" || route.path.startsWith("/app/deals/")) {
    return "Deals";
  }
  if (
    route.path === "/app/properties" ||
    route.path.startsWith("/app/properties/")
  ) {
    return "Properties";
  }
  if (
    route.path === "/app/projects" ||
    route.path.startsWith("/app/projects/")
  ) {
    return "Projects";
  }
  if (
    route.path === "/app/builders" ||
    route.path.startsWith("/app/builders/")
  ) {
    return "Builders";
  }
  if (route.path === "/app/loans" || route.path.startsWith("/app/loans/")) {
    return "Loans";
  }
  if (
    route.path === "/app/agreements" ||
    route.path.startsWith("/app/agreements/")
  ) {
    return "Agreements";
  }
  if (
    route.path === "/app/commissions/receivables" ||
    route.path.startsWith("/app/commissions/receivables/")
  ) {
    return "Receivables";
  }
  if (
    route.path === "/app/commissions" ||
    route.path.startsWith("/app/commissions/")
  ) {
    return "Commissions";
  }
  if (route.path === "/app/reports" || route.path.startsWith("/app/reports/") || route.path === "/app/analytics") {
    return isEducationWorkspace.value ? "Admissions Analytics" : "Analytics & Reports Dashboard";
  }
  if (route.path === "/app/settings/users") {
    return isEducationWorkspace.value ? "Staff Directory" : "Team";
  }
  if (route.path === "/app/settings/roles") {
    return "Roles & Permissions";
  }
  if (route.path === "/app/settings/branches") {
    return isEducationWorkspace.value ? "Campuses & Centres" : "Branches";
  }
  if (route.path.startsWith("/app/settings")) {
    return isEducationWorkspace.value ? "Institute Settings" : "Settings";
  }
  const name = route.name;
  if (!name) return "Dashboard";
  return String(name)
    .replace(/([A-Z])/g, " $1")
    .trim();
});

const isActiveRoute = (item) => {
  const to = typeof item === "string" ? item : item?.to;
  if (!to) return false;
  if (
    item?.activeExcludes?.some(
      (excludedPath) =>
        route.path === excludedPath ||
        route.path.startsWith(`${excludedPath}/`),
    )
  ) {
    return false;
  }
  if (route.path === to) return true;
  if (!route.path.startsWith(`${to}/`)) return false;

  // If matched via prefix, make sure there is no other menu item that has a more specific (longer) match
  const hasMoreSpecificMatch = allNavItems.value?.some((otherItem) => {
    const otherTo = typeof otherItem === "string" ? otherItem : otherItem?.to;
    if (!otherTo || otherTo === to) return false;
    return (
      otherTo.length > to.length &&
      (route.path === otherTo || route.path.startsWith(`${otherTo}/`))
    );
  });

  return !hasMoreSpecificMatch;
};

// ── Theme & Sidebar ─────────────────────────────────────────────────────────
const isDarkMode = computed(() => store.state.ui.activeThemeMode === "dark");
const toggleTheme = () =>
  store.commit("ui/SET_THEME_MODE", isDarkMode.value ? "light" : "dark");
const toggleSidebar = () => store.commit("ui/TOGGLE_SIDEBAR");
const currentYear = computed(() => new Date().getFullYear());

// ── Navigation Menu Data ───────────────────────────────────────────────────
const realEstateMenuGroups = [
  {
    title: "Analytics & Dashboard",
    items: [
      { name: "Executive Dashboard", to: "/app/dashboard", icon: PhChartBar },
      {
        name: "Analytics & Reports",
        to: "/app/reports",
        icon: PhChartLineUp,
        permission: "reports:read",
        featureFlag: "reportsModule",
        module: "reports",
      },
    ],
  },
  {
    title: "Sales",
    items: [
      {
        name: "Leads",
        to: "/app/leads",
        icon: PhUsersThree,
        permission: "leads:read",
        module: "leads",
      },
      {
        name: "Tasks & Follow-ups",
        to: "/app/tasks",
        icon: PhCheckSquare,
        permission: "tasks:read",
        module: "tasks",
      },
      {
        name: "Channel Partners",
        to: "/app/agents",
        icon: PhHandshake,
        permission: "agents:read",
        module: "agents",
      },
    ],
  },
  {
    title: "Portfolio",
    items: [
      {
        name: "Properties",
        to: "/app/properties",
        icon: PhHouseLine,
        permission: "properties:read",
        module: "properties",
      },
      {
        name: "Projects",
        to: "/app/projects",
        icon: PhBuildings,
        permission: "projects:read",
        module: "projects",
      },
      {
        name: "Builders",
        to: "/app/builders",
        icon: PhHardHat,
        permission: "projects:read",
        module: "projects",
      },
    ],
  },
  {
    title: "Business",
    items: [
      {
        name: "Deals",
        to: "/app/deals",
        icon: PhHandshake,
        permission: "deals:read",
        module: "deals",
      },
      {
        name: "Loans",
        to: "/app/loans",
        icon: PhBank,
        permission: "loans:read",
        module: "loans",
      },
      {
        name: "Agreements",
        to: "/app/agreements",
        icon: PhScroll,
        permission: "agreements:read",
        module: "agreements",
      },
    ],
  },
  {
    title: "Financials",
    items: [
      {
        name: "Commissions",
        to: "/app/commissions",
        icon: PhCurrencyInr,
        permission: "commissions:read",
        featureFlag: "commissionModule",
        module: "commissions",
        activeExcludes: ["/app/commissions/receivables"],
      },
      {
        name: "Receivables",
        to: "/app/commissions/receivables",
        icon: PhReceipt,
        permission: "commissions:read",
        featureFlag: "commissionModule",
        module: "commissions",
      },
    ],
  },
  {
    title: "Admin",
    items: [
      {
        name: "Settings",
        to: "/app/settings",
        icon: PhGearSix,
        permission: "settings:read",
        module: "settings",
      },
    ],
  },
];

const educationMenuGroups = [
  {
    title: "Analytics & Dashboard",
    items: [
      { name: "Executive Dashboard", to: "/app/dashboard", icon: PhChartBar },
      {
        name: "Admissions Analytics",
        to: "/app/reports",
        icon: PhChartLineUp,
        permission: "reports:read",
        module: "reports",
      },
    ],
  },
  {
    title: "Admissions",
    items: [
      {
        name: "Student Leads",
        to: "/app/leads",
        icon: PhUsersThree,
        permission: "leads:read",
        module: "leads",
      },
      {
        name: "Students",
        to: "/app/students",
        icon: PhStudent,
        permission: "leads:read",
        module: "students",
      },
    ],
  },
  {
    title: "Admin",
    items: [
      {
        name: "Settings",
        to: "/app/settings",
        icon: PhGearSix,
        permission: "settings:read",
        module: "settings",
      },
    ],
  },
];

const menuGroups = computed(() =>
  isEducationWorkspace.value ? educationMenuGroups : realEstateMenuGroups,
);

const allNavItems = computed(() => {
  const items = [];
  const groups = menuGroups.value || [];
  for (const group of groups) {
    if (group?.items) {
      items.push(...group.items);
    }
  }
  return items;
});

const isOrgAdmin = computed(() => {
  const role = String(store.getters["auth/userRole"] || "").toLowerCase();
  return [
    "super_admin",
    "system_admin",
    "org_admin",
    "organization_admin",
  ].includes(role);
});

const canAccessTasks = computed(() => {
  if (isEducationWorkspace.value) return false;
  const isEnabled = store.getters["organization/isFeatureEnabled"]("tasks");
  const hasPerm =
    isOrgAdmin.value ||
    store.getters["permissions/hasCapability"]("tasks:read") ||
    store.getters["permissions/hasCapability"]("tasks.read") ||
    store.getters["permissions/hasCapability"]("tasks.view");
  return Boolean(isEnabled && hasPerm);
});

const mobileNavFourthItem = computed(() => {
  if (isEducationWorkspace.value) {
    return {
      to: "/app/students",
      label: "Students",
      icon: PhGraduationCap,
    };
  }
  if (canAccessTasks.value) {
    return {
      to: "/app/tasks",
      label: "Tasks",
      icon: PhCheckSquare,
    };
  }
  return {
    to: "/app/properties",
    label: "Inventory",
    icon: PhHouseLine,
  };
});

const filteredMenuGroups = computed(() => {
  return menuGroups.value
    .map((group) => ({
      ...group,
      items: group.items.filter((item) => {
        // 1. Settings & Admin modules restricted to org_admin
        if (
          (item.to === "/app/settings" ||
            item.to.startsWith("/app/settings")) &&
          !isOrgAdmin.value
        ) {
          return false;
        }

        // 2. Explicit access check for Tasks & Follow-ups
        if (item.to === "/app/tasks" || item.module === "tasks") {
          if (!canAccessTasks.value) {
            return false;
          }
        }

        // 3. General module/feature flag checks
        if (
          item.module &&
          !store.getters["organization/isFeatureEnabled"](item.module)
        ) {
          return false;
        }

        if (
          item.featureFlag &&
          !store.getters["organization/isFeatureEnabled"](item.featureFlag)
        ) {
          return false;
        }

        // 4. Granular permission check
        if (
          item.permission &&
          !isOrgAdmin.value &&
          !store.getters["permissions/hasCapability"](item.permission)
        ) {
          return false;
        }

        return true;
      }),
    }))
    .filter((g) => g.items.length > 0);
});

// ── Notifications ────────────────────────────────────────────────────────────
const notificationsList = ref([]);
const unreadCount = ref(0);
const pushPermission = ref('default');
const isEnablingPush = ref(false);
const isSendingTest = ref(false);

const loadNotifications = async () => {
  try {
    const res = await notificationApi.getNotifications({ limit: 50 });
    const items = res?.data?.data || res?.data || (Array.isArray(res) ? res : []);
    notificationsList.value = items.map((item) => ({
      id: item._id || item.id,
      title: item.title,
      message: item.message,
      time: item.createdAt ? new Date(item.createdAt).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) : '',
      read: item.isRead || item.read || false,
      actionUrl: item.actionUrl,
    }));
    unreadCount.value = notificationsList.value.filter((n) => !n.read).length;
  } catch (err) {}
};

const refreshUnreadCount = async () => {
  try {
    const res = await notificationApi.getUnreadCount();
    if (res?.data?.count !== undefined) {
      unreadCount.value = res.data.count;
    } else if (res?.count !== undefined) {
      unreadCount.value = res.count;
    }
  } catch (err) {}
};

const toggleNotifications = () => {
  notificationsOpen.value = !notificationsOpen.value;
  if (notificationsOpen.value) {
    loadNotifications();
    checkPushPermissionStatus().then((st) => {
      pushPermission.value = st;
    }).catch(() => {});
  }
};

const handleEnablePush = async () => {
  isEnablingPush.value = true;
  try {
    const token = await requestPushNotificationPermission();
    pushPermission.value = await checkPushPermissionStatus();
    if (pushPermission.value === 'granted' || token) {
      store.dispatch('notifications/triggerToast', {
        message: 'Push notifications enabled successfully.',
        type: 'success',
      });
    }
  } catch (err) {
    console.warn('Push enable error:', err);
  } finally {
    isEnablingPush.value = false;
  }
};

const handleSendTestPush = async () => {
  isSendingTest.value = true;
  try {
    await notificationApi.sendTestNotification();
    store.dispatch('notifications/triggerToast', {
      message: 'Test notification dispatched to your device.',
      type: 'info',
    });
    setTimeout(() => {
      loadNotifications();
    }, 1200);
  } catch (err) {
    store.dispatch('notifications/triggerToast', {
      message: err.response?.data?.message || 'Could not send test push.',
      type: 'error',
    });
  } finally {
    isSendingTest.value = false;
  }
};

const markNotificationRead = async (id) => {
  const n = notificationsList.value.find((item) => item.id === id);
  if (n) n.read = true;
  unreadCount.value = notificationsList.value.filter((item) => !item.read).length;
  try {
    await notificationApi.markRead(id);
  } catch (err) {}
};

const markAllNotificationsRead = async () => {
  notificationsList.value.forEach((n) => (n.read = true));
  unreadCount.value = 0;
  try {
    await notificationApi.markAllRead();
  } catch (err) {}
};

const handleNotificationClick = (item) => {
  markNotificationRead(item.id);
  if (item.actionUrl) {
    notificationsOpen.value = false;
    router.push(item.actionUrl).catch(() => {});
  }
};

// ── Keyboard Shortcuts ───────────────────────────────────────────────────────
const handleKeyDown = (e) => {
  if ((e.ctrlKey || e.metaKey) && e.key === "k") {
    e.preventDefault();
    globalSearchOpen.value = !globalSearchOpen.value;
  }
  if (e.key === "Escape") {
    globalSearchOpen.value = false;
    mobileMenuOpen.value = false;
    userMenuOpen.value = false;
    notificationsOpen.value = false;
  }
};

// ── Lifecycle ────────────────────────────────────────────────────────────────
onMounted(() => {
  window.addEventListener("keydown", handleKeyDown);
  store.dispatch("ui/initializeTheme");
  refreshUnreadCount();
});
onUnmounted(() => {
  window.removeEventListener("keydown", handleKeyDown);
});

// ── Logout ───────────────────────────────────────────────────────────────────
const handleLogout = async () => {
  userMenuOpen.value = false;
  await store.dispatch("auth/logoutSession");
  router.push("/login");
};

const refreshDeletionRequestStatus = async () => {
  try {
    const response = await apiClient.get("/users/me", { silent: true });
    const freshProfile = response.data?.data || response.data;
    if (freshProfile) {
      store.commit("auth/SET_USER_PROFILE", {
        ...userProfile.value,
        ...freshProfile,
      });
    }
  } catch (_) {
    // Keep the cached profile when a background refresh is unavailable.
  }
};

const toggleUserMenu = async () => {
  const opening = !userMenuOpen.value;
  userMenuOpen.value = opening;
  if (opening) await refreshDeletionRequestStatus();
};

const openMobileMenu = async () => {
  mobileMenuOpen.value = true;
  await refreshDeletionRequestStatus();
};

const handleAccountDeletionRequest = async () => {
  userMenuOpen.value = false;
  mobileMenuOpen.value = false;
  if (deletionRequestPending.value || isRequestingDeletion.value) return;

  const result = await Swal.fire({
    title: "Request account deletion?",
    text: "Your organization administrator will receive this request. Your account and data will not be deleted until an administrator reviews it.",
    icon: "warning",
    input: "textarea",
    inputLabel: "Reason (optional)",
    inputPlaceholder: "Tell your administrator why you want to delete your account",
    inputAttributes: { maxlength: "500" },
    showCancelButton: true,
    confirmButtonColor: "#dc2626",
    confirmButtonText: "Send deletion request",
    cancelButtonText: "Cancel",
  });
  if (!result.isConfirmed) return;

  isRequestingDeletion.value = true;
  try {
    const response = await apiClient.post("/users/me/account-deletion-request", {
      reason: String(result.value || "").trim(),
    });
    const requestData = response.data?.data || {};
    store.commit("auth/SET_USER_PROFILE", {
      ...userProfile.value,
      accountDeletionRequest: {
        status: "pending",
        requestedAt: requestData.requestedAt,
      },
    });
    store.dispatch("notifications/triggerToast", {
      message: response.data?.message || "Account deletion request sent to your organization administrator.",
      type: "success",
    });
  } catch (error) {
    store.dispatch("notifications/triggerToast", {
      message: error.response?.data?.error?.message || error.response?.data?.message || "Could not send your account deletion request.",
      type: "error",
    });
  } finally {
    isRequestingDeletion.value = false;
  }
};

// ── Click outside directive ──────────────────────────────────────────────────
const vClickOutside = {
  mounted(el, binding) {
    el._clickOutside = (e) => {
      if (!el.contains(e.target)) binding.value(e);
    };
    document.addEventListener("click", el._clickOutside, true);
  },
  unmounted(el) {
    document.removeEventListener("click", el._clickOutside, true);
  },
};
</script>

<style scoped>
/* ==========================================================================
   Corevian-grade Shell & Atmosphere
   ========================================================================== */
.app-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  height: 100dvh;
  width: 100%;
  max-width: 100%;
  background: #f8fafc;
  position: relative;
  overflow: hidden;
}

.dark .app-container {
  background: #090e17;
}

/* ==========================================================================
   Full Width Top Navbar (Corevian Navbar Standards)
   ========================================================================== */
.app-navbar {
  height: 70px;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  position: sticky;
  top: 0;
  z-index: 30;
  background: rgba(232, 243, 252, 0.78);
  backdrop-filter: blur(16px) saturate(1.2);
  -webkit-backdrop-filter: blur(16px) saturate(1.2);
  border-bottom: 1px solid rgba(0, 78, 146, 0.08);
  flex-shrink: 0;
}

.dark .app-navbar {
  background: rgba(13, 21, 35, 0.82);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.navbar-left {
  display: flex;
  align-items: center;
  gap: 12px;
  min-width: 220px;
}

.navbar-left .app-navbar-brand-link {
  display: flex;
}

.logo-container {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
}

.brand-logo-img {
  display: block;
  object-fit: contain;
  transition: all 0.2s ease;
}

.trackdeal-nav-logo {
  height: 56px;
  width: auto;
  max-width: 190px;
}

.real-estate-logo {
  height: 34px;
  width: auto;
  max-width: 175px;
}

.dark .real-estate-logo {
  filter: brightness(0) invert(1);
}

.education-logo {
  height: 38px;
  width: auto;
  max-width: 185px;
}

.dark .education-logo {
  filter: brightness(0) invert(1);
}

.brand-mark-box {
  width: 38px;
  height: 38px;
  border-radius: 11px;
  background: linear-gradient(135deg, #0085ff, #004e92);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(0, 78, 146, 0.22);
}

.brand-name {
  font-size: 1.125rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  color: #0f172a;
  line-height: 1.15;
}

.dark .brand-name {
  color: #f8fafc;
}

.brand-highlight {
  color: #0085ff;
}

.brand-subline {
  font-size: 0.5625rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  color: #64748b;
  text-transform: uppercase;
}

.dark .brand-subline {
  color: #94a3b8;
}

/* Centered Search Box */
.navbar-center {
  flex: 1;
  display: flex;
  justify-content: center;
}

.search-box {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
  max-width: 480px;
  cursor: pointer;
}

.search-box input {
  width: 100%;
  padding: 10px 76px 10px 16px;
  background: #f8fafc;
  border: 1px solid rgba(0, 78, 146, 0.1);
  border-radius: 12px;
  font-size: 0.875rem;
  color: #0f172a;
  transition: all 0.2s ease;
  cursor: pointer;
}

.dark .search-box input {
  background: #0f172a;
  border-color: rgba(255, 255, 255, 0.1);
  color: #f1f5f9;
}

.search-box:hover input {
  background: #ffffff;
  border-color: #0085ff;
  box-shadow: 0 0 0 3px rgba(0, 133, 255, 0.12);
}

.dark .search-box:hover input {
  background: #141f36;
  border-color: #38bdf8;
}

.search-command-pill {
  position: absolute;
  right: 12px;
  padding: 2px 8px;
  background: #f1f5f9;
  border: 1px solid rgba(0, 78, 146, 0.1);
  border-radius: 6px;
  color: #64748b;
  font-size: 0.6875rem;
  font-weight: 700;
  pointer-events: none;
  font-family: monospace;
}

.dark .search-command-pill {
  background: #1e293b;
  border-color: rgba(255, 255, 255, 0.1);
  color: #94a3b8;
}

/* Navbar Right Actions */
.navbar-right {
  display: flex;
  align-items: center;
  gap: 10px;
  padding-left: 16px;
}

.quick-add-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  height: 38px;
  min-height: 38px;
  padding: 0 14px;
  border-radius: 9px;
  background: hsl(var(--primary, var(--accent-600, 142 71% 29%)));
  color: white;
  font-size: 0.8125rem;
  font-weight: 600;
  transition: all 0.15s ease;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 1px solid transparent;
  cursor: pointer;
}

.quick-add-btn:hover {
  filter: brightness(0.92);
  transform: translateY(-1px);
}

.action-btn {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
  color: #64748b;
  background: transparent;
  transition: all 0.15s ease;
  position: relative;
}

.action-btn:hover,
.action-btn.action-btn-active {
  background: rgba(0, 78, 146, 0.08);
  color: #004e92;
}

.dark .action-btn:hover,
.dark .action-btn.action-btn-active {
  background: rgba(255, 255, 255, 0.08);
  color: #38bdf8;
}

.badge {
  position: absolute;
  top: 3px;
  right: 3px;
  min-width: 16px;
  height: 16px;
  padding: 0 4px;
  background: #ef4444;
  border-radius: 999px;
  border: 2px solid white;
  font-size: 0.5625rem;
  font-weight: 800;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
}

.dark .badge {
  border-color: #0d1523;
}

/* User Profile Pill */
.user-profile {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  padding: 4px 10px 4px 5px;
  border-radius: 12px;
  transition: all 0.15s ease;
  position: relative;
  user-select: none;
  border: 1px solid transparent;
}

.user-profile:hover {
  background: rgba(0, 78, 146, 0.06);
  border-color: rgba(0, 78, 146, 0.1);
}

.dark .user-profile:hover {
  background: rgba(255, 255, 255, 0.06);
  border-color: rgba(255, 255, 255, 0.1);
}

.user-avatar {
  width: 36px;
  height: 36px;
  background: hsl(var(--primary, 142 71% 29%));
  color: white;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 0.8125rem;
  box-shadow: 0 2px 6px hsla(var(--primary, 142 71% 29%), 0.25);
  flex-shrink: 0;
  transition: background 0.2s ease, box-shadow 0.2s ease;
}

.user-info-brief {
  display: none;
  flex-direction: column;
}

@media (min-width: 640px) {
  .user-info-brief {
    display: flex;
  }
}

.user-name {
  font-size: 0.8125rem;
  font-weight: 600;
  color: #0f172a;
  line-height: 1.2;
}

.dark .user-name {
  color: #f8fafc;
}

.user-role {
  font-size: 0.625rem;
  font-weight: 700;
  color: #64748b;
  line-height: 1.3;
  letter-spacing: 0.04em;
  margin-top: 1px;
}

.dark .user-role {
  color: #94a3b8;
}

.dropdown-arrow {
  display: none;
  color: #94a3b8;
  transition: transform 0.2s ease;
  flex-shrink: 0;
}

@media (min-width: 640px) {
  .dropdown-arrow {
    display: block;
  }
}

.dropdown-arrow.arrow-open {
  transform: rotate(180deg);
}

/* User Profile Dropdown Menu */
.dropdown-menu {
  position: absolute;
  top: calc(100% + 8px);
  right: 0;
  width: 240px;
  padding: 6px;
  z-index: 40;
  background: white;
  border: 1px solid rgba(0, 78, 146, 0.1);
  border-radius: 14px;
  box-shadow: 0 10px 25px -5px rgba(0, 78, 146, 0.15);
  transform-origin: top right;
}

.dark .dropdown-menu {
  background: #0f172a;
  border-color: rgba(255, 255, 255, 0.1);
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5);
}

.dropdown-header {
  padding: 10px 12px;
}

.user-name-full {
  font-size: 0.875rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 2px;
}

.dark .user-name-full {
  color: #f8fafc;
}

.email-display {
  font-size: 0.75rem;
  color: #64748b;
  word-break: break-all;
  margin: 0;
}

.dropdown-divider {
  height: 1px;
  background: #f1f5f9;
  margin: 6px 0;
}

.dark .dropdown-divider {
  background: #1e293b;
}

.dropdown-item {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  font-size: 0.8125rem;
  font-weight: 500;
  color: #334155;
  background: transparent;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.15s ease;
  text-decoration: none;
}

.dark .dropdown-item {
  color: #cbd5e1;
}

.dropdown-item:hover {
  background: #f8fafc;
  color: #004e92;
}

.dark .dropdown-item:hover {
  background: #1e293b;
  color: #38bdf8;
}

.dropdown-item.logout-btn:hover {
  background: #fef2f2;
  color: #ef4444;
}

.dropdown-item.deletion-request-btn {
  color: #dc2626;
}

.dropdown-item.deletion-request-btn:hover:not(:disabled) {
  background: #fef2f2;
  color: #b91c1c;
}

.dropdown-item:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.dark .dropdown-item.logout-btn:hover {
  background: rgba(239, 68, 68, 0.15);
  color: #f87171;
}

/* ==========================================================================
   Layout Body (Padded Canvas for Sidebar & Content)
   ========================================================================== */
.layout-body {
  flex: 1;
  display: flex;
  overflow: hidden;
  padding: 16px;
  gap: 16px;
  background: transparent;
  position: relative;
  min-height: 0;
}

@media (max-width: 640px) {
  .layout-body {
    padding: 8px;
    gap: 8px;
  }
}

/* ==========================================================================
   Floating Sidebar (Corevian Sidebar Standards)
   ========================================================================== */
.floating-sidebar {
  height: 100%;
  background: rgba(255, 255, 255, 0.88);
  backdrop-filter: blur(18px) saturate(1.15);
  -webkit-backdrop-filter: blur(18px) saturate(1.15);
  border: 1px solid rgba(0, 78, 146, 0.08);
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.03);
  transition: width 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  overflow: hidden;
  z-index: 20;
}

.dark .floating-sidebar {
  background: rgba(15, 23, 42, 0.85);
  border-color: rgba(255, 255, 255, 0.08);
}

.sidebar-nav::-webkit-scrollbar {
  display: none;
}

.nav-link {
  height: 40px;
  text-decoration: none;
  margin-bottom: 3px;
  border: 1px solid transparent;
}

.nav-link.inactive {
  color: #64748b;
}

.dark .nav-link.inactive {
  color: #94a3b8;
}

.nav-link.inactive:hover {
  background: rgba(0, 78, 146, 0.04);
  color: #0f172a;
}

.dark .nav-link.inactive:hover {
  background: rgba(255, 255, 255, 0.05);
  color: #f8fafc;
}

.nav-link.active {
  background: #e0f2fe;
  color: #0284c7;
  font-weight: 600;
  border-color: rgba(2, 132, 199, 0.15);
}

.dark .nav-link.active {
  background: rgba(2, 132, 199, 0.18);
  color: #38bdf8;
  border-color: rgba(56, 189, 248, 0.2);
}

.nav-link.active::before {
  content: "";
  position: absolute;
  left: 4px;
  top: 25%;
  width: 3px;
  height: 50%;
  background: #0284c7;
  border-radius: 99px;
}

.dark .nav-link.active::before {
  background: #38bdf8;
}

/* Collapsed Sidebar Adjustments */
.sidebar-collapsed .nav-link {
  width: 40px;
  height: 40px;
  padding: 0 !important;
  margin: 2px auto !important;
  justify-content: center;
}

.sidebar-collapsed .nav-link.active::before {
  display: none !important;
}

.sidebar-collapsed .nav-icon {
  margin: 0 !important;
}

.sidebar-collapsed .sidebar-footer {
  flex-direction: column !important;
  padding: 12px 8px !important;
  gap: 8px !important;
  align-items: center !important;
  justify-content: center !important;
}

.sidebar-collapsed .logout-action-btn {
  width: 40px !important;
  height: 40px !important;
  padding: 0 !important;
  border-radius: 12px !important;
  flex: none !important;
}

.sidebar-collapsed .toggle-btn {
  width: 32px !important;
  height: 32px !important;
  border-radius: 9999px !important;
  flex: none !important;
}

.nav-link.active .nav-icon {
  color: #0284c7;
}

.dark .nav-link.active .nav-icon {
  color: #38bdf8;
}

/* Sidebar Footer */
.logout-action-btn {
  background: #fef2f2;
  border: 1px solid rgba(239, 68, 68, 0.12);
  color: #ef4444;
  cursor: pointer;
  transition: all 0.15s ease;
}

.dark .logout-action-btn {
  background: rgba(239, 68, 68, 0.12);
  border-color: rgba(239, 68, 68, 0.25);
  color: #f87171;
}

.logout-action-btn:hover {
  background: #ef4444;
  color: white;
  border-color: #ef4444;
}

.toggle-btn {
  background: #f1f5f9;
  border: 1px solid #e2e8f0;
  color: #64748b;
  cursor: pointer;
}

.dark .toggle-btn {
  background: #1e293b;
  border-color: #334155;
  color: #94a3b8;
}

.toggle-btn:hover {
  background: #e2e8f0;
  color: #0284c7;
}

.dark .toggle-btn:hover {
  background: #334155;
  color: #38bdf8;
}

/* ==========================================================================
   Main Content Container & Pinned Enterprise Footer
   ========================================================================== */
.main-layout-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  gap: 0;
  min-width: 0;
  min-height: 0;
}

.content {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
  overflow-x: hidden;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
  overscroll-behavior-y: contain;
  background-color: #ffffff;
  background-image:
    linear-gradient(135deg, rgba(0, 133, 255, 0.02) 0%, transparent 45%),
    linear-gradient(200deg, transparent 45%, rgba(0, 78, 146, 0.02) 100%);
  background-attachment: local;
  border-radius: 16px 16px 0 0;
  border: 1px solid rgba(0, 78, 146, 0.08);
  border-bottom: none;
  box-shadow: 0 4px 24px rgba(0, 78, 146, 0.04);
  position: relative;
  min-height: 0;
}

.content > * {
  position: relative;
  z-index: 1;
}

.dark .content {
  background-color: #0f172a;
  background-image: none;
  border-color: rgba(255, 255, 255, 0.08);
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.3);
}

.app-footer {
  display: none !important;
}

@media (min-width: 1024px) {
  .navbar-left .app-navbar-brand-link {
    margin-left: 22px;
  }

  .app-footer {
    width: 100%;
    background: rgba(255, 255, 255, 0.94);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(0, 78, 146, 0.08);
    border-top: 1px solid rgba(0, 78, 146, 0.06);
    height: 38px;
    display: flex !important;
    align-items: center;
    z-index: 10;
    border-radius: 0 0 16px 16px;
  }
}

.dark .app-footer {
  background: rgba(15, 23, 42, 0.94);
  border-color: rgba(255, 255, 255, 0.08);
  border-top-color: rgba(255, 255, 255, 0.05);
}

/* Page Fade Transitions */
.page-fade-enter-active,
.page-fade-leave-active {
  transition: opacity 0.18s ease;
}

.page-fade-enter-from,
.page-fade-leave-to {
  opacity: 0;
}

/* Dropdown & Drawers */
.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.18s cubic-bezier(0.16, 1, 0.3, 1);
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-8px) scale(0.97);
}

.backdrop-enter-active,
.backdrop-leave-active {
  transition: opacity 0.2s ease;
}

.backdrop-enter-from,
.backdrop-leave-to {
  opacity: 0;
}

.bottom-sheet-enter-active,
.bottom-sheet-leave-active {
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}

.bottom-sheet-enter-from,
.bottom-sheet-leave-to {
  transform: translateY(100%);
}

.slide-right-enter-active,
.slide-right-leave-active {
  transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.slide-right-enter-from,
.slide-right-leave-to {
  transform: translateX(100%);
}

/* ==========================================================================
   Mobile Bottom Navigation (Modern App-Style Fixed Tab Bar)
   ========================================================================== */
.mobile-bottom-nav {
  display: none !important;
}

@media (max-width: 1023px) {
  .mobile-bottom-nav {
    display: flex !important;
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    height: 68px;
    background: rgba(255, 255, 255, 0.92);
    backdrop-filter: blur(20px) saturate(1.6);
    -webkit-backdrop-filter: blur(20px) saturate(1.6);
    border-top: 1px solid rgba(0, 0, 0, 0.06);
    align-items: center;
    justify-content: space-around;
    padding: 0 4px;
    z-index: 999;
    padding-bottom: env(safe-area-inset-bottom);
    box-shadow: 0 -2px 12px rgba(0, 0, 0, 0.04);
  }
}

.dark .mobile-bottom-nav {
  background: rgba(10, 15, 26, 0.92);
  border-top-color: rgba(255, 255, 255, 0.06);
}

.mobile-nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 3px;
  color: #94a3b8;
  font-size: 10px;
  font-weight: 600;
  flex: 1;
  text-decoration: none;
  background: transparent;
  border: none;
  padding: 6px 0;
  transition: color 150ms ease;
  cursor: pointer;
  position: relative;
}
.mobile-nav-item:hover,
.mobile-nav-item:active {
  color: #475569;
}
.dark .mobile-nav-item:hover,
.dark .mobile-nav-item:active {
  color: #cbd5e1;
}

.mobile-nav-item.active {
  color: hsl(var(--primary, 220 85% 45%));
}
.mobile-nav-item.active .nav-icon {
  color: hsl(var(--primary, 220 85% 45%));
}
/* Active pill indicator dot */
.mobile-nav-item.active::after {
  content: "";
  position: absolute;
  bottom: 2px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: 4px;
  border-radius: 9999px;
  background: hsl(var(--primary, 220 85% 45%));
}

.mobile-nav-fab {
  width: 52px;
  height: 52px;
  border-radius: 16px;
  background: hsl(var(--primary, 220 85% 45%));
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  margin-top: -28px;
  box-shadow:
    0 4px 16px rgba(37, 99, 235, 0.28),
    0 0 0 4px rgba(255, 255, 255, 0.9);
  flex-shrink: 0;
  cursor: pointer;
  transition: transform 150ms ease, box-shadow 150ms ease;
}
.dark .mobile-nav-fab {
  box-shadow:
    0 4px 16px rgba(37, 99, 235, 0.4),
    0 0 0 4px rgba(10, 15, 26, 0.9);
}
.mobile-nav-fab:active {
  transform: scale(0.92);
}

@media (max-width: 1023px) {
  .layout-body {
    padding: 0 !important;
    gap: 0 !important;
    padding-bottom: 0 !important;
    width: 100% !important;
    max-width: 100% !important;
    min-width: 0 !important;
    overflow-x: hidden !important;
    box-sizing: border-box !important;
  }
  .main-layout-container {
    width: 100% !important;
    max-width: 100% !important;
    min-width: 0 !important;
    border-radius: 0 !important;
    overflow-x: hidden !important;
    box-sizing: border-box !important;
  }
  .content {
    border-radius: 0 !important;
    border: none !important;
    box-shadow: none !important;
    background-image: none !important;
    background-color: #ffffff !important;
    padding: 16px 12px calc(80px + env(safe-area-inset-bottom)) 12px !important;
    overflow-x: hidden !important;
    width: 100% !important;
    max-width: 100% !important;
    min-width: 0 !important;
    box-sizing: border-box !important;
  }
  .navbar-left {
    min-width: auto;
  }
}

@media (max-width: 640px) {
  .navbar-center {
    display: none !important;
  }
  .app-navbar {
    padding-left: 16px !important;
    padding-right: 16px !important;
    height: 68px !important;
    min-height: 68px !important;
    width: 100% !important;
    max-width: 100vw !important;
    box-sizing: border-box !important;
    background: rgba(255, 255, 255, 0.96) !important;
    backdrop-filter: blur(20px) saturate(1.4) !important;
    -webkit-backdrop-filter: blur(20px) saturate(1.4) !important;
    border-bottom: 1px solid rgba(226, 232, 240, 0.8) !important;
    box-shadow: 0 1px 4px 0 rgba(15, 23, 42, 0.05), 0 1px 2px -1px rgba(15, 23, 42, 0.03) !important;
  }
  .dark .app-navbar {
    background: rgba(13, 21, 35, 0.96) !important;
    border-bottom-color: rgba(255, 255, 255, 0.08) !important;
    box-shadow: 0 1px 4px 0 rgba(0, 0, 0, 0.35) !important;
  }
  .navbar-left {
    gap: 10px;
    min-width: auto !important;
    flex-shrink: 1;
    display: flex;
    align-items: center;
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    width: max-content;
  }
  .navbar-left .app-navbar-brand-link {
    margin-left: 0;
  }
  .navbar-right {
    gap: 8px;
    padding-left: 0 !important;
    flex-shrink: 0;
    display: flex;
    align-items: center;
  }
  .action-btn.hidden {
    display: none !important;
  }
  .quick-add-btn {
    display: none !important;
  }
  .logo-container {
    gap: 10px;
    display: flex;
    align-items: center;
  }
  .trackdeal-nav-logo {
    height: 48px !important;
    max-width: 165px !important;
    object-fit: contain;
  }
  .real-estate-logo {
    height: 36px !important;
    max-width: 165px !important;
    object-fit: contain;
  }
  .education-logo {
    height: 36px !important;
    max-width: 165px !important;
    object-fit: contain;
  }
  .brand-mark-box {
    width: 36px;
    height: 36px;
    border-radius: 10px;
  }
  .brand-name {
    font-size: 1.05rem;
  }
  .user-profile {
    padding: 0;
    gap: 0;
    display: flex;
    align-items: center;
  }
  .user-avatar {
    width: 40px;
    height: 40px;
    border-radius: 12px;
    font-size: 0.75rem;
    font-weight: 700;
    box-shadow: 0 2px 8px hsla(var(--primary, 142 71% 29%), 0.25);
  }
  .action-btn {
    width: 40px;
    height: 40px;
    border-radius: 10px;
    background: rgba(241, 245, 249, 0.75);
    color: #475569;
  }
  .dark .action-btn {
    background: rgba(30, 41, 59, 0.75);
    color: #cbd5e1;
  }
  .action-btn:active {
    background: rgba(226, 232, 240, 0.95);
    transform: scale(0.96);
  }
  .dark .action-btn:active {
    background: rgba(51, 65, 85, 0.95);
  }
  /* Hide breadcrumbs on mobile for cleaner look */
  .breadcrumb-bar {
    display: none !important;
  }
  .content {
    padding: 16px 16px calc(80px + env(safe-area-inset-bottom)) 16px !important;
    background-image: none !important;
    background-color: #f8fafc !important;
    overflow-x: hidden !important;
    width: 100% !important;
    max-width: 100% !important;
    min-width: 0 !important;
    box-sizing: border-box !important;
  }
  .dark .content {
    background-color: #0a0f1a !important;
  }
}

/* Mobile Bottom Sheet Menu Items & Icons High Contrast */
.mobile-menu-drawer .mobile-nav-icon-box {
  background-color: #f1f5f9;
  color: #334155 !important;
}
.mobile-menu-drawer .mobile-nav-icon-box svg {
  color: #334155 !important;
  fill: currentColor !important;
  opacity: 1 !important;
}
.dark .mobile-menu-drawer .mobile-nav-icon-box {
  background-color: #1e293b;
  color: #cbd5e1 !important;
}
.dark .mobile-menu-drawer .mobile-nav-icon-box svg {
  color: #cbd5e1 !important;
  fill: currentColor !important;
  opacity: 1 !important;
}

.mobile-menu-drawer .mobile-nav-icon-box.active {
  background-color: #dbeafe !important;
  color: #2563eb !important;
}
.mobile-menu-drawer .mobile-nav-icon-box.active svg {
  color: #2563eb !important;
  fill: currentColor !important;
  opacity: 1 !important;
}
.dark .mobile-menu-drawer .mobile-nav-icon-box.active {
  background-color: rgba(30, 58, 138, 0.45) !important;
  color: #60a5fa !important;
}
.dark .mobile-menu-drawer .mobile-nav-icon-box.active svg {
  color: #60a5fa !important;
  fill: currentColor !important;
  opacity: 1 !important;
}
</style>
