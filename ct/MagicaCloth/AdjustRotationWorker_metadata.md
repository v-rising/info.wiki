Type: MagicaCloth.AdjustRotationWorker:
	Base Class: 
		MagicaCloth.PhysicsManagerWorker

	Interfaces:

	Nested Types:
		MagicaCloth.AdjustRotationWorker/AdjustRotationData
		MagicaCloth.AdjustRotationWorker/GroupData
		MagicaCloth.AdjustRotationWorker/AdjustRotationJob

	Static Field: AdjustMode_Fixed
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: AdjustMode_XYMove
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: AdjustMode_XZMove
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: AdjustMode_YZMove
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.AdjustRotationWorker/AdjustRotationData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.AdjustRotationWorker/GroupData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: particleMap
		Type: MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C58040
		Ram Offset 0x183c59240
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C584B0
		Ram Offset 0x183c596b0
		Virtual Method Slot: 7

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C57B50
		Ram Offset 0x183c58d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: adjustMode
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: axisRotationPower
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: dataArray
			Type: MagicaCloth.AdjustRotationWorker/AdjustRotationData[]
			Default Value: 
	Method: RemoveGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C58540
		Ram Offset 0x183c59740
		Virtual Method Slot: 6

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C57E40
		Ram Offset 0x183c59040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: adjustMode
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: axisRotationPower
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Warmup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

	Method: PreUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x01A2C5C0
		Ram Offset 0x181a2d7c0
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03C58140
		Ram Offset 0x183c59340
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
