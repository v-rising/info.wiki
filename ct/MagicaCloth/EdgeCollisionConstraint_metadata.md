Type: MagicaCloth.EdgeCollisionConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData
		MagicaCloth.EdgeCollisionConstraint/GroupData
		MagicaCloth.EdgeCollisionConstraint/EdgeCollisionCalcJob
		MagicaCloth.EdgeCollisionConstraint/EdgeCollisionSumJob

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData>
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
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.EdgeCollisionConstraint/GroupData>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B10CB0
		Ram Offset 0x183b11eb0
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B10E30
		Ram Offset 0x183b12030
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B10770
		Ram Offset 0x183b11970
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
			Name: edgeRadius
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: dataArray
			Type: MagicaCloth.EdgeCollisionConstraint/EdgeCollisionData[]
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
		File Offset 0x03B10F00
		Ram Offset 0x183b12100
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B10AB0
		Ram Offset 0x183b11cb0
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
			Name: edgeRadius
			Type: System.Single
			Default Value: 
	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03B11190
		Ram Offset 0x183b12390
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
