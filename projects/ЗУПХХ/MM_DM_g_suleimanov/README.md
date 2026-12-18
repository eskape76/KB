# Локальная выгрузка канала Mattermost

- **channel_id:** `1htfyxjb9frtp8d4q8k4iktcde`
- **raw_posts:** `yyyyMMddTHHmmss_<post_id>.json` — время из `create_at` поста, часовой пояс **Europe/Moscow** (как в `MM_EDP_1C/sync.py`).
- **files:** бинарники с тем же префиксом по дате поста: `yyyyMMddTHHmmss_<file_id>__<имя>`.
- **raw_files_meta:** ответы `/api/v4/files/{id}/info`.
- Также: `channel.json`, `users.json`, `chat_timeline.md`, `index.jsonl`.

```bash
python3 scripts/mm_export_mm_channel.py --channel-id ... --out ...
# без вложений:
python3 scripts/mm_export_mm_channel.py --channel-id ... --out ... --skip-files
```
