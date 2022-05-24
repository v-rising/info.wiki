Type: ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget/Server

	Field: Hits
		Type: System.Collections.Generic.List`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions_Editor>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HitTimer
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D40140
		Ram Offset 0x180d40d40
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
		File Offset 0x00D403E0
		Ram Offset 0x180d40fe0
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
