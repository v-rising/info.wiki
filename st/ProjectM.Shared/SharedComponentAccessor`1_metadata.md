Type: ProjectM.SharedComponentAccessor`1:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SharedComponents
		Type: Unity.Collections.NativeHashMap`2<System.Int32,T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SharedComponentType
		Type: Unity.Entities.SharedComponentTypeHandle`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: TryGetSharedComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04DDFCB0
		Ram Offset 0x184de08b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: GetSharedComponent:
		Accessibility: Public
		Return Type: T
		File Offset 0x04DDFC10
		Ram Offset 0x184de0810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 