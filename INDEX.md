# BROWN SWARM — активная очередь

Dispatcher читает публичную таблицу. Только успешное чтение корректного INDEX определяет активные ID и сквозные номера. Отсутствие всех номеров блокеров разрешает выдачу зависимого задания. Ошибка чтения не считается пустой очередью. Получение ответа или BROWN_FINISH не снимает зависимость.

| Contract ID | Тип | Исполнитель | Карточка | Промпт | Состояние |
|---|---|---|---|---|---|
| **C108C000SGM** | C | ChatGPT | [C108C000SGM](contracts/C108C000SGM.md) | [Задание](prompts/C108C000SGM-ChatGPT.md) | PUBLISHED |
| **C109C000SGM** | C | ChatGPT | [C109C000SGM](contracts/C109C000SGM.md) | [Задание](prompts/C109C000SGM-ChatGPT.md) | PUBLISHED |
| **C110C000SGM** | C | ChatGPT | [C110C000SGM](contracts/C110C000SGM.md) | [Задание](prompts/C110C000SGM-ChatGPT.md) | PUBLISHED |

Порядок публикации: [CUTTER.md](CUTTER.md). Формат и резервирование номеров: [NUMBERING.md](NUMBERING.md). GPT убирает только строку подтверждённого сохранения/нахождения результата. Качество проверяет независимый Validator; Dispatcher не оценивает содержимое и не пишет в GitHub.
