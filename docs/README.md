# Optional CLI settings · Настройки CLI

[English guide](../README.md) · [Инструкция на русском](../README.ru.md)

## Testing compaction

Use `/compact` to test recovery manually. To test automatic compaction, choose a threshold below the available context window for your model. The example uses 40,000 tokens for one CLI process. A low threshold can cause frequent compactions and extra token use.

```bash
codex -c model_auto_compact_token_limit=40000
```

To apply a different threshold to an existing conversation, exit the previous process and start a new one with `resume` in the same working directory.

```bash
codex resume --last -c model_auto_compact_token_limit=40000
```

The plugin never changes these settings. Launch Codex without the override to use your usual configuration. In CLI 0.177.4 we observed that reloading the settings during a session did not apply a new threshold until we resumed in another process.

## Проверка сжатия

Для ручной проверки выполните `/compact`. Для автоматической выберите порог ниже доступного окна вашей модели. В примерах выше задано 40 000 токенов на один запуск CLI. Слишком низкий порог может привести к частым сжатиям и дополнительному расходу токенов.

Чтобы поменять порог для существующего чата, завершите предыдущий процесс и запустите команду с `resume` в том же рабочем каталоге. В CLI 0.177.4 при нашей проверке новый порог после перечитывания настроек сработал только при возобновлении чата в другом процессе.

Плагин не меняет настройки окна. Для возврата к обычной конфигурации запустите Codex без параметра `-c`.

[Development rules](../AGENTS.md)

The optional local log `decisions.md` stays outside Git.
Необязательный журнал решений `decisions.md` хранится локально.
