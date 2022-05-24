Type: ProjectM.ForceCastOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ForceCastAbility
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Target
		Type: ProjectM.ForceCastTarget
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02263130
		Ram Offset 0x182264330
		Virtual Method Slot: 9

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
	Method: GetHeaderName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022632B0
		Ram Offset 0x1822644b0
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
