# DrillDraw Architecture Refactoring Analysis

## Current Architecture Problems

### 🔴 No Shape Abstraction
- **Dots** are stored as `List<Offset>` (just coordinates)
- **Rectangles** are stored as `List<Rectangle>` (separate class)
- **No unified interface** for different shape types
- **No common properties** like `id`, `isSelected`, `bounds`

### 🔴 Separate Storage Lists
```dart
class DrawingState {
  final List<Offset> dots;           // ❌ Just coordinates
  final List<Rectangle> rectangles;  // ❌ Separate list
  // No unified List<Shape>
}
```

### 🔴 Scattered Selection Logic
```dart
class DrawingState {
  final Offset? selectedDot;         // ❌ Separate selection for dots
  final String? selectedRectangleId; // ❌ Separate selection for rectangles
  // No unified selection management
}
```

### 🔴 Business Logic in Widgets
- **DotCanvas** has 13 different callback functions
- **All business logic** is handled in the main widget
- **No centralized controller** for canvas operations

### 🔴 Direct Hit-Testing in Painters
- **RectanglePainter** has `getRectangleAt()` method
- **DotPainter** has `getDotAt()` method
- **No unified hit-testing service**

## Refactoring Plan

### Phase 1: Shape Abstraction (Issues #167-#170)
1. **[P0.1] Define abstract Shape class with core interface** (#167)
2. **[P0.2] Create DotShape implementation** (#168)
3. **[P0.3] Create RectangleShape implementation** (#169)
4. **[P0.4] Replace separate lists with unified List<Shape>** (#170)

### Phase 2: Service Layer (Issues #171-#174)
5. **[P0.5] Create SelectionManager class with basic methods** (#171)
6. **[P0.6] Integrate SelectionManager with DrawingState** (#172)
7. **[P0.7] Create HitTestService with unified hit-testing** (#173)
8. **[P0.8] Replace painter hit-testing with HitTestService** (#174)

### Phase 3: Controller Layer (Issues #175-#176)
9. **[P0.9] Create CanvasController with core services** (#175)
10. **[P0.10] Refactor DotCanvas to use CanvasController** (#176)

## Target Architecture

### Unified Shape Interface
```dart
abstract class Shape {
  String get id;
  bool get isSelected;
  Rect get bounds;
  bool hitTest(Offset point);
  Shape copyWith({bool? isSelected});
}
```

### Unified Storage
```dart
class DrawingState {
  final List<Shape> shapes;  // ✅ Single unified list
  // No separate dot/rectangle lists
}
```

### Centralized Services
```dart
class SelectionManager {
  List<Shape> selectedShapes;
  void select(Shape shape);
  void clearSelection();
}

class HitTestService {
  Shape? getShapeAt(Offset point, List<Shape> shapes);
  List<Shape> getShapesInArea(Rect area, List<Shape> shapes);
}
```

### Thin Widgets
```dart
class DotCanvas extends StatelessWidget {
  final CanvasController controller;  // ✅ All logic in controller
  // No business logic in widget
}
```

## Benefits of Refactoring

- **Extensibility**: Easy to add new shape types
- **Maintainability**: Centralized business logic
- **Testability**: Clear separation of concerns
- **Performance**: Unified hit-testing and selection
- **Consistency**: Common interface for all shapes

## Current File Structure

lib/
├── models/
│ ├── drawing_mode.dart
│ ├── drawing_state.dart # ❌ Separate lists, scattered selection
│ └── rectangle.dart # ❌ No Shape interface
├── painters/
│ ├── combined_painter.dart
│ ├── dot_painter.dart # ❌ Direct hit-testing
│ └── rectangle_painter.dart # ❌ Direct hit-testing
├── widgets/
│ ├── dot_canvas.dart # ❌ 13 callbacks, all business logic
│ └── ...
└── constants/
└── app_constants.dart


## Next Steps

Start with **Issue #167** - Define abstract Shape class, as it's the foundation for all other refactoring work.