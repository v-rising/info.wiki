Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro_Data:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SCTPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PreviousAggroTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x4
		Has Default: False

	Field: PreviousAlertTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Cooldown
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: NextAvailableAggroChatTime
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: NextAvailableAggroDroppedChatTime
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NextAvailableAlertChatTime
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False
