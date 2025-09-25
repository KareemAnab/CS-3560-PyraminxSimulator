# CS-3560-PyraminxSimulator
# Pyraminx Simulator — Design Choices & OOP Reasoning

## 1. Demo & Context
This design targets **Java 17 + JavaFX** using an **MVC architecture**.  
- **Model**: puzzle state and pure turn logic.  
- **View**: observes the model and renders with JavaFX.  
- **Controller**: parses notation, builds move objects, and manages history.  

## 2. Data Structure for State
I use a **piece-centric representation**. Each piece has an index position and orientation:
- **Edges (6)**: two colors, orientation bit `{0,1}` for flipped state.  
- **Centers (4)**: one color each, orientation `{0,1,2}` (useful for rotations/rendering consistency).  
- **Tips (4)**: orientation `{0,1,2}` for the small tips at corners.  

These are stored as integer arrays:
```java
int[] edgePos = new int[6], edgeFlip = new int[6];
int[] centerPos = new int[4], centerOri = new int[4];
int[] tipPos = new int[4], tipOri = new int[4];
```

## 3. Encapsulation
- All arrays are **private**; no external code can modify them directly.  
- State changes only occur via safe domain methods (`turnLayer`, `rotateTip`) or through the `Move.apply` method.  
- **Validation**:  
  - Constructors enforce unique piece membership.  
  - Orientations are constrained within valid ranges (mod 2 or mod 3).  
  - Parser rejects invalid tokens before they reach the model.  
- **Immutable access**: getters return **snapshots/DTOs** instead of the underlying arrays so the view can render without mutating state.  

## 4. Inheritance & Polymorphism
A **Command pattern** is used for all moves. Each move implements a common `Move` interface with `apply` and `undo`.  
This allows the controller to handle sequences of moves without knowing their concrete types, and it makes history/undo storage simple.

**Code Snippet (≤15 lines):**
```java
interface Move { 
  void apply(PyraminxModel m); 
  void undo(PyraminxModel m); 
}

final class TipTurn implements Move {
  private final int tip, cw;
  TipTurn(int tip, int cw){ this.tip=tip; this.cw=cw; }
  public void apply(PyraminxModel m){ m.rotateTip(tip, cw); }
  public void undo(PyraminxModel m){ m.rotateTip(tip, (3-cw)%3); }
}
```
## 5. MVC Boundaries
- **Model**: 
  - Holds arrays for edges, centers, and tips.  
  - Implements pure transformation logic (apply permutations + orientation deltas).  
  - Emits change events when state updates.  

- **Controller**: 
  - Parses notation (`U, L, R, B`, primes, doubles, and tip turns).  
  - Builds `Move` objects and applies them to the model.  
  - Manages **undo/redo history** by storing executed moves.  

- **View (JavaFX)**: 
  - Observes the model and renders the current state visually.  
  - Never mutates model data directly (read-only access through immutable snapshots).  

## 6. Testing Strategy
**Unit Tests focus on:**
1. **Inverse identity**: any sequence `S` followed by its inverse `S⁻¹` returns the puzzle to solved.  
2. **Tip triple-turn**: rotating a tip three times restores it, while unaffected stickers remain unchanged.  
3. **History fidelity**: applying and undoing a sequence correctly round-trips the state.  
4. **Edge case validation**: invalid orientations or duplicate pieces are rejected at construction; parser ensures only valid tokens are accepted.

## 7. Summary
This design emphasizes:

- **Piece-centric representation** → compact, efficient, easier validation.  
- **Encapsulation** → prevents illegal states and enforces invariants.  
- **Polymorphic Command pattern** → unifies move logic and simplifies undo/redo.  
- **MVC boundaries** → decouples puzzle state from rendering, enabling flexible UI options.  
- **Testing strategy** → invariant-driven, ensuring both correctness and robustness.  

**Bonus (+1)**: minimal invariant test case
```java
@Test
public void testInverseIdentity() {
    PyraminxModel m = new PyraminxModel();   
    Move seq = new LayerTurn(0, 1);          
    seq.apply(m);
    seq.undo(m);
    assertTrue(m.isSolved());               
}
```
