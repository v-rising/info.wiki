Type: ProjectM.Gameplay.Scripting.Script_UnitSpawn:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_UnitSpawn/Server

	Field: UnitToSpawnPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnitSpawnBuffPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LifetimeBuffPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ProximityActivationRadius
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ProximityActivationTime
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: AllyAllertRadius
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AllyActivationExtraDelayTime
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02515C20
		Ram Offset 0x182516e20
		Virtual Method Slot: 7

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
