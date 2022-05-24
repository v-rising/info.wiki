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
		File Offset 0x00792F40
		Ram Offset 0x180793b40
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
		File Offset 0x01BF80A0
		Ram Offset 0x181bf8ca0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7EB0
		Ram Offset 0x181bf8ab0
		Virtual Method Slot: 7

	Method: OnEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF79D0
		Ram Offset 0x181bf85d0
		Virtual Method Slot: 8

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF7940
		Ram Offset 0x181bf8540
		Virtual Method Slot: 9

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7900
		Ram Offset 0x181bf8500
		Virtual Method Slot: 10

	Method: Init:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01BF7740
		Ram Offset 0x181bf8340
		Virtual Method Slot: 65535

	Method: OnUpdateStatus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7A20
		Ram Offset 0x181bf8620
		Virtual Method Slot: 65535

	Method: VerifyData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x007C5FE0
		Ram Offset 0x1807c6be0
		Virtual Method Slot: 11

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 12

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7980
		Ram Offset 0x181bf8580
		Virtual Method Slot: 13

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 14

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF78F0
		Ram Offset 0x181bf84f0
		Virtual Method Slot: 15

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7A10
		Ram Offset 0x181bf8610
		Virtual Method Slot: 16

	Method: EnableParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7250
		Ram Offset 0x181bf7e50
		Virtual Method Slot: 65535

	Method: DisableParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF6F10
		Ram Offset 0x181bf7b10
		Virtual Method Slot: 65535

	Method: EnableTeamParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7560
		Ram Offset 0x181bf8160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: DisableTeamParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7070
		Ram Offset 0x181bf7c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ReserveDataUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7E00
		Ram Offset 0x181bf8a00
		Virtual Method Slot: 65535

	Method: DataUpdate:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 17

	Method: CreateParticle:
		Accessibility: Family
		Return Type: MagicaCloth.ChunkData
		File Offset 0x01BF6C60
		Ram Offset 0x181bf7860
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
		File Offset 0x01BF7D00
		Ram Offset 0x181bf8900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: RemoveParticle:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7A70
		Ram Offset 0x181bf8670
		Virtual Method Slot: 65535

	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x01BF7FE0
		Ram Offset 0x181bf8be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x01BF7EC0
		Ram Offset 0x181bf8ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x01BF7F30
		Ram Offset 0x181bf8b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01BF7FF0
		Ram Offset 0x181bf8bf0
		Virtual Method Slot: 65535

	Method: <Init>b__11_0:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 65535
