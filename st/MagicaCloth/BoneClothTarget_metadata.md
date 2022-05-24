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
		File Offset 0x02094FF0
		Ram Offset 0x182095bf0
		Virtual Method Slot: 4

	Method: get_RootCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02095440
		Ram Offset 0x182096040
		Virtual Method Slot: 65535

	Method: GetRoot:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x02095090
		Ram Offset 0x182095c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetRootIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02095030
		Ram Offset 0x182095c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02095210
		Ram Offset 0x182095e10
		Virtual Method Slot: 5

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: AddParentTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02094AC0
		Ram Offset 0x1820956c0
		Virtual Method Slot: 65535

	Method: RemoveParentTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02095110
		Ram Offset 0x182095d10
		Virtual Method Slot: 65535

	Method: ResetFuturePredictionParentTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020952F0
		Ram Offset 0x182095ef0
		Virtual Method Slot: 65535

	Method: ChangeUnityPhysicsCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02094F10
		Ram Offset 0x182095b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: get_Connection:
		Accessibility: Public
		Return Type: MagicaCloth.BoneClothTarget/ConnectionMode
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: get_SameSurfaceAngle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A05FE0
		Ram Offset 0x181a06be0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020953C0
		Ram Offset 0x182095fc0
		Virtual Method Slot: 65535
