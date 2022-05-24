Type: MagicaCloth.PhysicsManagerBoneData:
	Base Class: 
		MagicaCloth.PhysicsManagerAccess

	Interfaces:

	Nested Types:
		MagicaCloth.PhysicsManagerBoneData/RestoreBoneJob
		MagicaCloth.PhysicsManagerBoneData/ReadBoneJob0
		MagicaCloth.PhysicsManagerBoneData/ReadBoneJob1
		MagicaCloth.PhysicsManagerBoneData/ConvertWorldToLocalJob
		MagicaCloth.PhysicsManagerBoneData/WriteBontToTransformJob2
		MagicaCloth.PhysicsManagerBoneData/CopyBoneJob0
		MagicaCloth.PhysicsManagerBoneData/CopyBoneJob1
		MagicaCloth.PhysicsManagerBoneData/CopyBoneJob2

	Static Field: Flag_Reset
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: Flag_Restore
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: Flag_Write
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Field: boneList
		Type: MagicaCloth.FixedTransformAccessArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: boneFlagList
		Type: MagicaCloth.FixedNativeList`1<System.Byte>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: bonePosList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: boneRotList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: boneSclList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: boneParentIndexList
		Type: MagicaCloth.FixedNativeList`1<System.Int32>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: basePosList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: baseRotList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: boneUnityPhysicsList
		Type: MagicaCloth.FixedNativeList`1<System.Int16>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: futurePosList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: futureRotList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: restoreBoneList
		Type: MagicaCloth.FixedTransformAccessArray
		Offset in Defining Type: 0x70
		Has Default: False

	Field: restoreBoneLocalPosList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: restoreBoneLocalRotList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: restoreBoneIndexList
		Type: MagicaCloth.FixedNativeList`1<System.Int32>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: writeBoneList
		Type: MagicaCloth.FixedTransformAccessArray
		Offset in Defining Type: 0x90
		Has Default: False

	Field: writeBoneIndexList
		Type: MagicaCloth.FixedNativeList`1<System.Int32>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: writeBoneParticleIndexMap
		Type: MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: boneToWriteIndexDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: writeBonePosList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: writeBoneRotList
		Type: MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <hasBoneChanged>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <SamplerReadBoneScale>k__BackingField
		Type: UnityEngine.Profiling.CustomSampler
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: get_hasBoneChanged:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FEB0A0
		Ram Offset 0x180fec2a0
		Virtual Method Slot: 65535

	Method: set_hasBoneChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036C92A0
		Ram Offset 0x1836ca4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SamplerReadBoneScale:
		Accessibility: Private
		Return Type: UnityEngine.Profiling.CustomSampler
		File Offset 0x00C87A20
		Ram Offset 0x180c88c20
		Virtual Method Slot: 65535

	Method: set_SamplerReadBoneScale:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C87760
		Ram Offset 0x180c88960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Profiling.CustomSampler
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C7B40
		Ram Offset 0x1836c8d40
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C8000
		Ram Offset 0x1836c9200
		Virtual Method Slot: 6

	Method: AddRestoreBone:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C7330
		Ram Offset 0x1836c8530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: lpos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: lrot
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 3:
			Name: boneIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveRestoreBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C8C10
		Ram Offset 0x1836c9e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: restoreBoneIndex
			Type: System.Int32
			Default Value: 
	Method: get_RestoreBoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C9250
		Ram Offset 0x1836ca450
		Virtual Method Slot: 65535

	Method: AddBone:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C6D10
		Ram Offset 0x1836c7f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: pindex
			Type: System.Int32
			Default Value: -1
		Parameter 2:
			Name: addParent
			Type: System.Boolean
			Default Value: False
	Method: RemoveBone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036C88E0
		Ram Offset 0x1836c9ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: pindex
			Type: System.Int32
			Default Value: -1
	Method: ChangeUnityPhysicsCount:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C7470
		Ram Offset 0x1836c8670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ResetFuturePrediction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C8EE0
		Ram Offset 0x1836ca0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneIndex
			Type: System.Int32
			Default Value: 
	Method: get_ReadBoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C9230
		Ram Offset 0x1836ca430
		Virtual Method Slot: 65535

	Method: get_WriteBoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C9270
		Ram Offset 0x1836ca470
		Virtual Method Slot: 65535

	Method: ResetBoneFromTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C8CE0
		Ram Offset 0x1836c9ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fixedUpdate
			Type: System.Boolean
			Default Value: 
	Method: ReadBoneFromTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C8260
		Ram Offset 0x1836c9460
		Virtual Method Slot: 65535

	Method: ReadBoneScaleFromTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C8770
		Ram Offset 0x1836c9970
		Virtual Method Slot: 65535

	Method: ConvertWorldToLocal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C7570
		Ram Offset 0x1836c8770
		Virtual Method Slot: 65535

	Method: WriteBoneToTransform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C8F60
		Ram Offset 0x1836ca160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: CopyBoneBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C77F0
		Ram Offset 0x1836c89f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C91B0
		Ram Offset 0x1836ca3b0
		Virtual Method Slot: 65535
