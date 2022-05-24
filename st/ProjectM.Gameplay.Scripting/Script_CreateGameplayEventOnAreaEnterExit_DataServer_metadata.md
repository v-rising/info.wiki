Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnAreaEnterExit_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetHitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OnEnterGameplayEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnExitGameplayEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AdditionalExitRadius
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ExitOnDeath
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False
