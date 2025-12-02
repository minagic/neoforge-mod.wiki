# Simulacra System — Developer Documentation

> _Advanced entity-bound spell replication framework for Minecraft modders._

---

## Core Concepts

### What is a Simulacrum?

A **Simulacrum** is a "background" spell slot tied to a specific **host entity**, capable of casting spells on behalf of a **caster** targeting a **target**. It mimics traditional spell behavior but is hosted on a separate proxy entity, which enables decentralized spellcasting.

### Entity Roles in Simulacra

- **Caster** (`casterUUID`): The original source of the spell's context.
- **Target** (`targetUUID`): The focus of the spell’s logic — usually the "carrier" or user, **not** necessarily the damage recipient.
- **Host** (`hostUUID`): The entity that maintains and ticks the simulacrum in its attachment. Can be different from both caster and target.

---

## Key Classes

### 1. `SimulacraAttachment`

This is the main entity-bound data container. Holds all active background simulacra and tracks spell readiness.

```java
private ResourceLocation activeChannelingSpellID = null;
private Map<ResourceLocation, SimulacrumSpellSlot> backgroundSimulacra = new HashMap<>();
private Map<ResourceLocation, Float> simulacraReadiness = new HashMap<>();
```

#### Key Static Methods

```java
SimulacraAttachment.addSimulacrum(...)
SimulacraAttachment.removeSimulacrum(...)
SimulacraAttachment.clearSimulacra(...)
SimulacraAttachment.setChanneling(...)
SimulacraAttachment.clearChanneling(...)
```

### 2. `SimulacrumSpellSlot`

Encapsulates one instance of a spell being maintained on a host entity.

#### Key Fields

```java
private final UUID hostUUID;
private final UUID casterUUID;
private final UUID targetUUID;
private int lifetime;
private int maxLifetime;
private final int threshold;
private SpellCastContext context;
```

#### Lifecycle Methods

```java
public void resolveContext(Level level);
public void tick();
public void exitSpellSlot();
```

### 3. `SimulacrumSpellData`

Used to pass state info into spell context on each tick or cast. Contains info like:

```java
int lifetime, int threshold;
int maxLifetime, originalMaxLifetime;
```

---

##Developer Safety Guidelines

### Avoid Unsafe Ownership

Using **entities not involved** in the spell (i.e., neither caster nor target) as the **host** is discouraged unless you know what you're doing. While technically supported, this:

- May break context assumptions.
- Can cause confusing "why did my spell stop?" bugs when hosts die.
- Won’t crash, but *will silently fail* (spell stops ticking).

Emit a **warning** in such cases:
> _"Warning: You are applying a simulacrum to an entity that is not involved in the spell. Are you sure you are doing what you think you are doing?"_

---

## Key Design Choices

### Why not multiple simulacra per spell?

This system enforces **one simulacrum per spell per host**.

- Keeps lookup fast (no list scanning)
- Simplifies spell metadata integrity
- Prevents ambiguous backreferences during ticks
- Allows **bypass via proxy hosts** if needed

This approach reduces memory use, runtime checks, and preserves mental clarity.

---

## Testing Patterns

- Simulacra should fail silently when their host dies (no ticks).
- Host and caster/target UUID mismatches should be treated as unsupported but allowed (with warnings).
- Manual metadata injection into simulacra is discouraged — rely on lifecycle hooks (`tick`, `exitSpellSlot`).

---

## HUD Rendering (optional)

```java
SimulacraAttachment.render(GuiGraphics gui)
```

- Displays current active channeling spell with progress bar.
- Shows all other active simulacra underneath.
- Uses `simulacraReadiness` to track bar fill.

---

## TL;DR Mental Model

> Spells are executed on **targets**,
> Initiated by a **caster**,
> And maintained by a **host**.

Spell logic does not care **who hosts it** — only that the host entity continues to exist.
