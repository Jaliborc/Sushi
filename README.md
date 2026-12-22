![Fishing Guide](https://cdn.jsdelivr.net/gh/Jaliborc/Sushi-3.2@web/preview/3.3/fishing-guide-westfall.webp)

[![Patreon](http://img.shields.io/badge/news%20&%20rewards-patreon-ff4d42)](https://www.patreon.com/jaliborc)
[![Paypal](http://img.shields.io/badge/donate-paypal-1d3fe5)](https://www.paypal.me/jaliborc)
[![Discord](http://img.shields.io/badge/discuss-discord-5865F2)](https://bit.ly/discord-jaliborc)

# Sushi-3.3 🍣

**Sushi brings a React-like, declarative approach to building interfaces in World of Warcraft .**

You describe which widgets to show based on your addon's current state.
When a [Group](https://jaliborc.github.io/Sushi-3.2/#Group) updates, Sushi creates, recycles and positions those widgets for you.

Want to show a mana warning only to healers? Wrap its creation in an `if` statement.
Sushi layouts automatically, and a [Scroll](https://jaliborc.github.io/Sushi-3.2/#Scroll) can add a scrollbar only when the controls no longer fit.

<p align="center"><br><img src="https://cdn.jsdelivr.net/gh/Jaliborc/Sushi-3.2@web/preview/3.3/dungeon-companion-westfall.webp" alt="Dungeon Companion settings panel">
<br><em>Dungeon Companion built with <a href="https://jaliborc.github.io/Sushi-3.2/#ScrollingOptions">ScrollingOptions</a></em></p>

## Getting Started

> 💡 Requires [LibStub](https://www.wowace.com/projects/libstub) and [Poncho-2.0](https://github.com/jaliborc/poncho-2.0).

**[Explore the Sushi documentation](https://jaliborc.github.io/Sushi-3.2/)** to see the widgets in game, browse the class hierarchy, and find methods, callbacks and Lua examples.

For example, the [Choice](https://jaliborc.github.io/Sushi-3.2/#DropChoice) widget lets the player choose one option from a list. Here's how to build the home port selector from the Fishing Guide at the top of the page:

```lua
local Sushi = LibStub('Sushi-3.3')
local port = Sushi.Choice(UIParent, 'Home port', 'ratchet')
port:SetPoint('LEFT')
port:AddChoices {
	{key = 'ratchet', text = 'Ratchet'},
	{key = 'bay', text = 'Booty Bay'},
	{key = 'harbor', text = 'Menethil Harbor'},
}

port:SetCall('OnInput', function(self, key)
	print('Home port:', self:GetText())
	print('Selected key:', key)
end)
```

The third argument, `'ratchet'`, selects the initial port. When the player chooses **Booty Bay**, the dropdown displays that name and passes `'bay'` to `OnInput`. You can store the key in your addon settings even if you translate the display text.

Use `SetCall` to register a callback. You can register several callbacks for the same event.  Lower-case properties (e.g. `.left = 5`) are safe to set. When you're done with a frame, calling `port:Release()` wipes those properties along with its callbacks and returns the widget to a shared pool for reuse.

## Building a Settings Panel

[Group](https://jaliborc.github.io/Sushi-3.2/#Group) automatically arranges its children.
[ScrollingOptions](https://jaliborc.github.io/Sushi-3.2/#ScrollingOptions) is a variant of `Group` that registers itself as a page under **Settings → AddOns** and displays a scrollbar when needed.

```lua
local Sushi = LibStub('Sushi-3.3')
local trackPools = true

Sushi.ScrollingOptions('Fishing Journal'):SetChildren(function(panel)
	local check = panel:Add('Check', 'Track fishing pools')
	check:SetCall('OnInput', function(_, checked) trackPools = checked end)
	check:SetChecked(trackPools)
end)
```

Each time Sushi renders the panel, it runs the function you passed to `SetChildren`. Here, `panel:Add` places a checkbox and `SetChecked` sets its state from `trackPools`. When the player toggles the checkbox, `OnInput` updates `trackPools` so the next time the panel opens, it remembers their choice.

## 🙏 Reminder
If you use Sushi in your addon, please list it as a dependency on CurseForge. It's a big help! 👍
