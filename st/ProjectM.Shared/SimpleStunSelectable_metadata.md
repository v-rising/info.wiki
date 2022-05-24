Type: ProjectM.UI.SimpleStunSelectable:
	Base Class: 
		UnityEngine.UI.Selectable

	Interfaces:

	Field: TargetSettings
		Type: ProjectM.UI.ButtonTarget[]
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _ForceHilight
		Type: System.Boolean
		Offset in Defining Type: 0x100
		Has Default: False

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BD19B0
		Ram Offset 0x180bd25b0
		Virtual Method Slot: 65535

	Method: get_ForceHilight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BD1A30
		Ram Offset 0x180bd2630
		Virtual Method Slot: 65535

	Method: set_ForceHilight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD1A40
		Ram Offset 0x180bd2640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: InitInstantHighlight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD18D0
		Ram Offset 0x180bd24d0
		Virtual Method Slot: 65535

	Method: DoStateTransition:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BD1340
		Ram Offset 0x180bd1f40
		Virtual Method Slot: 26

		Parameter 0:
			Name: state
			Type: UnityEngine.UI.Selectable/SelectionState
			Default Value: 
		Parameter 1:
			Name: instant
			Type: System.Boolean
			Default Value: 
	Method: DoFontSwap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD1210
		Ram Offset 0x180bd1e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: TMPro.TMP_Text
			Default Value: 
		Parameter 1:
			Name: newFont
			Type: TMPro.TMP_FontAsset
			Default Value: 
	Method: StartColorTween:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD18F0
		Ram Offset 0x180bd24f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphic
			Type: UnityEngine.UI.Graphic
			Default Value: 
		Parameter 1:
			Name: targetColor
			Type: UnityEngine.Color
			Default Value: 
		Parameter 2:
			Name: fadeDuration
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: instant
			Type: System.Boolean
			Default Value: 
	Method: DoSpriteSwap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD12C0
		Ram Offset 0x180bd1ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: image
			Type: UnityEngine.UI.Image
			Default Value: 
		Parameter 1:
			Name: newSprite
			Type: UnityEngine.Sprite
			Default Value: 
	Method: TriggerAnimation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triggerName
			Type: System.String
			Default Value: 