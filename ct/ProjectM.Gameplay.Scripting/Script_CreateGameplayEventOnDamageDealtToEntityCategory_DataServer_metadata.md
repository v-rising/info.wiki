Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnDamageDealtToEntityCategory_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FilterByEntityCategory
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetMainCategory
		Type: ProjectM.MainEntityCategory
		Offset in Defining Type: 0x1
		Has Default: False

	Field: OnDamageDealtListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: GameplayEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FilterByUnitCategory
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: TargetUnitCategory
		Type: ProjectM.UnitCategory
		Offset in Defining Type: 0x15
		Has Default: False
