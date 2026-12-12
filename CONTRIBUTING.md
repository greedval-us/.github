# Участие в разработке

[English](#english)

## Русский

1. Проверьте README и правила конкретного проекта. Если меняется привычное поведение или формат данных, полезно сначала обсудить это в задаче.
2. Выделите для изменения отдельную ветку, например `fix/calendar-deadline`. Одну задачу вместе с её тестами обычно удобно проверять в одном PR.
3. Перед коммитом просмотрите `git diff --staged`. Отделите несвязанные правки. Для примеров и снимков экрана используйте вымышленные данные.
4. В PR объясните причину изменения, опишите результат и укажите, как его проверить. Если что-то проверить не удалось, напишите об этом.

### Сообщения коммитов

В первой строке назовите конкретное действие. Используйте формат `тип(область): действие`. Область можно опустить.

```text
fix(calendar): preserve the original report date when moving a deadline
test(quotas): cover concurrent requests and repeated refunds
feat(reports): add scheduled exports
docs: explain how to run the desktop app
```

Для переработки кода без изменения поведения используйте `refactor`, для автоматических проверок — `ci`, для сборки и зависимостей — `build`. Заголовок PR должен объяснять итог всей работы, особенно если он станет сообщением общего коммита при squash.

### Что оставить в закрытом канале

Не публикуйте служебные данные, персональные сведения, ключи или необработанные журналы. Для сообщения об уязвимости следуйте правилам безопасности проекта. Если закрытый канал не указан, запросите его без технических подробностей.

## English

Read the project's README and local guidelines first. For changes to existing behavior or data formats, consider discussing the proposal in an issue before you start.

- Use a focused branch such as `fix/calendar-deadline`. Keep related code and tests together. Split unrelated changes.
- Review `git diff --staged` before committing. Use synthetic data in examples and screenshots.
- Write a specific commit subject in the form `type(scope): action`. The scope is optional. See the [examples above](#сообщения-коммитов). Use a descriptive PR title that can stand on its own after a squash merge.
- Explain why the change matters, what changed, and how to verify it. Include actual test results and mention anything you could not check.

Keep internal records, personal information, secrets, and raw logs out of public reports. Follow the project's security policy for vulnerabilities. If no private channel is listed, request one without disclosing technical details.
