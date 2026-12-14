# @brinda_yawa/easycal

A lightweight, zero-dependency JavaScript calendar library with:

- `mode: 'standard'` for `month`, `week`, and `day` views
- `mode: 'timeline'` for `resourceTimelineDay`, `resourceTimelineWeek`, and `resourceTimelineMonth`
- Built-in event form logic that can now be fully customized

## Installation

```bash
npm install @brinda_yawa/easycal
```

## Quick start

```js
import EasyCal from '@brinda_yawa/easycal';
import '@brinda_yawa/easycal/style.css';

const cal = new EasyCal('#calendar', {
  mode: 'standard',
  defaultView: 'month',
  events: []
});
```

## Event Form Customization

Use `eventFormRenderer` to override create/edit form UI while keeping EasyCal's internal create/update/delete logic:

```js
const cal = new EasyCal('#calendar', {
  mode: 'timeline',
  defaultView: 'resourceTimelineWeek',
  eventFormRenderer: (context) => {
    return `
      <form data-ec-form>
        <h3>${context.mode === 'edit' ? 'Edit event' : 'Create event'}</h3>
        <input name="title" value="${context.event?.title || ''}" placeholder="Title" required />
        <input name="start" type="datetime-local" required />
        <input name="end" type="datetime-local" required />
        <select name="resourceId"></select>
        <p class="ec-popup-error" hidden></p>
        <button type="button" data-ec-action="cancel">Cancel</button>
        ${context.mode === 'edit' ? '<button type="button" data-ec-action="delete">Delete</button>' : ''}
        <button type="submit" data-ec-action="${context.mode === 'edit' ? 'update' : 'save'}">
          ${context.mode === 'edit' ? 'Update' : 'Save'}
        </button>
      </form>
    `;
  }
});
```

### Context Object Explained

`eventFormRenderer` receives:

```ts
{
  mode: 'create' | 'edit',
  event?: EventObject,
  date?: Date,
  resourceId?: string,
  save: (data?) => void,
  update: (data?) => void,
  delete: () => void,
  close: () => void,
}
```

Behavior:

- `dateClick` opens **create mode** with prefilled `date` and `resourceId`.
- `eventClick` opens **edit mode** with the selected `event`.
- `resourceId` is normalized and passed in standard/timeline payloads.
- Internal event lifecycle stays centralized in EasyCal (`addEvent`, `updateEvent`, `removeEvent`).

## Event hooks

All hooks are supported and normalized:

- `dateClick(info)` (alias: `onDateClick`)
- `eventClick(info)` (alias: `onEventClick`)
- `eventDrop(info)` (alias: `eventDrag`)
- `onDateChange(info)`
- `onEventsChange(events, info)`: called after an event is added, updated or removed, whether from the popup, a drag/resize or the API (`addEvent`, `updateEvent`, `removeEvent`). `events` is the full current list as plain objects (same shape as the `events` option, with `start`/`end` as `Date`). `info` is `{ action: 'add' | 'update' | 'remove', event }`. It is **not** called when events are loaded through the `events` option or `setOptions`.

```js
const cal = new EasyCal('#calendar', {
  events,
  onEventsChange: (events, { action }) => saveToServer(events),
});
```

## Views

- Standard mode: `month`, `week`, `day`. Timeline mode: `resourceTimelineDay`, `resourceTimelineWeek`, `resourceTimelineMonth`.
- The first view comes from `initialView` (or `defaultView`); if it is not allowed in the current mode, the first allowed view is used.
- There is no `view` option: change the view with `cal.changeView(name)`. Changing `mode` with `setOptions` resets the view to the first allowed one, so call `changeView` afterwards if needed.
- The month view shows every event that overlaps the day, including timed events (e.g. 09:00–11:00).

## Resource Basics

Resources work out of the box with a minimal structure:

```js
const cal = new EasyCal('#calendar', {
  mode: 'timeline',
  defaultView: 'resourceTimelineDay',
  resources: [
    { id: 'room-a', title: 'Room A' },
    { id: 'room-b', title: 'Room B' }
  ]
});
```

## Custom Resource Structure

Resources are fully flexible. You can pass any shape (including nested `children`) as long as each resource resolves to a stable id.

```js
const resources = [
  { id: 'a', label: 'Room A', icon: '🏢', description: 'Main hall' },
  { id: 'b', name: 'Room B', capacity: 50, type: 'conference' },
  {
    id: 'c',
    name: 'Floor C',
    children: [
      { id: 'c1', name: 'Room C1', capacity: 16 }
    ]
  }
];
```

## `resourceFieldMap`

Maps your resource fields to the ones EasyCal reads. Only two keys are supported:

| Key | Default | Description |
| --- | --- | --- |
| `id` | `id` | Field used as the resource id (matched with `event.resourceId`). |
| `label` | `title` | Field used as the displayed label. If missing, EasyCal falls back to `title`, `label`, `name`, then the id. |

```js
new EasyCal('#calendar', {
  mode: 'timeline',
  resources: [{ code: 'R1', name: 'Room 1' }],
  resourceFieldMap: { id: 'code', label: 'name' },
});
```

## `resourceRenderer`

Use `resourceRenderer` to fully control each resource row cell:

```js
const cal = new EasyCal('#calendar', {
  mode: 'timeline',
  defaultView: 'resourceTimelineWeek',
  resources,
  resourceRenderer: (resource) => {
    return `
      <div class="my-resource">
        <span>${resource.icon || ''}</span>
        <strong>${resource.label || resource.title || resource.name}</strong>
        <small>${resource.description || ''}</small>
      </div>
    `;
  }
});
```

`resourceRenderer` supports returning either:

- `string` (HTML string)
- `HTMLElement`

## Best practices

- Keep resource ids stable across renders (`resourceId` matching depends on this).
- Keep custom renderers lightweight.
- Use `resourceFieldMap` for API adaptation.
- In custom forms, prefer `data-ec-form` + `data-ec-action` to reuse built-in validation + persistence.

## API

```js
cal.addEvent(event)
cal.removeEvent(id)
cal.updateEvent(id, patch)
cal.getEvents()        // normalized internal events
cal.exportEvents()     // plain event objects (same as onEventsChange)
cal.changeView(viewName)
cal.next()
cal.prev()
cal.today()
cal.destroy()
```

## License

MIT
