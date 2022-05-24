Type: MagicaCloth.PenetrationConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.PenetrationConstraint/PenetrationData
		MagicaCloth.PenetrationConstraint/GroupData
		MagicaCloth.PenetrationConstraint/PenetrationJob

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.PenetrationConstraint/PenetrationData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: refDataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PenetrationConstraint/GroupData>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C6310
		Ram Offset 0x1836c7510
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C6410
		Ram Offset 0x1836c7610
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036C5DD0
		Ram Offset 0x1836c6fd0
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
			Name: mode
			Type: MagicaCloth.ClothParams/PenetrationMode
			Default Value: 
		Parameter 3:
			Name: distance
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 4:
			Name: radius
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 5:
			Name: moveLimitDataList
			Type: MagicaCloth.PenetrationConstraint/PenetrationData[]
			Default Value: 
		Parameter 6:
			Name: refDataArray
			Type: MagicaCloth.ReferenceDataIndex[]
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C64A0
		Ram Offset 0x1836c76a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C60B0
		Ram Offset 0x1836c72b0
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
			Name: distance
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: radius
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x036C66B0
		Ram Offset 0x1836c78b0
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
		File Offset 0x01158120
		Ram Offset 0x181159320
		Virtual Method Slot: 65535
