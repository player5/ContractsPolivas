# BROWN SWARM — активная очередь

Dispatcher читает публичную таблицу. Только успешное чтение корректного INDEX определяет активные ID и сквозные номера. Отсутствие всех номеров блокеров разрешает выдачу зависимого задания. Ошибка чтения не считается пустой очередью. Получение ответа или BROWN_FINISH не снимает зависимость.

| Contract ID | Тип | Исполнитель | Карточка | Промпт | Состояние |
|---|---|---|---|---|---|
| **C110C000SGM** | C | ChatGPT | [C110C000SGM](contracts/C110C000SGM.md) | [Задание](prompts/C110C000SGM-ChatGPT.md) | PUBLISHED |
| **C111C000WEB** | C | ChatGPT | [C111C000WEB](contracts/C111C000WEB.md) | [Задание](prompts/C111C000WEB-ChatGPT.md) | PUBLISHED |
| **C112C000WEB** | C | ChatGPT | [C112C000WEB](contracts/C112C000WEB.md) | [Задание](prompts/C112C000WEB-ChatGPT.md) | PUBLISHED |
| **C113C000WEB** | C | ChatGPT | [C113C000WEB](contracts/C113C000WEB.md) | [Задание](prompts/C113C000WEB-ChatGPT.md) | PUBLISHED |
| **C114C000WEB** | C | ChatGPT | [C114C000WEB](contracts/C114C000WEB.md) | [Задание](prompts/C114C000WEB-ChatGPT.md) | PUBLISHED |
| **C115C000WEB** | C | ChatGPT | [C115C000WEB](contracts/C115C000WEB.md) | [Задание](prompts/C115C000WEB-ChatGPT.md) | PUBLISHED |
| **C116C000WEB** | C | ChatGPT | [C116C000WEB](contracts/C116C000WEB.md) | [Задание](prompts/C116C000WEB-ChatGPT.md) | PUBLISHED |

Порядок публикации: [CUTTER.md](CUTTER.md). Формат и резервирование номеров: [NUMBERING.md](NUMBERING.md). GPT убирает только строку подтверждённого сохранения/нахождения результата. Качество проверяет независимый Validator; Dispatcher не оценивает содержимое и не пишет в GitHub.
