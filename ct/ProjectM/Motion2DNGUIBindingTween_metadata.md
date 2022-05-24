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
		File Offset 0x026483A0
		Ram Offset 0x1826495a0
		Virtual Method Slot: 65535

	Method: get_IsAtEnd:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x035CD090
		Ram Offset 0x1835ce290
		Virtual Method Slot: 65535

	Method: get_IsRunning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76AA0
		Ram Offset 0x180c77ca0
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CC090
		Ram Offset 0x1835cd290
		Virtual Method Slot: 65535

	Method: Play:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CC380
		Ram Offset 0x1835cd580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: forward
			Type: System.Boolean
			Default Value: True
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035CCFD0
		Ram Offset 0x1835ce1d0
		Virtual Method Slot: 65535

	Method: ReachedLimit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035CC390
		Ram Offset 0x1835cd590
		Virtual Method Slot: 65535

	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CCF80
		Ram Offset 0x1835ce180
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CC430
		Ram Offset 0x1835cd630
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
		File Offset 0x035CCB60
		Ram Offset 0x1835cdd60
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
		File Offset 0x035CC890
		Ram Offset 0x1835cda90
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
		File Offset 0x035CC9F0
		Ram Offset 0x1835cdbf0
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
		File Offset 0x035CC220
		Ram Offset 0x1835cd420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetObjectEndPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CC720
		Ram Offset 0x1835cd920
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
		File Offset 0x035CC0C0
		Ram Offset 0x1835cd2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetStartPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035CCE20
		Ram Offset 0x1835ce020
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
		File Offset 0x035CC5C0
		Ram Offset 0x1835cd7c0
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
		File Offset 0x035CCCC0
		Ram Offset 0x1835cdec0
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
		File Offset 0x035CC460
		Ram Offset 0x1835cd660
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
		File Offset 0x035CD080
		Ram Offset 0x1835ce280
		Virtual Method Slot: 65535
