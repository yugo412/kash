<script setup>
import { Head, Link } from "@inertiajs/vue3";
</script>

<template>
    <Head title="Kash" />

    <div class="min-h-screen flex flex-col bg-base-200">
        <!-- Navbar -->
        <div class="navbar bg-base-100 shadow-sm">
            <div class="flex-1 px-4 text-lg font-bold">Kash</div>

            <div class="flex-none">
                <Link href="/dashboard" class="btn btn-primary btn-sm">
                    Open App
                </Link>
            </div>
        </div>

        <!-- Main Content -->
        <main class="flex-1">
            <!-- Hero -->
            <section class="py-20 px-6 text-center max-w-xl mx-auto">
                <h1 class="text-4xl font-bold leading-tight">
                    Simple Money Manager
                </h1>

                <p class="py-6 text-base-content/70">
                    Track your income and expenses with a clean,
                    distraction-free interface. Built for speed so you can log
                    transactions in seconds.
                </p>

                <Link href="/dashboard" class="btn btn-primary btn-wide">
                    Start Managing
                </Link>
            </section>

            <!-- Features -->
            <section class="max-w-4xl mx-auto px-6 pb-20">
                <div class="grid gap-6 md:grid-cols-3">
                    <div class="card bg-base-100 shadow-sm">
                        <div class="card-body">
                            <h2 class="card-title text-base">
                                Quick Transactions
                            </h2>

                            <p class="text-sm opacity-70">
                                Add expenses and income in seconds with a
                                minimal input flow.
                            </p>
                        </div>
                    </div>

                    <div class="card bg-base-100 shadow-sm">
                        <div class="card-body">
                            <h2 class="card-title text-base">
                                Multiple Accounts
                            </h2>

                            <p class="text-sm opacity-70">
                                Track cash, bank accounts, and e-wallet balances
                                in one place.
                            </p>
                        </div>
                    </div>

                    <div class="card bg-base-100 shadow-sm">
                        <div class="card-body">
                            <h2 class="card-title text-base">
                                Clean Dashboard
                            </h2>

                            <p class="text-sm opacity-70">
                                Instantly see your balance and recent
                                transactions.
                            </p>
                        </div>
                    </div>
                </div>
            </section>
        </main>

        <!-- Footer -->
        <footer
            class="footer footer-center p-6 bg-base-100 text-base-content/60 mt-auto"
        >
            <aside>
                <p class="text-sm">Kash — personal money manager</p>
            </aside>
        </footer>
    </div>
</template>
