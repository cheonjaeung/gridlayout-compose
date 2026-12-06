---
hide:
  - navigation
---

# Migrating to Official Compose Grid

Grid APIs become stable since Jetpack Compose 1.13.0 and Compose Multiplatform 1.13.0. As a result, Gridlayout for Compose library is no more maintained.

This guide provides high-level overview of how to migrate your grid layouts to the official grid of the 1.13.0 version.

## Requirements

- Android: Upgrade Jetpack Compose to 1.13.0 or above.
- iOS or Desktop: Upgrade Compose Multiplatform 1.13.0 or above.

!!! note
    On Android, Jetpack Compose 1.13.0 requires minimum SDK 24 or above and compile SDK 37.1 or above.

## Sequential Grids

There is one layout composable named `Grid` to place items in grid layout, for both horizontal and vertical. You can replace `VerticalGrid` and `HorizontalGrid` with `Grid`, and set `config` to define how to place items.

```kotlin
// Before
VerticalGrid(columns = SimpleGridCells.Fixed(3)) {
    Item()
}

// After
Grid(config = { repeat(3) { column(minmax(0.dp, 1.fr)) } }) {
    Item(modifier = Modifier.fillMaxWidth())
}
```

For the `HorizontalGrid`, you should set `flow = GridFlow.Column`.

```kotlin
// Before
HorizontalGrid(rows = SimpleGridCells.Fixed(3)) {
    Item()
}

// After
Grid(
    config = {
        repeat(3) { row(minmax(0.dp, 1.fr)) }
        flow = GridFlow.Column
    }
) {
    Item(modifier = Modifier.fillMaxHeight())
}
```

!!! note
    Unlike the default behavior of this library, items in official `Grid` are not filled to the cell size. Add `fillMaxWidth/Height` to keep the same size.<br>If you used `fill = false`, no change is needed.

## Box Grid

`BoxGrid` is replaced by `Grid` with both rows and columns defined. Use `Modifier.gridItem` instead of `position`, `row`, `column`.

```kotlin
// Before
BoxGrid(
    rows = SimpleGridCells.Fixed(3),
    columns = SimpleGridCells.Fixed(3),
) {
    Item(modifier = Modifier.position(row = 0, column = 1))
    Item(modifier = Modifier.position(row = 1, column = 0))
}

// After
Grid(
    config = {
        repeat(3) { row(minmax(0.dp, 1.fr)) }
        repeat(3) { column(minmax(0.dp, 1.fr)) }
    }
) {
    Item(
        modifier = Modifier
            .gridItem(row = 1, column = 2)
            .fillMaxSize()
    )
    Item(
        modifier = Modifier
            .gridItem(row = 2, column = 1)
            .fillMaxSize()
    )
}
```

!!! warning
    Unlike this library, indices of `Grid` are **1-based**. You should use N+1 indices for official `Grid`.

!!! warning
    Unlike this library, `gridItem` modifiers are not merged in chaining calls. Only the first one is applied and others are ignored. Set grid item properties in a single `gridItem` call.

!!! note
    In `BoxGrid`, items without a position are placed at the first cell. But in `Grid`, items without a position are placed in the next empty cell. Specify both `row` and `column` to overlap items.

!!! note
    Unlike the default behavior of this library, items in official `Grid` are not filled to the cell size. Add `fillMaxSize` to keep the same size.<br>If you used `fill = false`, no change is needed.

## Cell Strategy

Official `Grid` defines tracks in `config` instead of using cell strategy classes.

### Fixed

`SimpleGridCells.Fixed` is directly replaced with `repeat` and `column`.

```kotlin
// Before
VerticalGrid(columns = SimpleGridCells.Fixed(3)) {...}

// After
Grid(config = { repeat(3) { column(minmax(0.dp, 1.fr)) } }) {...}
```

### Adaptive

`SimpleGridCells.Adaptive` is not directly replaced. Instead, calculate the number of tracks from `constraints` in `config`.

```kotlin
// Before
VerticalGrid(
    columns = SimpleGridCells.Adaptive(80.dp),
    horizontalArrangement = Arrangement.spacedBy(4.dp),
) {...}


// After
Grid(
    config = {
        val gap = 4.dp
        val count = ((constraints.maxWidth.toDp() + gap) / (80.dp + gap)).toInt().coerceAtLeast(1)
        repeat(count) { column(minmax(0.dp, 1.fr)) }
        columnGap(gap)
    }
) {...}
```

### FixedSize

`SimpleGridCells.FixedSize` is not directly replaced. Instead, calculate the number of tracks and use fixed size.

```kotlin
// Before
VerticalGrid(columns = SimpleGridCells.FixedSize(80.dp)) {...}

// After
Grid(
    config = {
        val count = (constraints.maxWidth.toDp() / 80.dp).toInt().coerceAtLeast(1)
        repeat(count) { column(80.dp) }
    }
) {...}
```

## Spacing

`Grid` doesn't have arrangement parameters. It only supports fixed gaps between tracks. Replace `Arrangement.spacedBy` with `columnGap` and `rowGap`.

```kotlin
// Before
VerticalGrid(
    columns = SimpleGridCells.Fixed(3),
    horizontalArrangement = Arrangement.spacedBy(8.dp),
    verticalArrangement = Arrangement.spacedBy(4.dp),
) {...}

// After
Grid(
    config = {
        repeat(3) { column(minmax(0.dp, 1.fr)) }
        columnGap(8.dp)
        rowGap(4.dp)
    }
) {...}
```

## Arrangement

`Grid` doesn't have arrangement parameters. Instead, use `wrapContentSize` modifier with `Alignment`.

### Center

```kotlin
// Before
VerticalGrid(
    modifier = Modifier.fillMaxWidth(),
    columns = SimpleGridCells.FixedSize(80.dp),
    horizontalArrangement = Arrangement.Center,
) {...}

// After
Grid(
    modifier = Modifier
        .fillMaxWidth()
        .wrapContentWidth(Alignment.CenterHorizontally),
    config = {
        val count = (constraints.maxWidth.toDp() / 80.dp).toInt().coerceAtLeast(1)
        repeat(count) { column(80.dp) }
    },
) {...}
```

### End

```kotlin
// Before
VerticalGrid(
    modifier = Modifier.fillMaxWidth(),
    columns = SimpleGridCells.FixedSize(80.dp),
    horizontalArrangement = Arrangement.End,
) {...}

// After
Grid(
    modifier = Modifier
        .fillMaxWidth()
        .wrapContentWidth(Alignment.End),
    config = {
        val count = (constraints.maxWidth.toDp() / 80.dp).toInt().coerceAtLeast(1)
        repeat(count) { column(80.dp) }
    },
) {...}
```

!!! warning
    There is no equivalent for `SpaceBetween`, `SpaceEvenly` and `SpaceAround` on both the main axis and the cross axis.

## Alignment

`Grid` doesn't have the parameters for `Alignment`. Instead, use `gridItem` modifier to the items with `alignment` parameter.

```kotlin
// Before
VerticalGrid(
    columns = SimpleGridCells.Fixed(count = 3, fill = false),
    contentAlignment = Alignment.Center,
) {
    Item()
    Item(modifier = Modifier.align(Alignment.BottomEnd))
}

// After
Grid(config = { repeat(3) { column(minmax(0.dp, 1.fr)) } }) {
    Item(modifier = Modifier.gridItem(alignment = Alignment.Center))
    Item(modifier = Modifier.gridItem(alignment = Alignment.BottomEnd))
}
```

!!! warning
    Unlike this library, `gridItem` modifiers are not merged in chaining calls. Only the first one is applied and others are ignored. Set grid item properties in a single `gridItem` call.

## Spanning Cells

Replace `span` modifier with `columnSpan` and `rowSpan` parameter of `gridItem` modifier.

```kotlin
// Before
VerticalGrid(columns = SimpleGridCells.Fixed(3)) {
    Item(modifier = Modifier.span { 2 })
}

// After
Grid(config = { repeat(3) { column(minmax(0.dp, 1.fr)) } }) {
    Item(modifier = Modifier.gridItem(columnSpan = 2))
}
```

For `BoxGrid`:

```kotlin
// Before
BoxGrid(
    rows = SimpleGridCells.Fixed(3),
    columns = SimpleGridCells.Fixed(3),
) {
    Item(
        modifier = Modifier
            .position(row = 0, column = 0)
            .span { BoxGridItemSpan(row = 2, column = 2) }
    )
}

// After
Grid(
    config = {
        repeat(3) { row(minmax(0.dp, 1.fr)) }
        repeat(3) { column(minmax(0.dp, 1.fr)) }
    }
) {
    Item(modifier = Modifier.gridItem(row = 1, column = 1, rowSpan = 2, columnSpan = 2))
}
```

### Spanning Max Line

`Grid` takes a fixed span value instead of a lambda, so calculating dynamic span size using `maxLineSpan` and `maxCurrentLineSpan` is not available.

To make an item fill the whole line like `maxLineSpan`, use `GridScope.MaxGridIndex`.

```kotlin
// Before
Item(modifier = Modifier.span { maxLineSpan })

// After
Item(modifier = Modifier.gridItem(columnSpan = GridScope.MaxGridIndex))
```

## Features without Direct Equivalents

### Fill Max Main Axis Size

Replace `fillMaxMainAxisSize` with `fillMaxWidth/Height`.

```kotlin
// Before
Item(modifier = Modifier.fillMaxMainAxisSize())

// After
Item(modifier = Modifier.fillMaxHeight())
```

### Extended Cell Strategy for Simple Grids

`ExtendedGridCells.SimpleGridCells.Track` can be replaced by defining each track in `config`.

```kotlin
// Before
VerticalGrid(
    columns = ExtendedGridCells.SimpleGridCells.Track(
        GridTrack.Fixed(80.dp),
        GridTrack.Weight(1f),
        GridTrack.Weight(2f),
    )
) {...}

// After
Grid(
    config = {
        column(80.dp)
        column(minmax(0.dp, 1.fr))
        column(minmax(0.dp, 2.fr))
    }
) {...}
```

!!! note
    Use `weight.fr` in `minmax` to replace `GridTrack.Weight`.

`ExtendedGridCells.SimpleGridCells.Responsive` can be replaced by calculating directly with `constraints` in `config`.

```kotlin
// Before
VerticalGrid(
    columns = ExtendedGridCells.SimpleGridCells.Responsive { availableSize ->
        if (availableSize > 400.dp) SimpleGridCells.Fixed(4) else SimpleGridCells.Fixed(2)
    }
) {...}

// After
Grid(
    config = {
        val count = if (constraints.maxWidth.toDp() > 400.dp) 4 else 2
        repeat(count) { column(minmax(0.dp, 1.fr)) }
    }
) {...}
```

### Extended Cell Strategy for Lazy Grids

`ExtendedGridCells.GridCells` and `ExtendedGridCells.StaggeredGridCells` are for lazy grids, and there is no replacement. Implement your own cell strategy class or copy this library's implementation.
