Type: ProjectM.InventoryComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Slots
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: StartInventoryItems
		Type: System.Collections.Generic.List`1<ProjectM.InventoryItem_Editor>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RestrictedType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RestrictedCategory
		Type: System.Int64
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029670A0
		Ram Offset 0x1829682a0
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
	Method: DoConvert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02967250
		Ram Offset 0x182968450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: slots
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: startInventoryItems
			Type: System.Collections.Generic.List`1<ProjectM.InventoryItem_Editor>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0225B8D0
		Ram Offset 0x18225cad0
		Virtual Method Slot: 65535
