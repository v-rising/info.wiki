Type: ProjectM.VBloodShapeshiftDataAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.VBloodShapeshiftDataAuthoring/<>c

	Field: RequiresUserContentFlags
		Type: ProjectM.Shared.UserContentFlags
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Skins
		Type: ProjectM.VBloodShapeshiftDataAuthoring[]
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A8B590
		Ram Offset 0x184a8c190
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
