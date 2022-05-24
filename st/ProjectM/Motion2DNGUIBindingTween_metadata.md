Type: StunShared.UI.Motion2DNGUIBindingTween:
	Base Class: 
		StunShared.UI.Motion2DNGUIBinding

	Interfaces:

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Delay
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: LoopTimes
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TweenType
		Type: StunShared.UI.TweenType
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: PlayOnAwake
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: ResetOnStop
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Field: _CurrentTimeValue
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: _IsRunning
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _LoopCount
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: _Direction
		Type: StunShared.UI.TweenDirection
		Offset in Defining Type: 0x70
		Has Default: False

	Method: get_CurrentTimeValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0E290
		Ram Offset 0x180e0ee90
		Virtual Method Slot: 65535

	Method: get_IsAtEnd:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CEF390
		Ram Offset 0x184ceff90
		Virtual Method Slot: 65535

	Method: get_IsRunning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019E3650
		Ram Offset 0x1819e4250
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEE390
		Ram Offset 0x184ceef90
		Virtual Method Slot: 65535

	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEE680
		Ram Offset 0x184cef280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forward
			Type: System.Boolean
			Default Value: True
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEF2D0
		Ram Offset 0x184cefed0
		Virtual Method Slot: 65535

	Method: ReachedLimit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CEE690
		Ram Offset 0x184cef290
		Virtual Method Slot: 65535

	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEF280
		Ram Offset 0x184cefe80
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEE730
		Ram Offset 0x184cef330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: System.Boolean
			Default Value: True
		Parameter 1:
			Name: evaluate
			Type: System.Boolean
			Default Value: True
	Method: SetObjectStartValues:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEEE60
		Ram Offset 0x184cefa60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: values
			Type: StunShared.UI.Motion2DValues
			Default Value: 
	Method: SetObjectEndValues:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEEB90
		Ram Offset 0x184cef790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: values
			Type: StunShared.UI.Motion2DValues
			Default Value: 
	Method: SetObjectStartPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEECF0
		Ram Offset 0x184cef8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: GetObjectStartPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x04CEE520
		Ram Offset 0x184cef120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetObjectEndPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEEA20
		Ram Offset 0x184cef620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: GetObjectEndPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector2
		File Offset 0x04CEE3C0
		Ram Offset 0x184ceefc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetStartPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEF120
		Ram Offset 0x184cefd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: bindingIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: SetEndPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEE8C0
		Ram Offset 0x184cef4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: bindingIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: SetStartColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEEFC0
		Ram Offset 0x184cefbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: bindingIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: SetEndColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEE760
		Ram Offset 0x184cef360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj
			Type: UnityEngine.GameObject
			Default Value: 
		Parameter 1:
			Name: bindingIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CEF380
		Ram Offset 0x184ceff80
		Virtual Method Slot: 65535
