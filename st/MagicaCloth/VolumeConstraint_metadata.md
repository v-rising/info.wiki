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
		File Offset 0x0208BE10
		Ram Offset 0x18208ca10
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0208BF90
		Ram Offset 0x18208cb90
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0208B810
		Ram Offset 0x18208c410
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
		File Offset 0x0208C060
		Ram Offset 0x18208cc60
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0208BBA0
		Ram Offset 0x18208c7a0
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
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 7

	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x0208C2F0
		Ram Offset 0x18208cef0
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
		File Offset 0x01A85AC0
		Ram Offset 0x181a866c0
		Virtual Method Slot: 65535
