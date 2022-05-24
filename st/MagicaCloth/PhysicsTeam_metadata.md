Type: MagicaCloth.PhysicsTeam:
	Base Class: 
		MagicaCloth.CoreComponent

	Interfaces:

	Nested Types:
		MagicaCloth.PhysicsTeam/TeamUpdateMode
		MagicaCloth.PhysicsTeam/TeamCullingMode

	Field: teamData
		Type: MagicaCloth.PhysicsTeamData
		Offset in Defining Type: 0x38
		Has Default: False

	Field: userBlendWeight
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: updateMode
		Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
		Offset in Defining Type: 0x44
		Has Default: False

	Field: cullingMode
		Type: MagicaCloth.PhysicsTeam/TeamCullingMode
		Offset in Defining Type: 0x48
		Has Default: False

	Field: teamId
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: particleChunk
		Type: MagicaCloth.ChunkData
		Offset in Defining Type: 0x50
		Has Default: False

	Field: influenceTarget
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x60
		Has Default: False

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7C8B0
		Ram Offset 0x181a7d4b0
		Virtual Method Slot: 18

	Method: get_TeamId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DE2C60
		Ram Offset 0x180de3860
		Virtual Method Slot: 65535

	Method: get_TeamData:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsTeamData
		File Offset 0x0077D9D0
		Ram Offset 0x18077e5d0
		Virtual Method Slot: 65535

	Method: get_ParticleChunk:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x01A7D030
		Ram Offset 0x181a7dc30
		Virtual Method Slot: 65535

	Method: set_InfluenceTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0087E8B0
		Ram Offset 0x18087f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_InfluenceTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: get_UserBlendWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A7D040
		Ram Offset 0x181a7dc40
		Virtual Method Slot: 65535

	Method: set_UserBlendWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7D050
		Ram Offset 0x181a7dc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_UpdateMode:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
		File Offset 0x01A00E60
		Ram Offset 0x181a01a60
		Virtual Method Slot: 65535

	Method: set_UpdateMode:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A010A0
		Ram Offset 0x181a01ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
			Default Value: 
	Method: get_CullingMode:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsTeam/TeamCullingMode
		File Offset 0x006138D0
		Ram Offset 0x1806144d0
		Virtual Method Slot: 65535

	Method: set_CullingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019FFF60
		Ram Offset 0x181a00b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PhysicsTeam/TeamCullingMode
			Default Value: 
	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A7CDF0
		Ram Offset 0x181a7d9f0
		Virtual Method Slot: 23

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A7CBC0
		Ram Offset 0x181a7d7c0
		Virtual Method Slot: 24

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 25

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A7CB00
		Ram Offset 0x181a7d700
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A7CD60
		Ram Offset 0x181a7d960
		Virtual Method Slot: 27

	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A7C900
		Ram Offset 0x181a7d500
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A7CA80
		Ram Offset 0x181a7d680
		Virtual Method Slot: 65535

	Method: CreateParticle:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x01A7C630
		Ram Offset 0x181a7d230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: funcFlag
			Type: System.Func`2<System.Int32, System.UInt32>
			Default Value: 
		Parameter 3:
			Name: funcWpos
			Type: System.Func`2<System.Int32, Unity.Mathematics.float3>
			Default Value: 
		Parameter 4:
			Name: funcWrot
			Type: System.Func`2<System.Int32, Unity.Mathematics.quaternion>
			Default Value: 
		Parameter 5:
			Name: funcDepth
			Type: System.Func`2<System.Int32, System.Single>
			Default Value: 
		Parameter 6:
			Name: funcRadius
			Type: System.Func`2<System.Int32, Unity.Mathematics.float3>
			Default Value: 
		Parameter 7:
			Name: funcTargetLocalPos
			Type: System.Func`2<System.Int32, Unity.Mathematics.float3>
			Default Value: 
	Method: RemoveAllParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7CE70
		Ram Offset 0x181a7da70
		Virtual Method Slot: 65535

	Method: EnableParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7C800
		Ram Offset 0x181a7d400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: funcTarget
			Type: System.Func`2<System.Int32, UnityEngine.Transform>
			Default Value: 
		Parameter 1:
			Name: funcLpos
			Type: System.Func`2<System.Int32, Unity.Mathematics.float3>
			Default Value: 
		Parameter 2:
			Name: funcLrot
			Type: System.Func`2<System.Int32, Unity.Mathematics.quaternion>
			Default Value: 
	Method: DisableParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7C730
		Ram Offset 0x181a7d330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: funcTarget
			Type: System.Func`2<System.Int32, UnityEngine.Transform>
			Default Value: 
		Parameter 1:
			Name: funcLpos
			Type: System.Func`2<System.Int32, Unity.Mathematics.float3>
			Default Value: 
		Parameter 2:
			Name: funcLrot
			Type: System.Func`2<System.Int32, Unity.Mathematics.quaternion>
			Default Value: 
	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01A7CEF0
		Ram Offset 0x181a7daf0
		Virtual Method Slot: 37

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A7CF00
		Ram Offset 0x181a7db00
		Virtual Method Slot: 65535
