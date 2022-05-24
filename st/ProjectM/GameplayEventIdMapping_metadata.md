Type: ProjectM.GameplayEventIdMapping:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: NextTriggerTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TriggerCooldown
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: MaxTriggers
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: CurrentTriggers
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TriggerMultipleTimes
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: Check:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04903C50
		Ram Offset 0x184904850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping>
			Default Value: 
		Parameter 1:
			Name: eventIdIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: eventIdCount
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: eventId
			Type: ProjectM.GameplayEventId
			Default Value: 
		Parameter 4:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 5:
			Name: markUsed
			Type: System.Boolean
			Default Value: False
	Method: MarkUsed:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04903E10
		Ram Offset 0x184904a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping>
			Default Value: 
		Parameter 1:
			Name: eventIdIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: serverTime
			Type: System.Double
			Default Value: 