# AI Skills Lab

Reusable instructions for AI agents, with a concrete task and a way to check the result. This is the public skills repository for [ИИ-скиллы в деле](https://t.me/ii_skills_v_dele) and [AI Skills Lab](https://t.me/ai_skills_lab_en).

| Skill | Use it when you need to |
| --- | --- |
| [verify-ui-change](skills/verify-ui-change/SKILL.md) | Check a changed UI flow in a real browser and establish whether the result survives a reload. |

Each skill is a self-contained folder under `skills/` with a `SKILL.md` entry point in the [Agent Skills format](https://agentskills.io/specification). Copy the folder into a skills directory supported by your agent, or open `SKILL.md` and give the instructions to it for a one-off task. The UI-check skill needs browser access to a local or otherwise authorized test environment.

## По-русски

Здесь лежат скиллы, на которые ссылаются оба канала. Первый — [`verify-ui-change`](skills/verify-ui-change/SKILL.md). Он помогает проверить, сохранилось ли изменение в приложении после перезагрузки, и зафиксировать, что удалось проверить. Скиллы других авторов указываем ссылкой на оригинал. Если добавим свою адаптацию, укажем источник, версию и условия лицензии.
