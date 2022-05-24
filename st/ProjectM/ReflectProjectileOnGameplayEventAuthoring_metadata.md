Type: ProjectM.ReflectProjectileOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ReflectType
		Type: ProjectM.ReflectProjectileType
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FF1C0
		Ram Offset 0x1849ffdc0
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
