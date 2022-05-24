Type: ProjectM.Gameplay.Scripting.Script_PrisonInteract:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_PrisonInteract/Server

	Field: CharmBuffBeast
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CharmBuffHuman
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ImprisonedBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02512AF0
		Ram Offset 0x182513cf0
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
