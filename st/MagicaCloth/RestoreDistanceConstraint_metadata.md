Type: MagicaCloth.RestoreDistanceConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData
		MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData
		MagicaCloth.RestoreDistanceConstraint/DistanceJob

	Static Field: StructType
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Static Field: BendType
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: NearType
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: TypeCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData>[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: refDataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ReferenceDataIndex>[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.RestoreDistanceConstraint/RestoreDistanceGroupData>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A84E80
		Ram Offset 0x181a85a80
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A850B0
		Ram Offset 0x181a85cb0
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A84490
		Ram Offset 0x181a85090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: mass
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 2:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: structStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 4:
			Name: structDataArray
			Type: MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[]
			Default Value: 
		Parameter 5:
			Name: structRefDataArray
			Type: MagicaCloth.ReferenceDataIndex[]
			Default Value: 
		Parameter 6:
			Name: useBend
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: bendStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 8:
			Name: bendDataArray
			Type: MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[]
			Default Value: 
		Parameter 9:
			Name: bendRefDataArray
			Type: MagicaCloth.ReferenceDataIndex[]
			Default Value: 
		Parameter 10:
			Name: useNear
			Type: System.Boolean
			Default Value: 
		Parameter 11:
			Name: nearStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 12:
			Name: nearDataArray
			Type: MagicaCloth.RestoreDistanceConstraint/RestoreDistanceData[]
			Default Value: 
		Parameter 13:
			Name: nearRefDataArray
			Type: MagicaCloth.ReferenceDataIndex[]
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A851E0
		Ram Offset 0x181a85de0
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A84B60
		Ram Offset 0x181a85760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: mass
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 2:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: structStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 4:
			Name: useBend
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: bendStiffness
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 6:
			Name: useNear
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: nearStiffness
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
		File Offset 0x01A85550
		Ram Offset 0x181a86150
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
