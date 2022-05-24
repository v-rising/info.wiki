Type: ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: MinHealingReceived
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxHealingReceived
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RecoverHealthOnKill
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: AffectRecovery
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: OnHealingReceivedListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x14
		Has Default: False
