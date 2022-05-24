Type: StunShared.UI.Motion2DNGUIBinding:
	Base Class: 
		StunShared.UI.Evaluateable

	Interfaces:

	Field: Data
		Type: StunShared.UI.Motion2DBindingData
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <OriginalBindings>k__BackingField
		Type: StunShared.UI.Motion2DTimelineBinding[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Events
		Type: System.Collections.Generic.List`1<StunShared.UI.Motion2DEvent>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _PrevTime
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Static Field: _Graphics
		Type: System.Collections.Generic.List`1<UnityEngine.UI.Graphic>
		Offset in Defining Type: 0xFFFFFFFF80000000
		Has Default: False

	Method: get_OriginalBindings:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DTimelineBinding[]
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: set_OriginalBindings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00879910
		Ram Offset 0x18087a510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: StunShared.UI.Motion2DTimelineBinding[]
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEF3A0
		Ram Offset 0x184ceffa0
		Virtual Method Slot: 65535

	Method: GetMotion2DValues:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DValues
		File Offset 0x04CF0480
		Ram Offset 0x184cf1080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: go
			Type: UnityEngine.GameObject
			Default Value: 
	Method: GetDifference:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DMask
		File Offset 0x04CF00D0
		Ram Offset 0x184cf0cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: values1
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 1:
			Name: values2
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 2:
			Name: mask
			Type: StunShared.UI.Motion2DMask
			Default Value: 
	Method: GetColor:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x04CEFE40
		Ram Offset 0x184cf0a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
		Parameter 1:
			Name: alpha
			Type: System.Single
			Default Value: 
	Method: GetGraphicComponents:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF0310
		Ram Offset 0x184cf0f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: go
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: canvasGroup
			Type: UnityEngine.CanvasGroup
			Default Value: 
		Parameter 2:
			Name: textMeshPro
			Type: TMPro.TextMeshProUGUI
			Default Value: 
		Parameter 3:
			Name: text
			Type: UnityEngine.UI.Text
			Default Value: 
	Method: SetMotion2DValues:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF0810
		Ram Offset 0x184cf1410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: values
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 1:
			Name: go
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: mask
			Type: StunShared.UI.Motion2DMask
			Default Value: 
		Parameter 3:
			Name: componentData
			Type: StunShared.UI.Motion2DComponentData
			Default Value: 
	Method: SetMotion2DValues:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF19E0
		Ram Offset 0x184cf25e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: values
			Type: StunShared.UI.Motion2DValues
			Default Value: 
		Parameter 1:
			Name: go
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 2:
			Name: mask
			Type: StunShared.UI.Motion2DMask
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEF480
		Ram Offset 0x184cf0080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: invokeEventCallbacks
			Type: System.Boolean
			Default Value: True
	Method: GetComponentData:
		Accessibility: Public
		Return Type: StunShared.UI.Motion2DComponentData
		File Offset 0x04CEFE80
		Ram Offset 0x184cf0a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: go
			Type: UnityEngine.GameObject
			Default Value: 
	Method: EvaluateTime:
		Accessibility: Public
		Return Type: StunShared.UI.Evaluateable/State
		File Offset 0x04CEF430
		Ram Offset 0x184cf0030
		Virtual Method Slot: 5

		Parameter 0:
			Name: elapsed
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: invokeEventCallbacks
			Type: System.Boolean
			Default Value: True
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEF790
		Ram Offset 0x184cf0390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: data
			Type: StunShared.UI.Motion2DBindingData
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF2DE0
		Ram Offset 0x184cf39e0
		Virtual Method Slot: 65535
