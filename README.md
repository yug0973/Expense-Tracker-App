# Expense Tracker

A Flutter app for Android that tracks spending against category budgets and works out how much of your income you can actually spend. You enter your monthly income, your fixed costs and a savings goal. The app subtracts an estimate of income tax, the fixed costs and the savings, and shows what is left for the month and per remaining day. Everything is stored on the phone in SQLite. There is no account and no server.

<table>
  <tr>
    <td width="33%"><img src="docs/home.png" alt="Home: ₹7,169 spent of ₹28,925 usable money, ₹21,755.67 remaining; an insight that Entertainment is at 75% or more of its budget; the money flow card with ₹28,925 spendable after savings, ₹1,112 a day, income ₹60,000, deductions ₹23,075 and tax ₹4,708; today ₹0 and yesterday ₹770"/></td>
    <td width="33%"><img src="docs/budgets.png" alt="Budgets: ₹7,169 spent of ₹28,925, 25% used; top spending Food and Dining ₹2,380, Shopping ₹1,899 and Entertainment ₹1,650; category rows such as Auto and Transport ₹1,240 of ₹3,000 (41% used) and Entertainment ₹1,650 of ₹2,000 (83% used)"/></td>
    <td width="33%"><img src="docs/money-flow.png" alt="Money flow: a ₹8,000 savings goal; daily safe-to-spend ₹1,112 with 26 days remaining; monthly income ₹60,000; deductions of estimated tax ₹4,708, Netflix ₹649, Spotify ₹119, electricity ₹1,800, internet ₹799 and rent ₹15,000"/></td>
  </tr>
</table>

The screenshots are from the release build on an Android 16 emulator, with sample data entered for one month.

## What it does

- **Money flow:** monthly income, minus an estimated income tax, minus fixed expenses, minus a monthly savings goal, gives "spendable after savings". Dividing it by the days left in the month, today included, gives a daily safe spend.
- **Fixed expenses:** each has an amount, a due day and a type (subscription, bill, rent or other), and the Money Flow tab groups them by type. Quick picks fill in common bills, and subscriptions such as Netflix and Spotify with a suggested price.
- **Tax estimate:** yearly income is taxed at 0% up to ₹2,50,000, 5% up to ₹5,00,000, 20% up to ₹10,00,000 and 30% above that, then divided by 12.
- **Category budgets:** four default categories (Auto & Transport, Entertainment, Food & Dining, Shopping), and you can add, rename, re-budget, reset or delete them. Each shows what is spent, what is left and the percentage used.
- **Adding expenses:** an amount, an optional note and a category, from the centre button or the home screen, plus "Repeat last" to log the most recent expense again.
- **Home insights:** a ring of spending against spendable money, today against yesterday, categories at 75% of their budget or more, a month-end projection at the current daily pace, and one message chosen by rule: over budget, a category over its budget, a category near its limit, a projected overspend, or on track.
- **Calendar:** the expenses for a chosen day, and the month's total by category.
- **Settings:** your name and email, a light or dark theme, and a currency choice, all kept with SharedPreferences.

## Tech stack

| Part | Built with |
|---|---|
| App | Flutter, Dart 3, Material widgets with custom painters for the arcs |
| State | Provider (`ChangeNotifier`) |
| Storage | SQLite through sqflite for budgets, expenses, income, fixed expenses and settings; SharedPreferences for the profile, theme and currency |
| Other packages | path, dotted_border, vector_math (for the arcs), and calendar_agenda (MIT), vendored in `dev_lib/` |

## Architecture

```mermaid
flowchart TB
  V["Screens: Home, Budgets, Calendar, Money Flow, Add Expense, Settings"] --> P["ExpenseProvider: budgets, expenses, income, fixed expenses, savings goal, money-flow maths"]
  V --> O["UserProvider, ThemeProvider, CurrencyProvider"]
  P --> D["DatabaseHelper: SQLite, schema version 5"]
  O --> SP[SharedPreferences]
```

- **`lib/common/expense_provider.dart`** loads everything from the database at start-up, holds it in memory, and does the arithmetic: totals, tax, deductions and the usable balance. Screens read from it and call it to change data, and it writes to SQLite before notifying them.
- **`lib/common/database_helper.dart`** creates the tables, seeds the four default categories, and upgrades older databases.
- **`lib/view/`** has one folder per screen. `main_tab` holds the bottom bar and the centre add button.

## Run it locally

You need the Flutter SDK, and an Android phone with USB debugging or an Android emulator. These steps were run on 6 December 2026 with Flutter 3.32.5 and an Android 16 (API 36) emulator.

```bash
git clone https://github.com/yug0973/Expense-Tracker-App.git
cd Expense-Tracker-App
flutter pub get
flutter devices          # check that the phone or emulator is listed
flutter run
```

`flutter analyze` reports no errors (6 warnings and about 300 style hints, mostly deprecated `withOpacity` calls). To build an installable file, run `flutter build apk --release`. The release build is signed with the debug key, so it is for testing only.

On Windows, if Gradle stops with `Unable to establish loopback connection`, your temp folder path probably contains a space. Point Java at a folder without one, for example `set JAVA_TOOL_OPTIONS=-Djdk.net.unixdomain.tmpdir=C:\gradle-tmp` (the folder must exist), and run the build again.

The project also has an `ios/` folder, but it hasn't been built or tested on iOS.

## A hard problem: turning a salary into a number you can spend today

Most expense trackers report what you have already spent. The question this app answers is different: given my income and everything that leaves my account anyway, how much can I spend today? That depends on several inputs that change at different times, and every screen has to agree on the answer.

- **One place for the maths:** income, fixed expenses and the savings goal live in `ExpenseProvider`, which computes the tax, the deductions and the usable balance. Home, Budgets and Money Flow read the same values, so editing the rent updates every screen at once.
- **Tax from monthly income:** the app asks for a monthly figure, because that is how people think about pay. Tax is worked out on the yearly figure, so the provider multiplies by 12, applies the slabs and divides by 12 again.
- **Never a negative budget:** each step is clamped at zero. If fixed costs exceed income, the app shows ₹0 to spend rather than a negative daily allowance.
- **Days left include today:** on the 6th of a 31-day month the balance is split over 26 days, not 25, so the daily figure is still right on the last day of the month.
- **Saved as you go:** each change is written to SQLite before the screens are told, so closing the app never loses an entry, and the next start-up loads it back.

## Known limitations

Found by running and reading the code; not fixed yet.

- **The daily figure ignores spending so far:** daily safe spend is spendable after savings ÷ days left, without subtracting what you have already spent this month.
- **Budgets don't reset each month:** a category's spent amount grows until you reset that category by hand. The month-end projection and the home ring use these running totals.
- **Simplified tax:** the slabs are hard-coded, with no rebate, cess or deductions, so the figure is an estimate.
- **Currency is only a label:** the setting is saved, but every amount is still shown in rupees.
- **Unreachable or unfinished parts:** the app opens straight to the main tabs, so the welcome, sign-in and sign-up screens are never shown. The savings-goal records in the database have no screen to create them, so "Saved so far" stays at ₹0. The Sorting and Summary settings aren't used by any screen.
- **Upgrades clear data:** moving an older database to schema version 5 deletes its income, fixed expenses and savings goals.
- **"Yesterday" on the 1st:** on the first day of a month the "yesterday" total is always ₹0.
- **Unused dependencies:** `carousel_slider` and the vendored `card_swiper` are declared in `pubspec.yaml` but never imported.
- **No tests:** there is no `test/` folder for the app; only the vendored packages have tests.
