Type: ProjectM.AchievementInProgressElement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: AchievementPrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: CompletedAmount
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: get_IsInProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04949250
		Ram Offset 0x184949e50
		Virtual Method Slot: 65535

	Method: get_IsNotInProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04949270
		Ram Offset 0x184949e70
		Virtual Method Slot: 65535

	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x0076A580
		Ram Offset 0x18076b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.AchievementInProgressElement
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.AchievementInProgressElement
		File Offset 0x0478E6F0
		Ram Offset 0x18478f2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 