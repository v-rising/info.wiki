Type: ProjectM.AbilityBar_Client:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ClientCastGroupNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SimulatedData
		Type: ProjectM.AbilityBar_Shared
		Offset in Defining Type: 0x8
		Has Default: False

	Field: CastSequence
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: ClientCastStartedCounter
		Type: System.Int32
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: ClientInterruptCounter
		Type: System.Int32
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: HandledServerInterruptCounter
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: IsSimulating
		Type: System.Boolean
		Offset in Defining Type: 0xC4
		Has Default: False
