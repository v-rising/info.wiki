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
		File Offset 0x022B5120
		Ram Offset 0x1822b6320
		Virtual Method Slot: 65535

	Method: get_ForceHilight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F664C0
		Ram Offset 0x180f676c0
		Virtual Method Slot: 65535

	Method: set_ForceHilight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B51A0
		Ram Offset 0x1822b63a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: InitInstantHighlight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B5040
		Ram Offset 0x1822b6240
		Virtual Method Slot: 65535

	Method: DoStateTransition:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022B4AB0
		Ram Offset 0x1822b5cb0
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
		File Offset 0x022B4980
		Ram Offset 0x1822b5b80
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
		File Offset 0x022B5060
		Ram Offset 0x1822b6260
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
		File Offset 0x022B4A30
		Ram Offset 0x1822b5c30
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triggerName
			Type: System.String
			Default Value: 