Type: ProjectM.SpellTargetComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: IsInteractableSpell
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DisableIfNotInteractable
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E32590
		Ram Offset 0x181e33790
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
		File Offset 0x01E32620
		Ram Offset 0x181e33820
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E32720
		Ram Offset 0x181e33920
		Virtual Method Slot: 65535
