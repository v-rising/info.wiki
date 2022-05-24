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
		File Offset 0x0360D230
		Ram Offset 0x18360e430
		Virtual Method Slot: 18

	Method: get_TeamId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76AC0
		Ram Offset 0x180c77cc0
		Virtual Method Slot: 65535

	Method: get_TeamData:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsTeamData
		File Offset 0x00C71E10
		Ram Offset 0x180c73010
		Virtual Method Slot: 65535

	Method: get_ParticleChunk:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x00DCCB40
		Ram Offset 0x180dcdd40
		Virtual Method Slot: 65535

	Method: set_InfluenceTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C829D0
		Ram Offset 0x180c83bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_InfluenceTarget:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x00C71F30
		Ram Offset 0x180c73130
		Virtual Method Slot: 65535

	Method: get_UserBlendWeight:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0360D9B0
		Ram Offset 0x18360ebb0
		Virtual Method Slot: 65535

	Method: set_UserBlendWeight:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360D9C0
		Ram Offset 0x18360ebc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: get_UpdateMode:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
		File Offset 0x00C94700
		Ram Offset 0x180c95900
		Virtual Method Slot: 65535

	Method: set_UpdateMode:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C94960
		Ram Offset 0x180c95b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
			Default Value: 
	Method: get_CullingMode:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsTeam/TeamCullingMode
		File Offset 0x00C74630
		Ram Offset 0x180c75830
		Virtual Method Slot: 65535

	Method: set_CullingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C937D0
		Ram Offset 0x180c949d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.PhysicsTeam/TeamCullingMode
			Default Value: 
	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0360D770
		Ram Offset 0x18360e970
		Virtual Method Slot: 23

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0360D540
		Ram Offset 0x18360e740
		Virtual Method Slot: 24

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 25

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0360D480
		Ram Offset 0x18360e680
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0360D6E0
		Ram Offset 0x18360e8e0
		Virtual Method Slot: 27

	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0360D280
		Ram Offset 0x18360e480
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0360D400
		Ram Offset 0x18360e600
		Virtual Method Slot: 65535

	Method: CreateParticle:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x0360CFB0
		Ram Offset 0x18360e1b0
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
		File Offset 0x0360D7F0
		Ram Offset 0x18360e9f0
		Virtual Method Slot: 65535

	Method: EnableParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360D180
		Ram Offset 0x18360e380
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
		File Offset 0x0360D0B0
		Ram Offset 0x18360e2b0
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
		File Offset 0x0360D870
		Ram Offset 0x18360ea70
		Virtual Method Slot: 37

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0360D880
		Ram Offset 0x18360ea80
		Virtual Method Slot: 65535
