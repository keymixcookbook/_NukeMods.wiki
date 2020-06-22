### Tool list
- modules: [TestFlight](#TestFlight) | [ExprPrompt](#ExprPrompt) | [SetLabel](#SetLabel)
- gizmos: [GradeAOV](#GradeAOV)

***

# TestFlight
`version 2.0`

**nuke dockable panel for testing python modules with click of a button**
- Browse directory for modules
- select module to test with auto populated dropdown

> version 2.0 update
- update core test function to match exactly with nuke's built-in `Script Editor`
- Save test log in `.nuke/` directory and load recently successful execute on relaunch
- add `function to call` field, custom single-line debug code to execute
- add tooltip with suggested function to call, auto-populate and auto-updated with selected module


package list:
- `TestFlight_v2.0.py`
- `Qt.py`

![mod_testflight](https://github.com/tianlunjiang/_NukeStudio/blob/master/__Doc/_wiki/TestFlight/_img/TestFlight_v2.0.png?raw=true)

- nukepedia: [link](http://www.nukepedia.com/python/misc/kp_testflight_v1)
- [direct download](https://github.com/tianlunjiang/_NukeStudio/raw/master/__Doc/_wiki/TestFlight/_zip/TestFlight_v2.0.zip)

[&#9776; Back to top](#Tool-list)

# ExprPrompt
`version 1.1`

**frameless popup UI for nuke expressions**
- keywards replacement for multiple channels and expr fields
- choose channels for expressions
- adding wrapers
- cyclable buttons for which expr knob to fill
- with preset buttons for quick actions
- `$ch`: sub for channels; `$ly`: sub for layers

package list:
- `ExprPrompt.py`
- `Qt.py`

![ExprPrompt](https://github.com/tianlunjiang/_NukeStudio/blob/master/__Doc/_wiki/ExprPrompt/_img/ExprPrompt_v1.1.png?raw=true)

String input autocomplet presets:
```python
['rgb', 'rgba', 'alpha', 'max(r,g,b)', 'min(r,g,b)', 'a>0',
'r/g', 'r/b', 'g/r', 'g/b', 'b/r', 'b/g',
'isinf($ch)?$ch(x+1,y):$ch','isnan($ch)?$ch(x-1,y):$ch']
```

Preset Buttons
```python
{'STMap': [
    ('expr0','(x+0.5)/width'),
    ('expr1','(y+0.5)/height')
    ],
'Luma-Rec709': [
    ('expr0', 'r*0.2126+g*0.7152+b*0.0722'),
    ('channel0','rgb')
    ],
'Raw Lighting': [
    ('expr0', 'rgba.red/<albeto>.red'),
    ('expr1', 'rgba.green/<albeto>.green'),
    ('expr2', 'rgba.blue/<albeto>.blue')
    ],
'Depth Normalize': [
    ('channel0', 'depth'),
    ('expr0', 'z==0?0:1/z')
    ]
}
```

- nukepedia: [link](http://www.nukepedia.com/python/ui/exprprompt)
- [direct download](https://github.com/tianlunjiang/_NukeStudio/raw/master/__Doc/_wiki/ExprPrompt/_zip/ExprPrompt_v1.1.zip)

[&#9776; Back to top](#Tool-list)

# SetLabel
`version 1.1`

**frameless popup for setting node labels**

package list:
- `SetLabel.py`
- `Qt.py`

![SetLabel](https://github.com/tianlunjiang/_NukeStudio/blob/master/__Doc/_wiki/Labler/labeler.png?raw=true)

- nukepedia: [link](http://www.nukepedia.com/python/nodegraph/ku_labler)
- [direct download](https://github.com/tianlunjiang/_NukeStudio/raw/master/__Doc/_wiki/Labler/_zip/labler_v1.0.zip)

[&#9776; Back to top](#Tool-list)

# GradeAOV
`version 1.0`

**Grade AOVs individually without breaking out**
- select upto 4 aovs at a time
- preview LayerContactSheet Original, Graded AOVs
- can change minus/plus, divide/multiply operations and add/remove a input mask

package list:
- `GradeAOV.nk`

![GradeAOV](https://github.com/tianlunjiang/_NukeStudio/blob/master/__Doc/_wiki/GradeAOV/overview.png?raw=true)

- nukepedia: [link](http://www.nukepedia.com/...)
- [direct download](https://github.com/tianlunjiang/_NukeStudio/raw/master/__Doc/_wiki/GradeAOV/_zip/GradeAOV_v1.0.zip)

[&#9776; Back to top](#Tool-list)
