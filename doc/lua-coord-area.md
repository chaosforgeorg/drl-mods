# Lua API: `coord` and `area`

`coord` (a 2D integer position) and `area` (an inclusive rectangle of cells) are the two
geometry types used throughout the Lua scripts of DRL and Jupiter Hell Classic. The same API is
also used by Jupiter Hell, with the differences listed at the end.

## Conventions

- **Static vs. method.** Constructors, constants and library functions are called on the type:
  `coord.new( 1, 2 )`, `coord.fast_distance( a, b )`, `area.around( c, 2 )`. Everything else is
  a method called with `:` on a value: `c:clone()`, `ar:shrinked( 1 )`. The two are not
  interchangeable: `coord.clone( c )` and `a:fast_distance( b )` are errors.
- **Wrong argument types raise an error**, for example passing `nil` where a coord is expected.
- **Iterators reuse their coord.** `coord.cross`, `coord.around`, `area:coords()` and
  `area:edges()` yield **the same coord object** on every step, to avoid allocating a coord per
  step. Use it freely inside the loop, but `:clone()` it if you keep it:

  ```lua
  local free = {}
  for c in room:coords() do
      if level:get_cell( c ) == floor then
          table.insert( free, c:clone() )   -- without clone(), every entry would be the same coord
      end
  end
  ```

  Changing the yielded coord inside the loop does not affect the iteration.

## coord

### Construction and constants

| Item | Result |
|---|---|
| `coord( x, y )`, `coord.new( x, y )` | a new coord |
| `coord( n )`, `coord.new( n )` | `( n, n )` |
| `coord.ZERO` | `( 0, 0 )` |
| `coord.UNIT` | `( 1, 1 )` |
| `coord.CROSS` | array of the 4 orthogonal offsets, in order E, S, W, N: `(1,0)`, `(0,1)`, `(-1,0)`, `(0,-1)` |

`ZERO`, `UNIT` and the `CROSS` entries are shared objects: don't modify them.

### Fields and operators

| Item | Behaviour |
|---|---|
| `c.x`, `c.y` | read or assign; assigned values must be integers |
| `a + b`, `a - b`, `a * b`, `a / b` | componentwise; either side may be a coord or an integer (`c * 2`, `10 - c`). Division truncates |
| `-c` | negation |
| `a == b` | equal components |
| `tostring( c )` | `"(x,y)"` |

Arithmetic always returns a new coord.

### Methods

| Method | Returns |
|---|---|
| `c:clone()` | a copy |
| `c:get()` | `x, y` |
| `c:abs()` | componentwise absolute value |
| `c:sign()` | componentwise sign (-1, 0 or 1) |
| `c:tostring()` | `"(x,y)"` |

### Library functions

| Function | Returns |
|---|---|
| `coord.random( a, b )` | a random coord with `a.x <= x <= b.x` and `a.y <= y <= b.y` |
| `coord.distance( a, b )` | Euclidean distance (a float) |
| `coord.fast_distance( a, b )` | integer approximation of the Euclidean distance: `max( abs(dx), abs(dy) ) + floor( min( abs(dx), abs(dy) ) / 2 )`, where `dx`, `dy` are the differences between `a` and `b`. For example `(0,0)` to `(4,3)` gives 5 |
| `coord.cross( c )` | iterator over the 4 orthogonal neighbours of `c` (E, S, W, N). Reused coord |
| `coord.around( c )` | iterator over the 8 neighbours of `c`, clockwise from NW, excluding `c` itself. Reused coord |

`fast_distance` is what most game rules use (ranges, radii), so prefer it when matching
existing behaviour; it is not the same as `distance` rounded.

```lua
local walls = 0
for n in coord.cross( c ) do
    if level:get_cell( n ) == wall then walls = walls + 1 end
end
```

The neighbour iterators don't check level bounds; use `area:contains` (or the level's area)
if `c` may be on the map edge.

## area

An area is the rectangle of cells from corner `a` (top-left) to corner `b` (bottom-right),
**both inclusive**: `area( 1, 1, 3, 3 )` holds 9 cells. An area with `a.x > b.x` or
`a.y > b.y` is *improper* (empty).

### Construction

| Item | Result |
|---|---|
| `area( a, b )`, `area.new( a, b )` | from two corner coords |
| `area( x1, y1, x2, y2 )`, `area.new( x1, y1, x2, y2 )` | from four integers |
| `area.around( c, r )` | the square from `c - r` to `c + r`, including `c`. `r` defaults to 1 (a 3x3 area) |

### Fields and operators

| Item | Behaviour |
|---|---|
| `ar.a`, `ar.b` | the corners. Reading returns a copy; assign a coord to change a corner |
| `a == b` | equal corners |
| `tostring( ar )` | `"(x1,y1)-(x2,y2)"` |

### Methods

**Information**

| Method | Returns |
|---|---|
| `ar:get()` | `a, b` |
| `ar:clone()` | a copy |
| `ar:tostring()` | `"(x1,y1)-(x2,y2)"` |
| `ar:dim()` | the size as a coord: `b - a + (1,1)` |
| `ar:size()` | number of cells; 0 for an improper area |
| `ar:proper()` | `true` unless the area is improper |
| `ar:contains( x )` | `x` is a coord inside the area, or an area entirely inside it |
| `ar:is_edge( c )` | `c` is inside the area and on its border |

**Resizing.** The `-ed` forms return a new area; the others modify `ar` in place. The amount
can be one integer (both axes), two integers `( x, y )`, or a coord. It defaults to 1.

| Method | Effect |
|---|---|
| `ar:shrink( n )`, `ar:shrinked( n )` | move both corners inward by `n` |
| `ar:expand( n )`, `ar:expanded( n )` | move both corners outward by `n` |

```lua
local inner = room:shrinked()          -- one cell in from every side
local hall  = room:expanded( 2, 0 )    -- two cells wider on each side, same height
```

**Clamping**

| Method | Effect |
|---|---|
| `ar:clamp( other )` | moves each corner of `ar` into `other` (modifies `ar`) |
| `ar:clamped( other )` | the same, as a new area. For overlapping areas this is their intersection |
| `ar:clamp_coord( c )` | moves `c` into the area (modifies `c`) |

```lua
-- everything within 3 cells of the player, but never off the map
local ar = area.around( player.position, 3 ):clamped( level:get_area() )
```

**Iteration**

| Method | Yields |
|---|---|
| `ar:coords()`, or `ar()` | every cell, row by row. Reused coord |
| `ar:edges()` | every border cell, row by row. Reused coord |
| `ar:corners()` | the 4 corners: top-left, top-right, bottom-left, bottom-right |

The area is read as the loop goes, so don't resize the area you are iterating over inside the
loop.

**Random**

| Method | Returns |
|---|---|
| `ar:random_coord()` | a random cell |
| `ar:random_edge_coord()` | a random border cell |
| `ar:random_inner_edge_coord()` | a random border cell that is not a corner (a good door position) |
| `ar:random_subarea( dim )` | a random area of exactly `dim` cells (a coord) placed inside `ar` |

```lua
local room = level_area:random_subarea( coord( 7, 5 ) )
level:set_cell( room:random_inner_edge_coord(), "door" )
```

## Jupiter Hell differences

Jupiter Hell uses the same API, with these differences:

- `coord` is the integer member of a vector family (`ivec2`); `vec2`, `vec3`, `vec4` and
  others share most of the coord API.
- Swizzles: `c.yx`, `c.xx`, `col.rgb` and other 1-4 letter combinations of `xyzw` or `rgba`.
- Extra area methods: `ar:clamped_coord( c )` (returns a clamped copy), `ar:is_corner( c )`,
  `ar:overlaps( other )` (true if the areas share any cell), `ar:repair()` (swaps inverted
  corners).
