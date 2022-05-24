Type: MagicaCloth.ClampDistance2Constraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.ClampDistance2Constraint/ClampDistance2Data
		MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo
		MagicaCloth.ClampDistance2Constraint/GroupData
		MagicaCloth.ClampDistance2Constraint/ClampDistance2Job

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2Data>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: rootInfoList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.ClampDistance2Constraint/GroupData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: rootTeamList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02096CF0
		Ram Offset 0x1820978f0
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02096E30
		Ram Offset 0x182097a30
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x020967E0
		Ram Offset 0x1820973e0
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
			Type: MagicaCloth.ClampDistance2Constraint/ClampDistance2Data[]
			Default Value: 
		Parameter 6:
			Name: rootInfoArray
			Type: MagicaCloth.ClampDistance2Constraint/ClampDistance2RootInfo[]
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02096EE0
		Ram Offset 0x182097ae0
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02096AE0
		Ram Offset 0x1820976e0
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
		File Offset 0x02097120
		Ram Offset 0x182097d20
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
