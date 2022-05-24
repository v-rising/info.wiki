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
		File Offset 0x039ABC80
		Ram Offset 0x1839ac880
		Virtual Method Slot: 65535

	Method: GetCharacterRoot:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x007E8060
		Ram Offset 0x1807e8c60
		Virtual Method Slot: 4

	Method: OnStartBaking:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AC340
		Ram Offset 0x1839acf40
		Virtual Method Slot: 5

	Method: OnSetLoopFrame:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AC2A0
		Ram Offset 0x1839acea0
		Virtual Method Slot: 6

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
	Method: OnSetCurves:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AC160
		Ram Offset 0x1839acd60
		Virtual Method Slot: 7

		Parameter 0:
			Name: clip
			Type: UnityEngine.AnimationClip
			Default Value: 
	Method: OnSetKeyframes:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039AC200
		Ram Offset 0x1839ace00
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
		File Offset 0x039AC080
		Ram Offset 0x1839acc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
	Method: BakePosition:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x039ABFA0
		Ram Offset 0x1839acba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039AC490
		Ram Offset 0x1839ad090
		Virtual Method Slot: 65535
