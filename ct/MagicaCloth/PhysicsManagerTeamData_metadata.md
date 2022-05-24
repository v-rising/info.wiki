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
		File Offset 0x03607960
		Ram Offset 0x183608b60
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03607B40
		Ram Offset 0x183608d40
		Virtual Method Slot: 6

	Method: get_TeamCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0360BE80
		Ram Offset 0x18360d080
		Virtual Method Slot: 65535

	Method: get_TeamLength:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0360BED0
		Ram Offset 0x18360d0d0
		Virtual Method Slot: 65535

	Method: get_ActiveTeamCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C81F80
		Ram Offset 0x180c83180
		Virtual Method Slot: 65535

	Method: get_ColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0360BCE0
		Ram Offset 0x18360cee0
		Virtual Method Slot: 65535

	Method: get_NormalUpdateCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C88AF0
		Ram Offset 0x180c89cf0
		Virtual Method Slot: 65535

	Method: get_PhysicsUpdateCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C88AD0
		Ram Offset 0x180c89cd0
		Virtual Method Slot: 65535

	Method: get_PauseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0360BD30
		Ram Offset 0x18360cf30
		Virtual Method Slot: 65535

	Method: CreateTeam:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03607450
		Ram Offset 0x183608650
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
		File Offset 0x03609220
		Ram Offset 0x18360a420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360A310
		Ram Offset 0x18360b510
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
		File Offset 0x036082D0
		Ram Offset 0x1836094d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: IsValidData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03608260
		Ram Offset 0x183609460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03608040
		Ram Offset 0x183609240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360A580
		Ram Offset 0x18360b780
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
		File Offset 0x03608150
		Ram Offset 0x183609350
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
		File Offset 0x0360AEB0
		Ram Offset 0x18360c0b0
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
		File Offset 0x0360A780
		Ram Offset 0x18360b980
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
		File Offset 0x0360AD90
		Ram Offset 0x18360bf90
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
		File Offset 0x0360AB20
		Ram Offset 0x18360bd20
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
		File Offset 0x0360A950
		Ram Offset 0x18360bb50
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
		File Offset 0x0360A280
		Ram Offset 0x18360b480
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
		File Offset 0x0360AE20
		Ram Offset 0x18360c020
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
		File Offset 0x0360A390
		Ram Offset 0x18360b590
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
		File Offset 0x0360B7A0
		Ram Offset 0x18360c9a0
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
		File Offset 0x0360BA40
		Ram Offset 0x18360cc40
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
		File Offset 0x03609AC0
		Ram Offset 0x18360acc0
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
		File Offset 0x0360B240
		Ram Offset 0x18360c440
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
		File Offset 0x03609820
		Ram Offset 0x18360aa20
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
		File Offset 0x0360A090
		Ram Offset 0x18360b290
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
		File Offset 0x0360B070
		Ram Offset 0x18360c270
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
		File Offset 0x03609E90
		Ram Offset 0x18360b090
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
		File Offset 0x036065C0
		Ram Offset 0x1836077c0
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
		File Offset 0x03608C90
		Ram Offset 0x183609e90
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
		File Offset 0x03608F60
		Ram Offset 0x18360a160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionCollidere:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03609340
		Ram Offset 0x18360a540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetTimeScale:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360B400
		Ram Offset 0x18360c600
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
		File Offset 0x03607F40
		Ram Offset 0x183609140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetBlendRatio:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03609CC0
		Ram Offset 0x18360aec0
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
		File Offset 0x03607E40
		Ram Offset 0x183609040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: SetImpactForce:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360ABB0
		Ram Offset 0x18360bdb0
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
		File Offset 0x03609580
		Ram Offset 0x18360a780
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
		File Offset 0x0360B5D0
		Ram Offset 0x18360c7d0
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
		File Offset 0x03607190
		Ram Offset 0x183608390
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
		File Offset 0x03607050
		Ram Offset 0x183608250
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
		File Offset 0x03606D90
		Ram Offset 0x183607f90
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
		File Offset 0x03607C70
		Ram Offset 0x183608e70
		Virtual Method Slot: 65535

	Method: PreUpdateTeamAlways:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03608490
		Ram Offset 0x183609690
		Virtual Method Slot: 65535

	Method: CalcMaxUpdateCount:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x036068D0
		Ram Offset 0x183607ad0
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
		File Offset 0x036088D0
		Ram Offset 0x183609ad0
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
		File Offset 0x036082E0
		Ram Offset 0x1836094e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0360BC60
		Ram Offset 0x18360ce60
		Virtual Method Slot: 65535
