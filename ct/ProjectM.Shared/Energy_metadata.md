Type: ProjectM.Energy:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaxEnergy
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x4
		Has Default: False

	Field: GainPerSecond
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RegainEnergyChance
		Type: ProjectM.ModifiableFloat
		Offset in Defining Type: 0x1C
		Has Default: False
