Type: MagicaCloth.SimpleInputManager:
	Base Class: 
		MagicaCloth.CreateSingleton`1<MagicaCloth.SimpleInputManager>

	Interfaces:

	Static Field: MaxFinger
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Static Field: OnTouchDown
		Type: UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: OnTouchMove
		Type: UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: OnDoubleTouchMove
		Type: UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: OnTouchUp
		Type: UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: tapRadiusCm
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: flickRangeCm
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: flickCheckSpeed
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: OnTouchMoveCancel
		Type: UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: mouseWheelSpeed
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: mainFingerId
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: OnTouchTap
		Type: UnityEngine.Events.UnityAction`2<System.Int32,UnityEngine.Vector2>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: subFingerId
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: downPos
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: OnTouchFlick
		Type: UnityEngine.Events.UnityAction`4<System.Int32,UnityEngine.Vector2,UnityEngine.Vector2,UnityEngine.Vector2>
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: OnTouchPinch
		Type: UnityEngine.Events.UnityAction`2<System.Single,System.Single>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: lastPos
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: OnBackButton
		Type: UnityEngine.Events.UnityAction
		Offset in Defining Type: 0x40
		Has Default: False

	Field: flickDownPos
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: flickDownTime
		Type: System.Single[]
		Offset in Defining Type: 0x48
		Has Default: False

	Field: lastTime
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: mobilePlatform
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: mouseDown
		Type: System.Boolean[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: mouseOldMovePos
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: screenDpi
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: screenDpc
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Method: Init:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036192E0
		Ram Offset 0x18361a4e0
		Virtual Method Slot: 65535

	Method: InitSingleton:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03619150
		Ram Offset 0x18361a350
		Virtual Method Slot: 7

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0361A9D0
		Ram Offset 0x18361bbd0
		Virtual Method Slot: 65535

	Method: get_ScreenDpi:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0361AAA0
		Ram Offset 0x18361bca0
		Virtual Method Slot: 65535

	Method: get_ScreenDpc:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0361AA50
		Ram Offset 0x18361bc50
		Virtual Method Slot: 65535

	Method: CalcScreenDpi:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03618EC0
		Ram Offset 0x18361a0c0
		Virtual Method Slot: 65535

	Method: AllResetTouchInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03618E70
		Ram Offset 0x18361a070
		Virtual Method Slot: 65535

	Method: GetTouchCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03619140
		Ram Offset 0x18361a340
		Virtual Method Slot: 65535

	Method: IsUI:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03619310
		Ram Offset 0x18361a510
		Virtual Method Slot: 65535

	Method: UpdateMobile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03619440
		Ram Offset 0x18361a640
		Virtual Method Slot: 65535

	Method: CalcScreenRatioVector:
		Accessibility: Private
		Return Type: UnityEngine.Vector2
		File Offset 0x03618F10
		Ram Offset 0x18361a110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vec
			Type: UnityEngine.Vector2
			Default Value: 
	Method: CheckFlic:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03618F70
		Ram Offset 0x18361a170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fid
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: oldpos
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: nowpos
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 3:
			Name: downpos
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 4:
			Name: flicktime
			Type: System.Single
			Default Value: 
	Method: UpdateMouse:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0361A070
		Ram Offset 0x18361b270
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361A9F0
		Ram Offset 0x18361bbf0
		Virtual Method Slot: 65535
