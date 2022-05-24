Type: ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Server
		ProjectM.Gameplay.Scripting.Script_Buff_GrabToOwner/Client

	Field: Offset
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250F130
		Ram Offset 0x182510330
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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0250F1D0
		Ram Offset 0x1825103d0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
