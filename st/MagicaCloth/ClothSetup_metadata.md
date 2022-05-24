Type: MagicaCloth.ClothSetup:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaCloth.ClothSetup/<>c__DisplayClass2_0

	Field: teamBoneIndex
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: distanceBlendRatio
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Method: ClothInit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9CED0
		Ram Offset 0x181f9dad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
		Parameter 1:
			Name: meshData
			Type: MagicaCloth.MeshData
			Default Value: 
		Parameter 2:
			Name: clothData
			Type: MagicaCloth.ClothData
			Default Value: 
		Parameter 3:
			Name: param
			Type: MagicaCloth.ClothParams
			Default Value: 
		Parameter 4:
			Name: funcUserFlag
			Type: System.Func`2<System.Int32, System.UInt32>
			Default Value: 
	Method: ClothDispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9CD40
		Ram Offset 0x181f9d940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
	Method: ClothActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9CBE0
		Ram Offset 0x181f9d7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
		Parameter 1:
			Name: param
			Type: MagicaCloth.ClothParams
			Default Value: 
		Parameter 2:
			Name: clothData
			Type: MagicaCloth.ClothData
			Default Value: 
	Method: ClothInactive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9CDD0
		Ram Offset 0x181f9d9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9F090
		Ram Offset 0x181f9fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
		Parameter 1:
			Name: param
			Type: MagicaCloth.ClothParams
			Default Value: 
		Parameter 2:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9CB70
		Ram Offset 0x181f9d770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: get_DistanceBlendRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0A210
		Ram Offset 0x180e0ae10
		Virtual Method Slot: 65535

	Method: set_DistanceBlendRatio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9F190
		Ram Offset 0x181f9fd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: ChangeData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9BE90
		Ram Offset 0x181f9ca90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
		Parameter 1:
			Name: param
			Type: MagicaCloth.ClothParams
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9F170
		Ram Offset 0x181f9fd70
		Virtual Method Slot: 65535
