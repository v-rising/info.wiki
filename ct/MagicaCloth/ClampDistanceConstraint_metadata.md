Type: MagicaCloth.ClampDistanceConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.ClampDistanceConstraint/ClampDistanceData
		MagicaCloth.ClampDistanceConstraint/GroupData
		MagicaCloth.ClampDistanceConstraint/ClampDistanceJob

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistanceConstraint/ClampDistanceData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: refDataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistanceConstraint/GroupData>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5FFC0
		Ram Offset 0x183c611c0
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C600C0
		Ram Offset 0x183c612c0
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C5FB20
		Ram Offset 0x183c60d20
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
			Name: minRatio
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxRatio
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: dataArray
			Type: MagicaCloth.ClampDistanceConstraint/ClampDistanceData[]
			Default Value: 
		Parameter 6:
			Name: refDataArray
			Type: MagicaCloth.ReferenceDataIndex[]
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C60150
		Ram Offset 0x183c61350
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5FDB0
		Ram Offset 0x183c60fb0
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
			Name: minRatio
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: maxRatio
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03C60360
		Ram Offset 0x183c61560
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
