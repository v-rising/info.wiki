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
		File Offset 0x01C07330
		Ram Offset 0x181c07f30
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C07960
		Ram Offset 0x181c08560
		Virtual Method Slot: 6

	Method: CreateParticle:
		Accessibility: Public
		Return Type: MagicaCloth.ChunkData
		File Offset 0x01C063E0
		Ram Offset 0x181c06fe0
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
		File Offset 0x01C06960
		Ram Offset 0x181c07560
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
		File Offset 0x01C07D20
		Ram Offset 0x181c08920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: SetEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C08320
		Ram Offset 0x181c08f20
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
		File Offset 0x01C08990
		Ram Offset 0x181c09590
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
		File Offset 0x01C088F0
		Ram Offset 0x181c094f0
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
		File Offset 0x01C09640
		Ram Offset 0x181c0a240
		Virtual Method Slot: 65535

	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C096E0
		Ram Offset 0x181c0a2e0
		Virtual Method Slot: 65535

	Method: get_ColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x019F4180
		Ram Offset 0x1819f4d80
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C07C70
		Ram Offset 0x181c08870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetTeamId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C07C10
		Ram Offset 0x181c08810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C082A0
		Ram Offset 0x181c08ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C08170
		Ram Offset 0x181c08d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: MagicaCloth.ChunkData
			Default Value: 
	Method: get_InNextPosList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		File Offset 0x01C096A0
		Ram Offset 0x181c0a2a0
		Virtual Method Slot: 65535

	Method: get_OutNextPosList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		File Offset 0x01C09720
		Ram Offset 0x181c0a320
		Virtual Method Slot: 65535

	Method: SwitchingNextPosList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C08A10
		Ram Offset 0x181c09610
		Virtual Method Slot: 65535

	Method: get_InNextRotList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		File Offset 0x01C096C0
		Ram Offset 0x181c0a2c0
		Virtual Method Slot: 65535

	Method: get_OutNextRotList:
		Accessibility: Public
		Return Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		File Offset 0x01C09740
		Ram Offset 0x181c0a340
		Virtual Method Slot: 65535

	Method: SwitchingNextRotList:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C08A30
		Ram Offset 0x181c09630
		Virtual Method Slot: 65535

	Method: UpdateBoneToParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C08A50
		Ram Offset 0x181c09650
		Virtual Method Slot: 65535

	Method: UpdateResetParticle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C09270
		Ram Offset 0x181c09e70
		Virtual Method Slot: 65535

	Method: UpdateParticleToBone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C08F00
		Ram Offset 0x181c09b00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
