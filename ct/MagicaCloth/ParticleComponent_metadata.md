Type: MagicaCloth.ParticleComponent:
	Base Class: 
		MagicaCloth.BaseComponent

	Interfaces:
		MagicaCloth.IDataHash

	Field: particleDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.ChunkData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: status
		Type: MagicaCloth.RuntimeStatus
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_Status:
		Accessibility: Public
		Return Type: MagicaCloth.RuntimeStatus
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: get_CenterParticleIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C5D40
		Ram Offset 0x1836c6f40
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C5B50
		Ram Offset 0x1836c6d50
		Virtual Method Slot: 7

	Method: OnEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C5670
		Ram Offset 0x1836c6870
		Virtual Method Slot: 8

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C55E0
		Ram Offset 0x1836c67e0
		Virtual Method Slot: 9

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C55A0
		Ram Offset 0x1836c67a0
		Virtual Method Slot: 10

	Method: Init:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036C53E0
		Ram Offset 0x1836c65e0
		Virtual Method Slot: 65535

	Method: OnUpdateStatus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C56C0
		Ram Offset 0x1836c68c0
		Virtual Method Slot: 65535

	Method: VerifyData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 11

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 12

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C5620
		Ram Offset 0x1836c6820
		Virtual Method Slot: 13

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C5590
		Ram Offset 0x1836c6790
		Virtual Method Slot: 15

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C56B0
		Ram Offset 0x1836c68b0
		Virtual Method Slot: 16

	Method: EnableParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C4EF0
		Ram Offset 0x1836c60f0
		Virtual Method Slot: 65535

	Method: DisableParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C4BB0
		Ram Offset 0x1836c5db0
		Virtual Method Slot: 65535

	Method: EnableTeamParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C5200
		Ram Offset 0x1836c6400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: DisableTeamParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C4D10
		Ram Offset 0x1836c5f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ReserveDataUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C5AA0
		Ram Offset 0x1836c6ca0
		Virtual Method Slot: 65535

	Method: DataUpdate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 17

	Method: CreateParticle:
		Accessibility: Family
		Return Type: MagicaCloth.ChunkData
		File Offset 0x036C4900
		Ram Offset 0x1836c5b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: depth
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: radius
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: localPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: RemoveTeamParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C59A0
		Ram Offset 0x1836c6ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: RemoveParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C5710
		Ram Offset 0x1836c6910
		Virtual Method Slot: 65535

	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x036C5C80
		Ram Offset 0x1836c6e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x036C5B60
		Ram Offset 0x1836c6d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x036C5BD0
		Ram Offset 0x1836c6dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036C5C90
		Ram Offset 0x1836c6e90
		Virtual Method Slot: 65535

	Method: <Init>b__11_0:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 65535
