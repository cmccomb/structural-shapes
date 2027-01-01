# structural-shapes cookbook

Run the recipe from a checkout of this crate. The Rust source shows the
inputs, calculation, and numerical checks.

## Select a catalog wide-flange section

### Problem

Find the lightest catalog section that meets bending-inertia and depth requirements.

### Run

```sh
cargo run --example select_section --features aisc
```

[Runnable Rust source](examples/select_section.rs)

### Inputs and units

Search AISC wide-flange sections. Use the W12X26 strong-axis second
moment of area as the minimum and cap depth at 0.36 m.

### Expected results

The example selects W14X26 (38.69 kg/m and about 1.020e-4 m⁴ about
the strong axis). It checks the catalog label and both constraints.

### How it works

Enable the `aisc` feature, filter by family, depth, and published
`Ix`, then minimize mass per unit length. Use the catalog properties
when passing the chosen cross-section into a beam model.

### Combine with EngX

Pass catalog area and `Ix` to [framex](https://github.com/cmccomb/framex)
in the [linkage-loaded deck](https://github.com/cmccomb/engx/blob/main/examples/linkage_loaded_deck.md).
