Type: MagicaCloth.TriangleBendConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.TriangleBendConstraint/TriangleBendData
		MagicaCloth.TriangleBendConstraint/TriangleBendGroupData
		MagicaCloth.TriangleBendConstraint/TriangleBendCalcJob
		MagicaCloth.TriangleBendConstraint/TriangleBendSumJob

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleBendConstraint/TriangleBendData>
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
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleBendConstraint/TriangleBendGroupData>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361CAD0
		Ram Offset 0x18361dcd0
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361CC50
		Ram Offset 0x18361de50
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0361C510
		Ram Offset 0x18361d710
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
			Name: stiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: dataArray
			Type: MagicaCloth.TriangleBendConstraint/TriangleBendData[]
			Default Value: 
		Parameter 4:
			Name: refDataArray
			Type: MagicaCloth.ReferenceDataIndex[]
			Default Value: 
		Parameter 5:
			Name: writeBufferCount
			Type: System.Int32
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361CD20
		Ram Offset 0x18361df20
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0361C880
		Ram Offset 0x18361da80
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
			Name: stiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x0361CFB0
		Ram Offset 0x18361e1b0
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
