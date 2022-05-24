Type: QueryExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: ToEntityArrayAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
		File Offset 0x02BD1010
		Ram Offset 0x182bd2210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: query
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 2:
			Name: injectIntoDependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: ToComponentDataArrayAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: query
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 2:
			Name: injectIntoDependency
			Type: Unity.Jobs.JobHandle
			Default Value: 