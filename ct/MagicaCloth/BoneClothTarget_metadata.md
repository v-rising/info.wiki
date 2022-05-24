Type: MagicaCloth.BoneClothTarget:
	Base Class: 
		System.Object

	Interfaces:
		MagicaCloth.IDataHash
		MagicaCloth.IBoneReplace

	Nested Types:
		MagicaCloth.BoneClothTarget/ConnectionMode

	Field: rootList
		Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: connection
		Type: MagicaCloth.BoneClothTarget/ConnectionMode
		Offset in Defining Type: 0x18
		Has Default: False

	Field: sameSurfaceAngle
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: parentIndexList
		Type: System.Int32[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C5D6E0
		Ram Offset 0x183c5e8e0
		Virtual Method Slot: 4

	Method: get_RootCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C5DB30
		Ram Offset 0x183c5ed30
		Virtual Method Slot: 65535

	Method: GetRoot:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x03C5D780
		Ram Offset 0x183c5e980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetRootIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C5D720
		Ram Offset 0x183c5e920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D900
		Ram Offset 0x183c5eb00
		Virtual Method Slot: 5

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: AddParentTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D1B0
		Ram Offset 0x183c5e3b0
		Virtual Method Slot: 65535

	Method: RemoveParentTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D800
		Ram Offset 0x183c5ea00
		Virtual Method Slot: 65535

	Method: ResetFuturePredictionParentTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D9E0
		Ram Offset 0x183c5ebe0
		Virtual Method Slot: 65535

	Method: ChangeUnityPhysicsCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D600
		Ram Offset 0x183c5e800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: get_Connection:
		Accessibility: Public
		Return Type: MagicaCloth.BoneClothTarget/ConnectionMode
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: get_SameSurfaceAngle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x028E73C0
		Ram Offset 0x1828e85c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5DAB0
		Ram Offset 0x183c5ecb0
		Virtual Method Slot: 65535
