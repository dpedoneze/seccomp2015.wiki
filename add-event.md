Para adicionar um evento, só precisa adicionar este `code`:

```html
    <div data-place="1|2|''" class="schedule-item">
        <div class="schedule-time">
          <span class="time">{START} - {END}h</span>
          <span class="place">Laboratório|Auditório</span>
        </div>
        <div class="schedule-info">
          <span class="schedule-title">
            {ITEM NAME}
          </span>
          <span class="speaker">{ITEM SPEAKER}</span>
        </div>
      </div>
```

#### Considerações:

- `data-place` será onde o mesmo será visivel, 1 para laboratório e 2 para auditório.
- Adicionar o código dentro de um `<div class="schedule-content" data-schedule='DAY'>` para que o mesmo torne-se parte da agenda do dia `DAY`.

> É necessário adicionar o mesmo na ordem correta.
