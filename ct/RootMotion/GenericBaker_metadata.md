Type: RootMotion.GenericBaker:
	Base Class: 
		RootMotion.Baker

	Interfaces:

	Field: markAsLegacy
		Type: System.Boolean
		Offset in Defining Type: 0x70
		Has Default: False

	Field: root
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x78
		Has Default: False

	Field: rootNode
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ignoreList
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: bakePositionList
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: children
		Type: RootMotion.BakerTransform[]
		Offset in Defining Type: 0x98
		Has Default: False

	Field: rootChildIndex
		Type: System.Int32
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x050CF3E0
		Ram Offset 0x1850d05e0
		Virtual Method Slot: 65535

	Method: GetCharacterRoot:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x00C71E60
		Ram Offset 0x180c73060
		Virtual Method Slot: 4

	Method: OnStartBaking:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CFAA0
		Ram Offset 0x1850d0ca0
		Virtual Method Slot: 5

	Method: OnSetLoopFrame:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CFA00
		Ram Offset 0x1850d0c00
		Virtual Method Slot: 6

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: OnSetCurves:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CF8C0
		Ram Offset 0x1850d0ac0
		Virtual Method Slot: 7

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
	Method: OnSetKeyframes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050CF960
		Ram Offset 0x1850d0b60
		Virtual Method Slot: 8

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: lastFrame
			Type: System.Boolean
			Default Value: 
	Method: IsIgnored:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050CF7E0
		Ram Offset 0x1850d09e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
	Method: BakePosition:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x050CF700
		Ram Offset 0x1850d0900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050CFBF0
		Ram Offset 0x1850d0df0
		Virtual Method Slot: 65535
