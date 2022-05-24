Type: ProjectM.ScreenEdgeIconAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IconData
		Type: ScreenEdgeIconData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OnlyShowIfOwner
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OnlyShowIfAlly
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F292A0
		Ram Offset 0x180f29ea0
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
		File Offset 0x00F29510
		Ram Offset 0x180f2a110
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
