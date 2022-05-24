Type: ProjectM.CreateGameplayEventsOnAbilityTrigger:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: EventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Type
		Type: ProjectM.AbilityTriggerEventType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Target
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ConditionIndex
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AbilityTypes
		Type: ProjectM.AbilityTypeFlag
		Offset in Defining Type: 0x14
		Has Default: False

	Field: NumOfPrefabTargets
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PrefabTargetStartIndex
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False
