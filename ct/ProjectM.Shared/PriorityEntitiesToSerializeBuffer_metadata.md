Type: ProjectM.Network.PriorityEntitiesToSerializeBuffer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData
		System.IComparable`1<ProjectM.Network.PriorityEntitiesToSerializeBuffer>

	Field: NetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Priority
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: AttachedParentIndex
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: AttachedDepth
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Method: CompareTo:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02BCA930
		Ram Offset 0x182bcbb30
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Network.PriorityEntitiesToSerializeBuffer
			Default Value: 