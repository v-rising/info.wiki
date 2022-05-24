Type: ProjectM.AbilityComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: AbilityType
		Type: ProjectM.AbilityTypeFlag
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AbilityCastConditions
		Type: System.Collections.Generic.List`1<ProjectM.AbilityCastCondition_Editor>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027A8390
		Ram Offset 0x1827a9590
		Virtual Method Slot: 6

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
		File Offset 0x027A86C0
		Ram Offset 0x1827a98c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027A8720
		Ram Offset 0x1827a9920
		Virtual Method Slot: 65535
