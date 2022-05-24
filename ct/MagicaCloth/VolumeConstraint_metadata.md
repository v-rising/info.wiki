Type: MagicaCloth.VolumeConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.VolumeConstraint/VolumeData
		MagicaCloth.VolumeConstraint/GroupData
		MagicaCloth.VolumeConstraint/VolumeCalcJob
		MagicaCloth.VolumeConstraint/VolumeSumJob

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.VolumeConstraint/VolumeData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: groupIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int16>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: refDataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: writeBuffer
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.VolumeConstraint/GroupData>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03BFECC0
		Ram Offset 0x183bffec0
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03BFEE40
		Ram Offset 0x183c00040
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03BFE6C0
		Ram Offset 0x183bff8c0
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
			Name: stretchStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: shearStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 4:
			Name: dataArray
			Type: MagicaCloth.VolumeConstraint/VolumeData[]
			Default Value: 
		Parameter 5:
			Name: refDataArray
			Type: MagicaCloth.ReferenceDataIndex[]
			Default Value: 
		Parameter 6:
			Name: writeBufferCount
			Type: System.Int32
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03BFEF10
		Ram Offset 0x183c00110
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03BFEA50
		Ram Offset 0x183bffc50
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
			Name: stretchStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: shearStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: GetIterationCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 7

	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03BFF1A0
		Ram Offset 0x183c003a0
		Virtual Method Slot: 8

		Parameter 0:
			Name: runCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: dtime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: updatePower
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: iteration
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036163E0
		Ram Offset 0x1836175e0
		Virtual Method Slot: 65535
