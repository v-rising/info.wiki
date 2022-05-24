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
		File Offset 0x022E4180
		Ram Offset 0x1822e5380
		Virtual Method Slot: 65535

	Method: get_IsNotInProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022E41A0
		Ram Offset 0x1822e53a0
		Virtual Method Slot: 65535

	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00D1B5C0
		Ram Offset 0x180d1c7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.AchievementInProgressElement
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: ProjectM.AchievementInProgressElement
		File Offset 0x01DCA510
		Ram Offset 0x181dcb710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 