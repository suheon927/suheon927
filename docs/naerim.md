# Naerim coffee journal

I wanted to remember how I arrived at a cup of coffee I liked. With Naerim I can bring up yesterday’s beans and recipe, change one condition and compare the results. I wanted a brewing guide for iPhone and iPad. Swift holds the current brewing stage, and SwiftUI reads that state so the instructions change when the brewer moves to the next step.

<a id="from-screen-behavior-to-implementation"></a>
<a id="product-context-recording-the-conditions-behind-a-cup"></a>

## App walkthrough

Choose beans and a recipe, follow the pours, then save the brewing conditions and tasting notes. The next brew can start from those settings. [Screenshots and walkthrough](https://yisuheon.dev/en/projects/naerim/#screens)

## 1. Keep historical brews independent of editable recipes

If I used 240 g of water yesterday and change my recipe to 260 g today, yesterday’s cup still needs to say 240 g. Each brew saves a copy of its recipe and equipment values.

<a id="architecture"></a>
<a id="technology-and-responsibilities"></a>
<a id="2-recover-a-brew-across-termination-and-failed-writes"></a>
<a id="3-make-persistence-an-explicit-boundary-for-ui-changes"></a>

## What syncs between devices?

```mermaid
flowchart TD
    B["Brew a cup"] --> S["Save the cup with its recipe snapshot"]
    S --> C["SwiftData and private iCloud sync"]
    B --> T["Keep the running timer on this device"]
```

To record a cup offline, SwiftData stores the beans, equipment, recipes and saved brews on the device. CloudKit syncs them across the user’s devices through their existing private iCloud account, so they need no Naerim sign-up. The current timer and unsaved notes belong to the device making the coffee. A local recovery file lets that session resume when the app reopens.

<a id="how-i-used-ai"></a>

## A case I tested with AI

Under some locale settings, a single 50.5 g pour was saved as two pours of 50 g and 5 g. I used Codex to change the save path to use the numeric input directly instead of parsing the displayed text. Tests checked that one 50.5 g pour stayed one entry in both decimal-point and decimal-comma locales.

<a id="4-reject-invalid-quantities-without-losing-the-recipe-draft"></a>

## A public Swift example

When the total water changes, the editor scales the individual pours. One test uses three equal pours and a target of 1 g. At 0.1 g precision the result is 0.3, 0.3 and 0.4 g, adding up to exactly 1 g. If a calculation fails, the original draft stays available for correction.
