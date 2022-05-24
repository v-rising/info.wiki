Type: ProjectM.OnGameplayEventAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		ProjectM.IOnGameplayEvent

	Nested Types:
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray

	Field: EventIds
		Type: ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TriggerMultipleTimes
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxTriggerCount
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TriggerCooldown
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Method: ProjectM.IOnGameplayEvent.get_EventIds:
		Accessibility: Private
		Return Type: ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 6

	Method: AddEventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A1DD30
		Ram Offset 0x181a1e930
		Virtual Method Slot: 7

		Parameter 0:
			Name: eventId
			Type: ProjectM.GameplayEventId_Editor
			Default Value: 
	Method: ConvertEventIds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A1DDE0
		Ram Offset 0x181a1e9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: GetHeaderName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01A1DFE0
		Ram Offset 0x181a1ebe0
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
