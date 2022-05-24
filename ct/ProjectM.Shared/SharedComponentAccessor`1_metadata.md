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
		File Offset 0x00000000
		Ram Offset 0x00000000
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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 