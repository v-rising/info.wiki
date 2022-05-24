Type: ProjectM.VBloodUnitTagComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: CanBeTracked
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CustomVBloodTrackUnit
		Type: ProjectM.WeakAssetReference`1<ProjectM.VBloodUnitTagComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE8B90
		Ram Offset 0x180fe9790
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
		File Offset 0x00FE6820
		Ram Offset 0x180fe7420
		Virtual Method Slot: 65535
