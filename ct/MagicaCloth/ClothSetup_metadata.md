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
		File Offset 0x03B09770
		Ram Offset 0x183b0a970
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
		File Offset 0x03B095E0
		Ram Offset 0x183b0a7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
	Method: ClothActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B09480
		Ram Offset 0x183b0a680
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
		File Offset 0x03B09670
		Ram Offset 0x183b0a870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0B930
		Ram Offset 0x183b0cb30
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
		File Offset 0x03B09410
		Ram Offset 0x183b0a610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: get_DistanceBlendRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02644340
		Ram Offset 0x182645540
		Virtual Method Slot: 65535

	Method: set_DistanceBlendRatio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x026E06B0
		Ram Offset 0x1826e18b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: ChangeData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B08730
		Ram Offset 0x183b09930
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
		File Offset 0x03B0BA10
		Ram Offset 0x183b0cc10
		Virtual Method Slot: 65535
