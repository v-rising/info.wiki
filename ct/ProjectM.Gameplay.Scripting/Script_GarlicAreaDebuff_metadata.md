Type: ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_GarlicAreaDebuff/Server

	Field: GarlicFever
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TimerInterval
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DynamicStacksPerTick
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: DamagePerTick
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DecreaseTimerInterval
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DecreaseDynamicStacksPerTick
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025114B0
		Ram Offset 0x1825126b0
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
		File Offset 0x025115B0
		Ram Offset 0x1825127b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
