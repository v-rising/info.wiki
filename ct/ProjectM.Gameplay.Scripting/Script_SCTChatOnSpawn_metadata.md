Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_SCTChatOnSpawn/Client

	Field: Entries
		Type: ProjectM.Gameplay.Scripting.SCTChatOnSpawn_Entry[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SCTType
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025137D0
		Ram Offset 0x1825149d0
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02513950
		Ram Offset 0x182514b50
		Virtual Method Slot: 65535
