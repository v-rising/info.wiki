Type: ProjectM.Network.Sync_Transform:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:

	Field: Translation
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Rotation
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: Scale
		Type: System.Boolean
		Offset in Defining Type: 0x1A
		Has Default: False

	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C24B60
		Ram Offset 0x182c25d60
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
