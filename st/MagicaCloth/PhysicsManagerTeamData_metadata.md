Type: MagicaCloth.PhysicsManagerTeamData:
	Base Class: 
		MagicaCloth.PhysicsManagerAccess

	Interfaces:

	Nested Types:
		MagicaCloth.PhysicsManagerTeamData/ForceMode
		MagicaCloth.PhysicsManagerTeamData/TeamData
		MagicaCloth.PhysicsManagerTeamData/WorldInfluence
		MagicaCloth.PhysicsManagerTeamData/PreProcessTeamDataJob
		MagicaCloth.PhysicsManagerTeamData/PostProcessTeamDataJob
		MagicaCloth.PhysicsManagerTeamData/<>c

	Static Field: Flag_Enable
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: Flag_Reset_Position
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 131072

	Static Field: Flag_Reset_WorldInfluence
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 65536

	Static Field: Flag_Pause
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Static Field: Flag_UpdatePhysics
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 128

	Static Field: Flag_Reset_Keep
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 524288

	Static Field: Flag_Collision
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: Flag_IgnoreClampPositionVelocity
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: Flag_FixedNonRotation
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: Flag_Interpolate
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Flag_AfterCollision
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Field: teamDataList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/TeamData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: teamMassList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: teamGravityList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: teamDragList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: teamMaxVelocityList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.CurveParam>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: teamWorldInfluenceList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerTeamData/WorldInfluence>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: colliderList
		Type: MagicaCloth.FixedMultiNativeList`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: teamComponentDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsTeam>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: activeTeamCount
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: normalUpdateCount
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: physicsUpdateCount
		Type: System.Int32
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A76FE0
		Ram Offset 0x181a77be0
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A771C0
		Ram Offset 0x181a77dc0
		Virtual Method Slot: 6

	Method: get_TeamCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7B500
		Ram Offset 0x181a7c100
		Virtual Method Slot: 65535

	Method: get_TeamLength:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7B550
		Ram Offset 0x181a7c150
		Virtual Method Slot: 65535

	Method: get_ActiveTeamCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x007C9630
		Ram Offset 0x1807ca230
		Virtual Method Slot: 65535

	Method: get_ColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7B360
		Ram Offset 0x181a7bf60
		Virtual Method Slot: 65535

	Method: get_NormalUpdateCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x007C9610
		Ram Offset 0x1807ca210
		Virtual Method Slot: 65535

	Method: get_PhysicsUpdateCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x006138E0
		Ram Offset 0x1806144e0
		Virtual Method Slot: 65535

	Method: get_PauseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7B3B0
		Ram Offset 0x181a7bfb0
		Virtual Method Slot: 65535

	Method: CreateTeam:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A76AD0
		Ram Offset 0x181a776d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: MagicaCloth.PhysicsTeam
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A788A0
		Ram Offset 0x181a794a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79990
		Ram Offset 0x181a7a590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A77950
		Ram Offset 0x181a78550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: IsValidData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A778E0
		Ram Offset 0x181a784e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A776C0
		Ram Offset 0x181a782c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79C00
		Ram Offset 0x181a7a800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A777D0
		Ram Offset 0x181a783d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
	Method: SetParticleChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7A530
		Ram Offset 0x181a7b130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: chunk
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: SetFriction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79E00
		Ram Offset 0x181a7aa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: dynamicFriction
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: staticFriction
			Type: System.Single
			Default Value: 
	Method: SetMass:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7A410
		Ram Offset 0x181a7b010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: mass
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: SetGravity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7A1A0
		Ram Offset 0x181a7ada0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: gravity
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: SetGravityDirection:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79FD0
		Ram Offset 0x181a7abd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: dir
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: SetDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79900
		Ram Offset 0x181a7a500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: drag
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: SetMaxVelocity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7A4A0
		Ram Offset 0x181a7b0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxVelocity
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: SetExternalForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79A10
		Ram Offset 0x181a7a610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: massInfluence
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: windInfluence
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: windRandomScale
			Type: System.Single
			Default Value: 
	Method: SetWorldInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7AE20
		Ram Offset 0x181a7ba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxSpeed
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxRotatinSpeed
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: moveInfluence
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 4:
			Name: rotInfluence
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 5:
			Name: resetTeleport
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: teleportDistance
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: teleportRotation
			Type: System.Single
			Default Value: 
		Parameter 8:
			Name: resetStabilizationTime
			Type: System.Single
			Default Value: 
		Parameter 9:
			Name: teleportMode
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
		Parameter 10:
			Name: clampRotation
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 11:
			Name: clampRotatinVelocityLimit
			Type: System.Single
			Default Value: 
	Method: SetWorldInfluence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7B0C0
		Ram Offset 0x181a7bcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxSpeed
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxRotationSpeed
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: moveInfluence
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 4:
			Name: rotInfluence
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: SetAfterTeleport:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79140
		Ram Offset 0x181a79d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: resetTeleport
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: teleportDistance
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: teleportRotation
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: teleportMode
			Type: MagicaCloth.ClothParams/TeleportMode
			Default Value: 
	Method: SetStabilizationTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7A8C0
		Ram Offset 0x181a7b4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: resetStabilizationTime
			Type: System.Single
			Default Value: 
	Method: ResetWorldInfluenceTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A78EA0
		Ram Offset 0x181a79aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
	Method: SetClampRotation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79710
		Ram Offset 0x181a7a310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: clampRotation
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 2:
			Name: velocityLimit
			Type: System.Single
			Default Value: 
	Method: SetSelfCollisionRange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7A6F0
		Ram Offset 0x181a7b2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: range
			Type: System.Single
			Default Value: 
	Method: SetBoneIndex:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79510
		Ram Offset 0x181a7a110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: boneIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: initScale
			Type: UnityEngine.Vector3
			Default Value: 
	Method: AddCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A75C40
		Ram Offset 0x181a76840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: particleIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A78310
		Ram Offset 0x181a78f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: particleIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveCollider:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A785E0
		Ram Offset 0x181a791e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionCollidere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A789C0
		Ram Offset 0x181a795c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetTimeScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7AA80
		Ram Offset 0x181a7b680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: timeScale
			Type: System.Single
			Default Value: 
	Method: GetTimeScale:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A775C0
		Ram Offset 0x181a781c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetBlendRatio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A79340
		Ram Offset 0x181a79f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: blendRatio
			Type: System.Single
			Default Value: 
	Method: GetBlendRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01A774C0
		Ram Offset 0x181a780c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetImpactForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7A230
		Ram Offset 0x181a7ae30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: force
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: mode
			Type: MagicaCloth.PhysicsManagerTeamData/ForceMode
			Default Value: 
	Method: ResetStabilizationTime:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A78C00
		Ram Offset 0x181a79800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: resetStabilizationTime
			Type: System.Single
			Default Value: -1
	Method: SetUpdateMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7AC50
		Ram Offset 0x181a7b850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: updateMode
			Type: MagicaCloth.PhysicsTeam/TeamUpdateMode
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A76810
		Ram Offset 0x181a77410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ChangeParticleUseUnityPhysics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A766D0
		Ram Offset 0x181a772d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pindex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: unityPhysics
			Type: System.Boolean
			Default Value: 
	Method: ChangeBoneFlag:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01A76410
		Ram Offset 0x181a77010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cullingMode
			Type: MagicaCloth.PhysicsTeam/TeamCullingMode
			Default Value: 
		Parameter 2:
			Name: isCalculation
			Type: System.Boolean
			Default Value: 
	Method: EarlyUpdateTeamAlways:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01A772F0
		Ram Offset 0x181a77ef0
		Virtual Method Slot: 65535

	Method: PreUpdateTeamAlways:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01A77B10
		Ram Offset 0x181a78710
		Virtual Method Slot: 65535

	Method: CalcMaxUpdateCount:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x01A75F50
		Ram Offset 0x181a76b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ups
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: deltaTime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: physicsDeltaTime
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: updateDeltaTime
			Type: System.Single
			Default Value: 
	Method: PreUpdateTeamData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01A77F50
		Ram Offset 0x181a78b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deltaTime
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: physicsDeltaTime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: updateDeltaTime
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: ups
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: maxUpdateCount
			Type: System.Int32
			Default Value: 
	Method: PostUpdateTeamData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01A77960
		Ram Offset 0x181a78560
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7B2E0
		Ram Offset 0x181a7bee0
		Virtual Method Slot: 65535
