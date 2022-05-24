Type: ProjectM.Gameplay.Scripting.Script_LifeLeech:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_LifeLeech/Server
		ProjectM.Gameplay.Scripting.Script_LifeLeech/Client

	Field: AffectRecovery
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D41AC0
		Ram Offset 0x180d426c0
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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D41BE0
		Ram Offset 0x180d427e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
