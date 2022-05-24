Type: MagicaCloth.ClampRotationConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.ClampRotationConstraint/ClampRotationData
		MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo
		MagicaCloth.ClampRotationConstraint/GroupData
		MagicaCloth.ClampRotationConstraint/ClampRotationJob

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationData>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: rootInfoList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.ClampRotationConstraint/GroupData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: rootTeamList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: lengthBuffer
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Single>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02098F30
		Ram Offset 0x182099b30
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020990B0
		Ram Offset 0x182099cb0
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02098960
		Ram Offset 0x182099560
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
			Name: maxAngle
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: dataArray
			Type: MagicaCloth.ClampRotationConstraint/ClampRotationData[]
			Default Value: 
		Parameter 5:
			Name: rootInfoArray
			Type: MagicaCloth.ClampRotationConstraint/ClampRotationRootInfo[]
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02099180
		Ram Offset 0x182099d80
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02098CD0
		Ram Offset 0x1820998d0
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
			Name: maxAngle
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x02099410
		Ram Offset 0x18209a010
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
