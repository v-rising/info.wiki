Type: MagicaCloth.PhysicsManagerParticleData:
	Base Class: 
		MagicaCloth.PhysicsManagerAccess

	Interfaces:

	Nested Types:
		MagicaCloth.PhysicsManagerParticleData/ParticleFlag
		MagicaCloth.PhysicsManagerParticleData/CopyBoneToParticleJob
		MagicaCloth.PhysicsManagerParticleData/ResetParticleJob
		MagicaCloth.PhysicsManagerParticleData/CopyParticleToBoneJob

	Static Field: Flag_Enable
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: Flag_Reset_Position
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 33554432

	Static Field: Flag_Step_Update
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16777216

	Static Field: Flag_Transform_Parent
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1048576

	Static Field: Flag_Transform_UnityPhysics
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 524288

	Static Field: Flag_Transform_Restore
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 262144

	Static Field: Flag_Transform_Write
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 131072

	Static Field: Flag_Transform_Read_Scl
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 65536

	Static Field: Flag_Transform_Read_Local
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32768

	Static Field: Flag_Transform_Read_Base
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16384

	Static Field: Flag_Transform_Read_Rot
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8192

	Static Field: Flag_TriangleRotation
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1024

	Static Field: Flag_Box
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 512

	Static Field: Flag_CapsuleZ
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Static Field: Flag_CapsuleY
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 128

	Static Field: Flag_CapsuleX
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: Flag_Plane
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: Flag_Collider
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: Flag_Hold
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: Flag_Kinematic
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: Flag_Transform_Read_Pos
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4096

	Field: flagList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PhysicsManagerParticleData/ParticleFlag>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: teamIdList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: posList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: rotList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: oldPosList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: oldRotList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: oldSlowPosList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: localPosList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: basePosList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: baseRotList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: depthList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Single>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: radiusList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: restoreTransformIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: transformIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: frictionList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Single>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: staticFrictionList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Single>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: velocityList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: collisionLinkIdList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: collisionNormalList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: nextPos0List
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: nextPos1List
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: nextPosSwitch
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: nextRot0List
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: nextRot1List
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: nextRotSwitch
		Type: System.Int32
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: colliderCount
		Type: System.Int32
		Offset in Defining Type: 0xDC
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D4F90
		Ram Offset 0x1836d6190
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D55C0
		Ram Offset 0x1836d67c0
		Virtual Method Slot: 6

	Method: CreateParticle:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x036D4040
		Ram Offset 0x1836d5240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: team
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: wpos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: wrot
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 4:
			Name: depth
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: radius
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: targetLocalPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: CreateParticle:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x036D45C0
		Ram Offset 0x1836d57c0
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
	Method: RemoveParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D5980
		Ram Offset 0x1836d6b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D5F80
		Ram Offset 0x1836d7180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: MagicaCloth.ChunkData
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: funcTarget
			Type: System.Func`2<System.Int32, UnityEngine.Transform>
			Default Value: 
		Parameter 3:
			Name: funcLpos
			Type: System.Func`2<System.Int32, Unity.Mathematics.float3>
			Default Value: 
		Parameter 4:
			Name: funcLrot
			Type: System.Func`2<System.Int32, Unity.Mathematics.quaternion>
			Default Value: 
	Method: SetRadius:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D65F0
		Ram Offset 0x1836d77f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: radius
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: SetLocalPos:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D6550
		Ram Offset 0x1836d7750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: lpos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D72A0
		Ram Offset 0x1836d84a0
		Virtual Method Slot: 65535

	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D7340
		Ram Offset 0x1836d8540
		Virtual Method Slot: 65535

	Method: get_ColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C87950
		Ram Offset 0x180c88b50
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D58D0
		Ram Offset 0x1836d6ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetTeamId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D5870
		Ram Offset 0x1836d6a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D5F00
		Ram Offset 0x1836d7100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D5DD0
		Ram Offset 0x1836d6fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: get_InNextPosList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		File Offset 0x036D7300
		Ram Offset 0x1836d8500
		Virtual Method Slot: 65535

	Method: get_OutNextPosList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		File Offset 0x036D7380
		Ram Offset 0x1836d8580
		Virtual Method Slot: 65535

	Method: SwitchingNextPosList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D6670
		Ram Offset 0x1836d7870
		Virtual Method Slot: 65535

	Method: get_InNextRotList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		File Offset 0x036D7320
		Ram Offset 0x1836d8520
		Virtual Method Slot: 65535

	Method: get_OutNextRotList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		File Offset 0x036D73A0
		Ram Offset 0x1836d85a0
		Virtual Method Slot: 65535

	Method: SwitchingNextRotList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D6690
		Ram Offset 0x1836d7890
		Virtual Method Slot: 65535

	Method: UpdateBoneToParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D66B0
		Ram Offset 0x1836d78b0
		Virtual Method Slot: 65535

	Method: UpdateResetParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D6ED0
		Ram Offset 0x1836d80d0
		Virtual Method Slot: 65535

	Method: UpdateParticleToBone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D6B60
		Ram Offset 0x1836d7d60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
