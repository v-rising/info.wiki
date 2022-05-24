Type: ProjectM.Gameplay.Scripting.BloodBuff_HealReceivedProc_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ChancePerRelativeHealth
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ProcBuff
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: RequiredBloodPercentage
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnHealingListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0xC
		Has Default: False
