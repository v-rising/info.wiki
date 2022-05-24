Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast/Server

	Field: HitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: BuffRequired
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BuffToApply
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250B760
		Ram Offset 0x18250c960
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
		File Offset 0x0250B820
		Ram Offset 0x18250ca20
		Virtual Method Slot: 65535
