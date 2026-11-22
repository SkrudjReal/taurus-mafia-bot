# Taurus Mafia Bot — modern aiogram 3 rewrite

A modern architecture for the Taurus Mafia Telegram bot using `uv`, Python 3.12+, and current `aiogram 3.x`.
Functionality matches the original legacy `bot.py` and adds a new roulette feature through `рулетка` / `/spin` commands.

## What's included

- `src/taurus_mafia_bot/main.py` — entry point, `Bot`, `Dispatcher`, dependency injection.
- `src/taurus_mafia_bot/config.py` — settings from `.env` through `pydantic-settings`.
- `src/taurus_mafia_bot/db.py` — async SQLite layer using `aiosqlite` + migrations.
- `src/taurus_mafia_bot/services/` — business logic:
  - `economy.py` — users, profiles, balances, transfers, conversion, administrators;
  - `shop.py` — dynamic shop bonus catalog;
  - `missions.py` — missions from `data/missions.json`, reports, approval, and rewards;
  - `roulette.py` — roulette, prize list, probabilities, guaranteed NFTs, and prize distribution.
- `src/taurus_mafia_bot/routers/` — aiogram 3 routers:
  - `start.py` — `/start`, `/help`, `/info`, `/id`, `.ид`, `/dev`, `/tw`, `/top`, `/convert`, profile;
  - `shop.py` — shop, bonus purchases, owned bonuses, usage requests, bonus management;
  - `roulette.py` — `рулетка`, `/spin`, inline spins;
  - `admin.py` — `/tm`, `/tc`, `/admin`, `/apanel`, `/users`, `/user`, `/rass`, `-прокрут`, game rewards;
  - `missions.py` — `Мои задания` (“My missions”), reports, admin approval, mission creation, import/export, `/reset_missions`.
- `tests/` — tests for the economy, conversion, shop, missions, and roulette.

## Commands and features

### User commands

- `/start` — register/update a profile and open the main menu.
- `/help` or `хелп` — help menu.
- `/info` — current chat/topic ID.
- `/id`, `.ид`, `/ид`, `.id` — user ID: yourself, the user in a reply, or a user found by `@username`/ID.
- `/dev` or `/developer` — developer contact.
- `/tw` — balance.
- `/top`, `/topt`, `топ`, or `топ тауронов` — paginated user rankings by `T`, with inline page switching and the total sum of all Taurons.
- `/convert` — convert `TC` to `T` at the current rate.
- `Профиль` (“Profile”) — user card + inventory.
- `Магазин` (“Shop”) — bonus catalog from the admin panel.
- `Мои бонусы` (“My bonuses”) — inventory with usage request buttons.
- `Мои задания` (“My missions”) — active missions and report submission.
- `рулетка` or `/spin` — show the roulette, prize list, and spin button costing `5 T`.
- `/муу @user/ID amount` or `/муу amount` as a reply — transfer `T`.
- `/буи @user/ID amount` or `/буи amount` as a reply — transfer `TC`.

### Administrator commands

- `/tm @user/ID amount` or `/tm amount` as a reply — grant/deduct `T`.
- `/tc @user/ID amount` or `/tc amount` as a reply — grant/deduct `TC`.
- `/apanel` — admin panel.
- `/admin @user/ID` — toggle a user's administrator access; available to the owner.
- `/adm @user/ID` — alias for `/admin`.
- `/users` — user list.
- `/user @user/ID` — user card.
- `/rass` — text broadcast to all registered users with delivery error diagnostics.
- `/reset_missions` — return completed missions to pending.
- `-прокрут` — reset the global roulette spin counter; owner only.
- `выдать т победителям 10` / `выдать тс участникам 5` — grant rewards by replying to a game message containing numeric IDs (grant 10 T to winners / 5 TC to participants).
- Bonus management in `/apanel`: list, add, delete.
- Mission management in `/apanel`: list, single-line creation, JSON import/export.
- Approve/reject mission reports and bonus usage requests using inline buttons.

## Shop and bonuses

- The shop loads bonuses from the `shop_bonus_types` table.
- Add a bonus: `/apanel` → `Управление бонусами` (“Manage bonuses”) → `Добавить бонус` (“Add bonus”) → send `Name | Description | Price`.
- A purchase deducts `T` and adds a bonus to `user_prizes`.
- Bonus purchases send notifications only to the default log topic `LOG_CHAT_ID`/`LOG_THREAD_ID`.
- Bonus usage requests are sent only to the separate topic `BONUS_REQUEST_LOG_CHAT_ID`/`BONUS_REQUEST_LOG_THREAD_ID`.
- Administrator actions (`/tm`, `/tc`, `/admin`, `/adm`, bulk game rewards) are logged to `ADMIN_ACTION_LOG_CHAT_ID`/`ADMIN_ACTION_LOG_THREAD_ID`.
- User transfers (`/муу`, `/буи`) are logged to `PLAYER_ACTION_LOG_CHAT_ID`/`PLAYER_ACTION_LOG_THREAD_ID`.

## Roulette

- Commands: `рулетка`, `/spin`.
- The commands show a prize list in an expandable blockquote and the `Крутить рулетку — 5 T` (“Spin roulette — 5 T”) button.
- Regular prizes: `АТ-1` (AT-1), `АТ-2` (AT-2), `Снять варн` (Remove warning), `Тауроны` (Taurons), `Преф-2` (Pref-2), `Покупка режима` (Mode purchase), `Брак` (Marriage), `Развод` (Divorce), `VIP в Ирисе` (Iris VIP), `Зазывала VIP` (Promoter VIP).
- Special prizes: `Telegram Premium` — 1%, `ТГ NFT` (TG NFT) — 2%.
- Every 50th global roulette spin guarantees `ТГ NFT` (TG NFT); every 100th global spin is also covered by this guarantee.
- The `Тауроны` (Taurons) prize grants the user 3 `T`; other prizes appear in `Мои бонусы` (“My bonuses”).

## Setup

```bash
cd ~/projects/mainstream/taurus-mafia-bot
cp .env.example .env
nano .env
```

Fill in at least:

```dotenv
BOT_TOKEN=bot_token
OWNER_ID=primary_admin_telegram_id
ADMIN_IDS=primary_admin_telegram_id,another_admin_telegram_id
LOG_CHAT_ID=-1003333957923
LOG_THREAD_ID=2215
ADMIN_ACTION_LOG_CHAT_ID=-1003333957923
ADMIN_ACTION_LOG_THREAD_ID=2213
PLAYER_ACTION_LOG_CHAT_ID=-1003333957923
PLAYER_ACTION_LOG_THREAD_ID=2217
ROULETTE_LOG_CHAT_ID=-1003333957923
ROULETTE_LOG_THREAD_ID=18657
BONUS_REQUEST_LOG_CHAT_ID=-1003333957923
BONUS_REQUEST_LOG_THREAD_ID=1
```

By default, values are hardcoded as in the legacy `bot.py`: regular logs go to `https://t.me/c/3333957923/2215`, roulette logs separately to `https://t.me/c/3333957923/18657`, and bonus usage requests to `https://t.me/c/3333957923/1`.
Notifications are not duplicated in private messages to administrators/the owner; `ADMIN_IDS` is used for access checks.

## Running with uv

```bash
uv sync
uv run taurus-mafia-bot
```

Alternatively:

```bash
uv run python -m taurus_mafia_bot
```

## Tests

```bash
uv run pytest -q
uv run python -m compileall -q src bot.py main.py
```

## Legacy files

`bot.py` and `main.py` are retained as thin compatibility entry-point wrappers that start the new packaged code in `src/taurus_mafia_bot`.

The old aiogram 2.x monolith is no longer the project's working architecture, but user-facing functionality is being ported to the current modular architecture.
# taurus-mafia-bot
