Type: RootMotion.Baker:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		RootMotion.Baker/Mode

	Field: frameRate
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: keyReductionError
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: mode
		Type: RootMotion.Baker/Mode
		Offset in Defining Type: 0x20
		Has Default: False

	Field: animationClips
		Type: UnityEngine.AnimationClip[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: animationStates
		Type: System.String[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: loop
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: saveToFolder
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: appendName
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: saveName
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <isBaking>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <bakingProgress>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <clipLength>k__BackingField
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3DC20
		Ram Offset 0x183a3e820
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3DBE0
		Ram Offset 0x183a3e7e0
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3DC60
		Ram Offset 0x183a3e860
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3DBA0
		Ram Offset 0x183a3e7a0
		Virtual Method Slot: 65535

	Method: get_isBaking:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00823EF0
		Ram Offset 0x180824af0
		Virtual Method Slot: 65535

	Method: set_isBaking:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0195F710
		Ram Offset 0x181960310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_bakingProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCD80
		Ram Offset 0x1811dd980
		Virtual Method Slot: 65535

	Method: set_bakingProgress:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03A3DD90
		Ram Offset 0x183a3e990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: GetCharacterRoot:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: OnStartBaking:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

	Method: OnSetLoopFrame:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: OnSetCurves:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 7

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
	Method: OnSetKeyframes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 8

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: lastFrame
			Type: System.Boolean
			Default Value: 
	Method: get_clipLength:
		Accessibility: Family
		Return Type: System.Single
		File Offset 0x00DE2D10
		Ram Offset 0x180de3910
		Virtual Method Slot: 65535

	Method: set_clipLength:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E0F0B0
		Ram Offset 0x180e0fcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: BakeClip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: StartBaking:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: StopBaking:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03A3DCA0
		Ram Offset 0x183a3e8a0
		Virtual Method Slot: 65535
