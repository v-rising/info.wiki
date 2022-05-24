Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderThreeHealthThreshholds_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: NewBuffEntity
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: HealthFactor1
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: HealthFactor2
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: HealthFactor3
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ThresholdMet1
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ThresholdMet2
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Field: ThresholdMet3
		Type: System.Boolean
		Offset in Defining Type: 0x12
		Has Default: False

	Field: OnDamageTakenListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x14
		Has Default: False
