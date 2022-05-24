Type: MagicaCloth.LineWorker:
	Base Class: 
		MagicaCloth.PhysicsManagerWorker

	Interfaces:

	Nested Types:
		MagicaCloth.LineWorker/LineRotationData
		MagicaCloth.LineWorker/LineRotationRootInfo
		MagicaCloth.LineWorker/GroupData
		MagicaCloth.LineWorker/LineRotationJob

	Field: dataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: rootInfoList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.LineWorker/LineRotationRootInfo>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.LineWorker/GroupData>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: rootTeamList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA87D0
		Ram Offset 0x181fa93d0
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8BF0
		Ram Offset 0x181fa97f0
		Virtual Method Slot: 7

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FA8350
		Ram Offset 0x181fa8f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: avarage
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: dataArray
			Type: MagicaCloth.LineWorker/LineRotationData[]
			Default Value: 
		Parameter 3:
			Name: rootInfoArray
			Type: MagicaCloth.LineWorker/LineRotationRootInfo[]
			Default Value: 
	Method: RemoveGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8CA0
		Ram Offset 0x181fa98a0
		Virtual Method Slot: 6

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8610
		Ram Offset 0x181fa9210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: avarage
			Type: System.Boolean
			Default Value: 
	Method: Warmup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 8

	Method: PreUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x00666370
		Ram Offset 0x180666f70
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x01FA8910
		Ram Offset 0x181fa9510
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
