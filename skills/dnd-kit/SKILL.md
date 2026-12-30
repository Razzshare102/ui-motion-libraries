---
name: dnd-kit
description: dnd kit drag-and-drop toolkit for React — sortable lists, kanban boards, draggable cards that make room as you drag and settle naturally, with pointer/touch/keyboard sensors and accessibility built in. Wrapper skill written from upstream docs; source https://github.com/clauderic/dnd-kit
---

# dnd kit (wrapper)

Wrapper skill — guidance only, no upstream code was run or copied at install
time. Source repo: https://github.com/clauderic/dnd-kit · Docs:
https://dndkit.com

Headless: dnd kit reports what was dragged over what; you own the data and
the rendering. It does not use the HTML5 drag-and-drop API.

## When to use
- Sortable lists/grids, kanban boards, dashboard widget rearrangement,
  file reordering, drag between containers.
- Skip for a simple one-off drag (Motion `drag` is enough) or file upload
  dropzones (native events / a dropzone lib).

## Install (per project, never globally)
```bash
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
npm install @dnd-kit/modifiers   # optional: axis lock, bounds, snap
```
Note: a newer `@dnd-kit/react` package with a different API exists (0.x at
last check); the established production API below is `@dnd-kit/core` +
`@dnd-kit/sortable`. Do not mix the two APIs in one feature.

## Minimal sortable example
```tsx
import { DndContext, closestCenter, type DragEndEvent } from '@dnd-kit/core'
import { SortableContext, useSortable, arrayMove, verticalListSortingStrategy } from '@dnd-kit/sortable'
import { CSS } from '@dnd-kit/utilities'

function SortableItem({ id, label }: { id: string; label: string }) {
  const { attributes, listeners, setNodeRef, transform, transition } =
    useSortable({ id })
  return (
    <div ref={setNodeRef} {...attributes} {...listeners}
      style={{ transform: CSS.Transform.toString(transform), transition }}>
      {label}
    </div>
  )
}

export function List({ items, setItems }) {
  function onDragEnd(e: DragEndEvent) {
    const { active, over } = e
    if (over && active.id !== over.id) {
      setItems((prev) => arrayMove(prev,
        prev.findIndex(i => i.id === active.id),
        prev.findIndex(i => i.id === over.id)))
    }
  }
  return (
    <DndContext collisionDetection={closestCenter} onDragEnd={onDragEnd}>
      <SortableContext items={items.map(i => i.id)}
        strategy={verticalListSortingStrategy}>
        {items.map(i => <SortableItem key={i.id} {...i} />)}
      </SortableContext>
    </DndContext>
  )
}
```

## Key API
- `DndContext` — wraps the drag area; `onDragStart/Over/End`, `sensors`,
  `collisionDetection` (`closestCenter`, `rectIntersection`, …), `modifiers`.
- `useDraggable({id})` / `useDroppable({id})` — low-level building blocks;
  droppable gives `isOver` for hover styling.
- `SortableContext` + `useSortable` — reorderable preset; strategies:
  `verticalListSortingStrategy`, `horizontalListSortingStrategy`,
  `rectSortingStrategy`.
- `DragOverlay` — floating drag preview + drop animation. Keep it always
  mounted; conditionally render its children.
- Sensors: `PointerSensor`, `TouchSensor`, `KeyboardSensor` via
  `useSensor`/`useSensors`. Set an activation constraint so clicks still
  work: `useSensor(PointerSensor, { activationConstraint: { distance: 8 } })`.
- Modifiers: `restrictToVerticalAxis`, `restrictToParentElement`, snap-to-grid.

## Easing / fine-tune
- Neighbour shuffle + settle use the `transition` from `useSortable`;
  default is well-tuned. To customise, pass a transition config to
  `useSortable` (duration/easing) — keep ~200–250ms, ease-out-ish
  `cubic-bezier(0.25, 1, 0.5, 1)`; slower feels sticky.
- DragOverlay drop animation: `dropAnimation={{ duration: 250, easing:
  'cubic-bezier(0.18, 0.67, 0.6, 1.22)' }}` for a slight settle overshoot.

## Pitfalls
- IDs must be stable and unique; index-as-id breaks reordering.
- Forgetting `touch-action: none` on the drag handle breaks touch dragging
  (listeners + CSS), and forgetting the activation distance breaks clicks
  and text selection inside cards — use a dedicated drag handle then.
- Multi-container (kanban): handle moves in `onDragOver`, finalise in
  `onDragEnd`, and render the active card in `DragOverlay`.
- Keyboard sensor needs `sortableKeyboardCoordinates` for sortable lists.
